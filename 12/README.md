# Jack OS：nand2tetris Project 12

本資料夾是《The Elements of Computing Systems（Nand to Tetris）》第 12 章的作業：使用 Jack 語言實作 Hack 電腦的作業系統（Jack OS）。README 根據 `lecture 12.pdf` 的內容與本資料夾的原始碼、測試檔整理而成，說明此 OS 的設計理念、運作原理、各模組演算法、測試方式與目前實作狀態。


---

## 1. 這個 OS 在做什麼？

Jack OS 是介於 **Hack 硬體 / VM 平台** 與 **高階 Jack 程式** 之間的軟體層。它把底層細節包裝成一系列 OS 類別，讓應用程式可以使用數學運算、陣列、字串、螢幕輸出、鍵盤輸入與記憶體管理等功能，而不必直接操作 RAM 或 I/O 記憶體映射。

講義中的典型程式：

```jack
class Main {
    function void main() {
        var int a, b, c;
        let a = Keyboard.readInt("Enter the length of side 1: ");
        let b = Keyboard.readInt("Enter the length of side 2: ");
        do Output.printString("The hypotenuse length is: ");
        do Output.printInt(Main.hypot(a, b));
        return;
    }

    function int hypot(int x, int y) {
        return Math.sqrt((x * x) + (y * y));
    }
}
```

這段程式分別用到了：

- `Keyboard.readInt`：鍵盤輸入與字串轉整數
- `Output.printString` / `Output.printInt`：文字輸出
- `Math.sqrt`：數學運算
- `*`、`+`：Jack 編譯器會把部分運算子轉成 OS 函式呼叫

Jack OS 提供的主要服務可分為：

| 類型 | 服務 | 對應類別 |
|---|---|---|
| 語言擴充 | 數學運算（abs、sqrt、乘除法） | `Math` |
| 語言擴充 | 抽象資料型別（Array、String） | `Array`、`String` |
| 系統服務 | 記憶體管理（heap alloc/deAlloc） | `Memory` |
| I/O | 字元與圖形輸出 | `Output`、`Screen` |
| I/O | 鍵盤輸入驅動 | `Keyboard` |
| 系統服務 | 開機、停止、等待、錯誤處理 | `Sys` |

與一般完整作業系統相比，這個 OS **沒有** 多工、多行程、檔案系統、shell、視窗管理、網路、安全權限等服務；它是一個教學用、單一程式執行環境的迷你 OS。

---

## 2. 系統分層與設計理念

### 2.1 軟體階層

```text
Jack 應用程式（例如 Pong）
        │
        ▼
Jack 編譯器 / VM 翻譯器
        │  將 *、/、陣列、字串常值等轉成 OS 呼叫
        ▼
Jack OS（本專案：Math、Memory、Array、String、
         Screen、Output、Keyboard、Sys）
        │
        ▼
Hack 硬體（RAM、螢幕記憶體映射、鍵盤記憶體映射）
```

設計上的核心概念：

1. **抽象化（abstraction）**：應用程式只看到 `Math.multiply()`、`String.new()`、`Screen.drawLine()` 等介面，不需要知道 heap 連結串列或螢幕位元排列。
2. **階層化與重用**：OS 類別之間可以互相呼叫。例如 `Output` 可以使用 `Screen` 畫字型、`Keyboard` 可以使用 `Output` 回顯字元、`String` 可以使用 `Memory` 配置記憶體。
3. **以軟體補足硬體**：Hack 硬體沒有乘法、除法、平方根、字型、heap 配置等指令，這些功能由 Jack OS 用加減法、位元運算與記憶體操作實作。
4. **固定字長的最佳化**：Hack 是 16 位元電腦，數值範圍固定，因此講義中多個「O(n)」演算法在 n = 16 下可視為常數時間。
5. **以測試驅動開發**：每個 OS 類別都有對應的測試程式，可單獨替換實作，其餘 OS 功能由模擬器內建版本支援。

### 2.2 編譯器與 OS 的契約

Jack 語言中的某些語法會由編譯器自動改寫成 OS 呼叫：

| Jack 語法 | 編譯器產生的行為 |
|---|---|
| `x * y` | `Math.multiply(x, y)` |
| `x / y` | `Math.divide(x, y)` |
| `Array.new(n)` | 呼叫 `Array.new`，內部再呼叫 `Memory.alloc` |
| 物件 `new` | 呼叫 `Memory.alloc` 取得物件記憶體 |
| 字串常值 `"abc"` | 建立 `String` 物件並逐字元填入 |
| `a[i]` | 以基底位址加索引的方式存取記憶體 |

因此，OS 不只是函式庫，還是 Jack 語言執行環境的一部分。若 `Math.multiply` 或 `Memory.alloc` 沒有正確實作，連最基本的 Jack 程式都可能無法執行。

---

## 3. Hack 記憶體映射與 OS 的關係

Hack RAM 共有 32,768 個 16 位元字（word）。講義與課程慣用的記憶體配置如下：

| 位址範圍 | 大小 | 用途 |
|---|---:|---|
| `0` – `255` | 256 words | 呼叫堆疊（stack pointer 初始為 256，向下成長） |
| `256` – `2047` | 1,792 words | 靜態變數區（static variables） |
| `2048` – `16383` | 14,336 words | Heap（`Memory.alloc` / `deAlloc` 管理） |
| `16384` – `24575` | 8,192 words | 螢幕記憶體映射（512 × 256 像素，1 bit / pixel） |
| `24576` | 1 word | 鍵盤記憶體映射（目前按鍵的 key code） |
| `24577` – `32767` | 8,191 words | 未使用 / 保留 |

重點：

- **Heap 範圍**：`2048` 到 `16383`，共 14,336 words。初始自由區段可用的資料容量為 14,334 words，因為每個區段需要 2 words 的 overhead。
- **螢幕**：每個 word 儲存 16 個水平像素。位址計算為 `16384 + 32 * y + x / 16`，位元索引為 `x % 16`。
- **鍵盤**：`RAM[24576]` 直接對應鍵盤控制器。沒有按鍵時為 0，有按鍵時為該鍵的 key code。
- **記憶體映射即 I/O**：Jack OS 透過 `Memory.peek` / `poke` 或直接陣列存取，即可控制螢幕與讀取鍵盤。

---

## 4. 開機流程（Bootstrapping）

Jack OS 的啟動牽涉四個契約：

1. **Jack 契約**：程式執行從 `Main.main()` 開始。
2. **硬體契約**：電腦重置後從 `ROM[0]` 開始執行。
3. **VM 契約**：VM 翻譯器必須在 `ROM[0]` 產生 bootstrap 程式：
   ```text
   SP = 256
   call Sys.init
   ```
4. **OS 契約**：`Sys.init()` 初始化所有 OS 類別，然後呼叫 `Main.main()`。

`Sys.init()` 的典型實作順序：

```jack
function void init() {
    do Memory.init();
    do Math.init();
    do Screen.init();
    do Output.init();
    do Keyboard.init();
    do Main.main();
    do Sys.halt();
    return;
}
```

流程如下：

```text
硬體重置
  → ROM[0]：SP = 256
  → call Sys.init
      → Memory.init   （建立 heap / freeList）
      → Math.init     （建立 2 的次方表）
      → Screen.init   （初始化圖形狀態）
      → Output.init   （建立字型表、游標）
      → Keyboard.init （初始化鍵盤）
      → Main.main     （執行應用程式）
      → Sys.halt      （應用程式返回後停止）
```

這種設計讓 OS 在 `Main.main()` 之前完成所有必要初始化，並確保程式結束後不會繼續執行未知指令。

---

## 5. 各 OS 類別的設計與演算法

### 5.1 `Math`：數學運算

`Math.jack` 的骨架已宣告：

```jack
static int n;             // 16
static Array powersOfTwo; // 2^0, 2^1, ..., 2^15
```

#### `init()`

建立 `powersOfTwo` 陣列，內容為 `1, 2, 4, ..., 32768`（以 16 位元二補數表示時，`32768` 會是 `-32768`，但仍可用於位元測試）。

#### `multiply(x, y)`

使用「長乘法」：

```text
sum = 0
xShifted = x
for i = 0 .. n-1:
    if bit(y, i) == 1:
        sum = sum + xShifted
    xShifted = xShifted * 2
return sum
```

- 只使用加法與倍增，適合用軟體實作。
- 對二補數有號數也適用，因為結果是正確答案對 `2^16` 取模。
- 時間複雜度與位數成正比；Hack 固定 16 位元，因此實務上視為 O(1)。
- `bit(x, i)` 可用 `powersOfTwo[i]` 做位元 AND 判斷，不需要真正的 shift 指令。

#### `divide(x, y)`

講義提供兩種等價策略：

1. **重複減法**：直覺但效能與 `x` 成正比。
2. **長除法／遞迴二分**：
   ```text
   divide(x, y):
       if y > x: return 0
       q = divide(x, 2*y)
       if (x - 2*q*y) < y:
           return 2*q
       else:
           return 2*q + 1
   ```
   此方法時間與 `log2(x)` 成正比。

實作注意事項：

- 先取 `|x|`、`|y|` 做正數除法，最後再依符號設定商的正負。
- `2*y` 可能溢位成負數；可在遞迴終止條件加入 `y < 0` 的判斷。
- Jack 的整數除法是取整數部分（向零截斷），不是浮點除法。

#### `sqrt(x)`

利用平方函數單調遞增的性質，以二分搜尋找最大的 `y` 使 `y² <= x`：

```text
y = 0
for j = n/2 - 1 downto 0:
    if (y + 2^j)² <= x and (y + 2^j)² > 0:
        y = y + 2^j
return y
```

- `(y + 2^j)²` 可能超過 16 位元範圍而溢位，因此需檢查平方結果是否為正。
- `sqrt(32767) = 181`，`182² = 33124` 已超出有號 16 位元範圍。
- 時間複雜度 `O(log x)`。

#### `abs`、`min`、`max`

直接以條件判斷實作即可。`abs(-32768)` 在 16 位元二補數中無法表示 `+32768`，屬於邊界情況，通常不特別處理。

---

### 5.2 `Memory`：RAM 存取與 heap 管理

`Memory` 提供兩種服務：

1. 直接讀寫任一 RAM 位址：`peek` / `poke`
2. 動態記憶體配置與回收：`alloc` / `deAlloc`

#### `peek` / `poke`

講義利用 Jack 弱型別的特性：

```jack
static Array ram;

function void init() {
    let ram = 0;       // 把位址 0 當成陣列基底
    return;
}

function int peek(int address) {
    return ram[address];
}

function void poke(int address, int value) {
    let ram[address] = value;
    return;
}
```

因為 Jack 的陣列存取會編譯成「基底指標 + 索引」，所以 `ram[address]` 就等於 `RAM[address]`。這是一個典型「利用編譯器行為」的實作技巧。

#### `alloc` / `deAlloc`：heap 管理

Heap 使用 **自由區段連結串列（free list）**：

- 每個自由區段有兩個 overhead words：
  - `next`：下一個自由區段的位址
  - `size`：此區段可用的資料字數（不含自身 overhead）
- `freeList` 指向第一個自由區段。
- 初始狀態：`freeList = heap = 2048`，整個 heap 是一個大區段。

配置策略：

```text
alloc(size):
    在 freeList 中尋找 size >= 要求的區段
    （講義使用 first fit，也可用 best fit）
    若找到足夠區段：
        從區段中切出 size + 2 words 的 block
        更新 freeList / 區段欄位
        回傳 block 的資料起點
    若找不到：
        回傳失敗，或嘗試 defragmentation
```

回收策略：

```text
deAlloc(object):
    將 object 所屬的 block 接回 freeList
```

重要細節：

- 條件通常是 `segment.size >= size + 2`，因為除了要求的 `size` 個資料字，還要保留 2 words 給該 block 的 `next` / `size`。
- 回傳給呼叫者的指標是 **資料起點**，不是 overhead 起點；因此 `deAlloc(object)` 必須能從 `object - 1`、`object - 2` 找到 metadata。
- 多次配置與回收後，freeList 會變得破碎；講義提到可選擇定期做 **defragmentation**，把相鄰自由區段合併。
- `MemoryDiag` 測試會檢查：
  - 回傳區塊是否完整落在 heap 內
  - 不同配置是否重疊
  - 回收後的空間是否可被再次使用

`Array` 與 `String` 的記憶體都來自 `Memory.alloc`，因此 `Memory` 是整個 OS 最基礎的模組之一。

---

### 5.3 `Array`：陣列型別

Jack 的陣列本質上就是一塊連續記憶體。`Array` 類別提供：

```jack
function Array new(int size);
method void dispose();
```

建議實作：

```jack
function Array new(int size) {
    return Memory.alloc(size);
}

method void dispose() {
    do Memory.deAlloc(this);
    return;
}
```

設計重點：

- `Array.new` 必須是 **function**，不是 constructor。因為陣列不需要初始化欄位，只需要回傳一塊記憶體。
- `dispose` 是 method，`this` 指向陣列資料起點，直接交給 `Memory.deAlloc` 回收。
- 陣列元素可以是整數、字元、物件參考或布林值；Jack 是弱型別，陣列不會檢查元素型別。

---

### 5.4 `String`：字串型別

`String` 需要用一塊記憶體同時儲存「最大長度、目前長度、字元資料」。講義沒有強制欄位配置，常見設計如下：

| 位移 | 內容 |
|---|---|
| `this[0]` | `maxLength`（最大容量） |
| `this[1]` | `length`（目前長度） |
| `this[2 ...]` | 字元資料（每個字元 1 word） |

因此 `String.new(maxLength)` 應配置 `maxLength + 2` words。

主要方法：

- `new(maxLength)`：配置記憶體，設定 `maxLength` 與 `length = 0`。
- `dispose()`：呼叫 `Memory.deAlloc(this)`。
- `length()`：回傳目前長度。
- `charAt(j)`：回傳 `this[j + 2]`。
- `setCharAt(j, c)`：設定 `this[j + 2] = c`。
- `appendChar(c)`：若還有容量，將 `c` 寫入尾端並增加長度；回傳 `this` 以便鏈式呼叫。
- `eraseLastChar()`：長度減一（若長度大於 0）。
- `intValue()`：將數字字串轉整數，例如 `"456"` → `456`，`"-32123"` → `-32123`；遇到非數字字元停止。
- `setInt(val)`：將整數轉成十進位字串，需處理負數與 `0`。
- `newLine()`：回傳 `128`。
- `backSpace()`：回傳 `129`。
- `doubleQuote()`：回傳 `34`。

`intValue` 與 `setInt` 的演算法：

```text
string2Int(str):
    val = 0
    for i = 0 .. str.length - 1:
        d = str[i] 的數字值
        val = val * 10 + d
    return val

int2String(val):
    lastDigit = val % 10
    c = lastDigit 對應的字元
    if val < 10:
        return c 組成的字串
    else:
        return int2String(val / 10).appendChar(c)
```

Jack 的 `String` 是固定容量字串，不會自動擴充；使用 `appendChar` 時必須確保容量足夠。若需要更長的輸入，`Keyboard.readLine` 應配置足夠大的容量，或在應用層自行處理。

---

### 5.5 `Screen`：圖形輸出

Hack 螢幕是 **512 欄 × 256 列** 的黑白點陣，座標 `(0,0)` 在左上角，`x` 向右增加、`y` 向下增加。每個像素用 1 bit 表示：

- `true` / `1`：黑
- `false` / `0`：白

#### `drawPixel(x, y)`

```text
wordAddress = 16384 + 32 * y + x / 16
bitIndex = x % 16
value = Memory.peek(wordAddress)
設定 value 的第 bitIndex 位為目前顏色
Memory.poke(wordAddress, value)
```

設定或清除位元時，使用 16 位元邏輯運算（AND / OR / NOT）與遮罩。因為 Jack 沒有 shift 運算子，可用迴圈或 `Math` 的次方表產生遮罩。

#### `drawLine(x1, y1, x2, y2)`

講義先考慮「往東北方向」的線，使用 Bresenham 式增量演算法：

```text
x = x1, y = y1
dx = x2 - x1, dy = y2 - y1
a = 0, b = 0, diff = 0

while (a <= dx) and (b <= dy):
    drawPixel(x + a, y + b)
    if diff < 0:
        a++, diff += dy
    else:
        b++, diff -= dx
```

其中：

- `a` 記錄往右走了幾個像素
- `b` 記錄往上走了幾個像素
- `diff = a*dy - b*dx`，避免使用除法與浮點數
- 只使用加法與減法，效率高

實作時需將此邏輯推廣到四個方向：

- 若 `x1 > x2` 或 `y1 > y2`，可交換端點或轉換方向。
- 水平線與垂直線應作為特例處理，避免除以零或效率低落。
- 線的每一點都呼叫 `drawPixel`。

#### `drawRectangle(x1, y1, x2, y2)`

對 `y = y1 .. y2`、`x = x1 .. x2` 逐點呼叫 `drawPixel` 即為填滿矩形。若要加速，可以一次寫入整個 word（16 像素），但必須處理邊界不對齊的情況。

#### `drawCircle(x, y, r)`

使用掃描線法：

```text
for dy = -r .. r:
    dx = sqrt(r² - dy²)
    drawLine(x - dx, y + dy, x + dx, y + dy)
```

- 圓心 `(x, y)`，半徑 `r`。
- 需要 `Math.sqrt` 與 `Math.multiply`。
- `r²` 在 16 位元有號整數中可能溢位，因此限制 `r <= 181`（`181² = 32761`，`182² = 33124` 已超出範圍）。
- 每個 `dy` 畫一條水平線，形成實心圓。

#### 其他方法

- `init()`：初始化螢幕狀態（通常清除螢幕、設定預設顏色）。
- `clearScreen()`：將 `16384` 到 `24575` 的 8,192 個 words 全部設為 0。
- `setColor(b)`：設定目前顏色，之後的 `drawXXX` 都使用此顏色。

---

### 5.6 `Output`：文字輸出

`Output` 將 512 × 256 的圖形螢幕抽象成 **23 列 × 64 欄** 的文字終端機。每個字元佔用 **8 像素寬 × 11 像素高** 的固定框架：

- 字元本體約 8 × 10 像素
- 右側保留 2 欄空白作為字距
- 底部保留 1 列空白作為行距
- `Q` 等字元的下緣「尾巴」也可使用第 11 列

#### 字型表

`Output.jack` 已提供：

```jack
static Array charMaps; // 每個字元的 11 列點陣圖
```

`initMap()` 會建立 `charMaps = Array.new(127)`，並用 `create()` 把 ASCII 32–126 的字型資料寫入。每個字元有 11 個整數，每個整數代表一列 8 位元點陣。索引 0 保留給「黑色方塊」，用於顯示不可列印字元。

`getMap(c)` 會將 `c < 32` 或 `c > 126` 的字元轉成索引 0，回傳對應的 11 列點陣。

#### 游標與輸出流程

`Output` 需要維護目前游標所在的列 `row` 與欄 `col`。典型行為：

- `moveCursor(i, j)`：移動到第 `i` 列、第 `j` 欄，並清除該位置字元。
- `printChar(c)`：
  - 若 `c == 128`（newline）：換行。
  - 若 `c == 129`（backspace）：刪除前一字元。
  - 其他字元：取得字型點陣，在目前游標位置用 `Screen.drawPixel` 畫出 11 × 8 的圖案，然後游標右移一格；若超出第 63 欄則換行。
- `printString(s)`：對 `s` 的每個字元呼叫 `printChar`。
- `printInt(i)`：將整數轉成字串（可用 `String.setInt`）後輸出。
- `println()`：游標移到下一列第 0 欄。
- `backSpace()`：游標左移一格並清除該格。

`Output` 是 `Screen` 的高階包裝，因此 `Output` 的方法可以呼叫 `Screen`、`String`、`Math` 等 OS 類別。

---

### 5.7 `Keyboard`：鍵盤輸入

Hack 的鍵盤是記憶體映射 I/O：`RAM[24576]` 的值就是目前按下的鍵的 key code；沒有按鍵時為 0。

#### `keyPressed()`

```jack
function char keyPressed() {
    return Memory.peek(24576);
}
```

#### `readChar()`

等待使用者按下並放開一個鍵，將字元回顯到螢幕，然後回傳該字元：

```text
顯示游標
while keyPressed() == 0: 等待按鍵
c = 目前按鍵的 key code
while keyPressed() != 0: 等待放開
在目前游標位置顯示 c
游標前進一格
return c
```

#### `readLine(message)`

1. 使用 `Output.printString(message)` 顯示提示訊息。
2. 建立一個空字串（容量需足以容納輸入）。
3. 重複呼叫 `readChar()`：
   - 若讀到 newline（128）：換行並回傳字串。
   - 若讀到 backspace（129）：刪除字串最後一個字元，並呼叫 `Output.backSpace()`。
   - 其他字元：附加到字串。
4. 回傳讀到的 `String`。

#### `readInt(message)`

讀取一行文字，轉成整數後回傳。可透過 `readLine(message).intValue()` 實作；需處理負號與非數字字元。測試要求輸入 `-32123` 能得到 `-32123`。

#### 支援的 key code

- 可列印 ASCII：32–126
- newline = 128
- backspace = 129
- 方向鍵：130–133
- Home / End / Page Up / Page Down / Insert / Delete / ESC：134–140
- F1–F12：141–152

---

### 5.8 `Sys`：系統服務與開機

`Sys` 的 API：

```jack
function void init();
function void halt();
function void wait(int duration);
function void error(int errorCode);
```

- `init()`：依序呼叫各 OS 類別的 `init()`，再呼叫 `Main.main()`，最後 `Sys.halt()`。
- `halt()`：進入無窮迴圈，停止程式執行。
- `wait(duration)`：等待約 `duration` 毫秒。因為 Hack 沒有計時器中斷，通常以執行固定次數的空迴圈實作；實際時間與硬體/模擬器速度有關。
- `error(errorCode)`：顯示 `ERR<errorCode>` 後停止。若 OS 尚未完成初始化，`error` 需避免依賴尚未初始化的 `Output`。

`Sys` 是整個 OS 的入口與協調者，也是「OS 契約」的實作位置。

---

## 6. 資料夾結構

```text
12/
├── Array.jack                 # Array 類別骨架
├── Keyboard.jack              # Keyboard 類別骨架
├── Math.jack                  # Math 類別骨架（含 static 欄位）
├── Memory.jack                # Memory 類別骨架
├── Output.jack                # Output 類別骨架（含完整字型表）
├── Screen.jack                # Screen 類別骨架
├── String.jack                # String 類別骨架
├── Sys.jack                   # Sys 類別骨架
│
├── ArrayTest/
│   ├── Main.jack              # Array 測試程式
│   ├── ArrayTest.tst          # 測試腳本
│   └── ArrayTest.cmp          # 預期輸出
├── MathTest/
│   ├── Main.jack
│   ├── MathTest.tst
│   └── MathTest.cmp
├── MemoryTest/
│   ├── Main.jack
│   ├── MemoryTest.tst
│   ├── MemoryTest.cmp
│   ├── README.txt             # 常見錯誤指標說明
│   └── MemoryDiag/
│       ├── Main.jack          # 診斷式測試
│       ├── MemoryDiag.tst
│       ├── MemoryDiag.cmp
│       └── README.html
├── KeyboardTest/
│   ├── Main.jack              # 互動式鍵盤測試
│   └── KeyboardTestOutput.png
├── OutputTest/
│   ├── Main.jack              # 字型/文字輸出測試
│   └── OutputTestOutput.gif
├── ScreenTest/
│   ├── Main.jack              # 圖形繪製測試
│   └── ScreenTestOutput.gif
├── StringTest/
│   ├── Main.jack              # 字串功能測試
│   └── StringTestOutput.gif
└── SysTest/
    └── Main.jack              # Sys.wait 測試
```

---

## 7. 目前原始碼實作狀態

以下依據本資料夾實際內容整理。`Output.jack` 的字型資料已提供，但多數方法仍需完成。

| 類別 | 已提供 | 尚待實作 |
|---|---|---|
| `Math` | `n`、`powersOfTwo` 欄位宣告 | `init`、`multiply`、`divide`、`sqrt`、`max`、`min`、`abs` |
| `Memory` | API 註解與類別骨架 | `init`、`peek`、`poke`、`alloc`、`deAlloc` |
| `Array` | API 註解 | `new`、`dispose` |
| `String` | API 註解 | `new`、`dispose`、`length`、`charAt`、`setCharAt`、`appendChar`、`eraseLastChar`、`intValue`、`setInt`、`newLine`、`backSpace`、`doubleQuote` |
| `Screen` | API 註解 | `init`、`clearScreen`、`setColor`、`drawPixel`、`drawLine`、`drawRectangle`、`drawCircle` |
| `Output` | `charMaps`、`initMap`、`create`、`getMap`、完整字型資料 | `init`、`moveCursor`、`printChar`、`printString`、`printInt`、`println`、`backSpace` |
| `Keyboard` | API 註解 | `init`、`keyPressed`、`readChar`、`readLine`、`readInt` |
| `Sys` | API 註解 | `init`、`halt`、`wait`、`error` |

> 注意：`Output.initMap()` 依賴 `Array.new()`，`Output.printChar()` 依賴 `Screen.drawPixel()`，而 `Array.new()` 又依賴 `Memory.alloc()`。因此建議的實作順序是：
>
> **`Memory` → `Array` → `Math` → `Screen` → `Output` → `String` → `Keyboard` → `Sys`**
>
> 或者依照講義建議，各模組可獨立用模擬器內建 OS 測試，不一定要全部完成後才能開始測試。

---

## 8. 測試與驗證

### 8.1 使用 VM 模擬器單獨測試

nand2tetris 的 VM 模擬器內建一套 OS 實作。將本資料夾中要測試的 `.jack` 編譯成 `.vm` 後載入 VM 模擬器：

- 你實作的 OS 類別會覆蓋內建版本。
- 其他尚未實作的 OS 類別會由模擬器內建版本支援。
- 因此可以一次只專注一個類別，例如先完成 `Screen.jack`，用 `ScreenTest/Main.jack` 驗證圖形。

典型流程：

1. 使用 Jack 編譯器編譯 `.jack` 檔。
2. 將編譯出的 `.vm` 檔與測試用 `Main.vm` 放在同一資料夾。
3. 在 VM 模擬器中載入資料夾並執行。
4. 觀察螢幕輸出或 RAM 結果。

### 8.2 使用 CPU 模擬器完整測試

若要在 CPU 模擬器上執行，需把其餘 7 個 OS 類別的 `.vm` 檔（來自 `nand2tetris/tools/os/`）加入資料夾，然後：

1. 編譯所有 `.jack`。
2. 使用 VM 翻譯器將整個資料夾翻譯成 `資料夾名稱.asm`。
3. 將 `.asm` 載入 CPU 模擬器執行。

這種方式可驗證自己的 OS 與 VM 翻譯結果在真實 Hack 機器碼上的行為。

### 8.3 各測試的預期結果

#### `ArrayTest`

執行 `ArrayTest/Main.jack` 後，`RAM[8000..8003]` 應為：

| RAM | 值 | 意義 |
|---|---:|---|
| `8000` | 222 | `a[2]` |
| `8001` | 122 | `b[1] = a[2] - 100` |
| `8002` | 100 | `c[499] = a[2] - b[1]` |
| `8003` | 10 | 回收後重新配置的 `b[0]` |

#### `MathTest`

`RAM[8000..8013]` 預期值：

```text
6, -180, -18000, -18000, 0,
3, -3000, 0, 3, 181,
123, 123, 27, 32767
```

對應測試：

- 乘法：`2*3`、`6*(-30)`、`(-180)*100`、`1*(-18000)`、`*0`
- 除法：`9/3`、`(-18000)/6`、`32766/(-32767)`
- 平方根：`sqrt(9)`、`sqrt(32767)`
- `min`、`max`、`abs`

#### `MemoryTest`

`RAM[8000..8005]` 預期值：

```text
333, 334, 222, 122, 100, 10
```

此測試會檢查：

- `poke` / `peek` 是否正確
- `alloc` 是否回傳不重疊的區塊
- `deAlloc` 後空間是否能被重新使用

`MemoryTest/README.txt` 提供了常見錯誤的判讀方式，例如：

- `RAM[8003] = 123`：`b = a`，表示配置到相同位址
- `RAM[8004] = 101`：`c = a`
- `RAM[8004] = 110`：`c = b`
- `RAM[8004] = 111`：`c = a` 且 `c = b`
- `RAM[8005] = 11`：新的 `b = c`

#### `MemoryDiag`

`MemoryDiag` 是進階診斷測試，結果寫在 `RAM[17000..17008]`：
- `RAM[17000]` 會在每個測試步驟前設成步驟編號。
- 測試完成時 `RAM[17000] = 100`。
- 若失敗，可查看 `RAM[17000]` 的值，對照 `Main.jack` 中的 `let out[0] = <step>;` 找出失敗位置。
- 測試會檢查配置區塊是否落在 heap `2048–16383` 內、是否重疊、以及回收後是否能重用。
- 測試結果寫在 `RAM[17000]` 附近，該區域位於螢幕記憶體，因此測試結束後螢幕出現一些像素是正常的。

#### `ScreenTest`

執行 `ScreenTest/Main.jack` 應畫出房屋、門、窗、屋頂、太陽等圖形，可與 `ScreenTestOutput.gif` 比對。

#### `OutputTest`

執行 `OutputTest/Main.jack` 應顯示完整字元集、數字、刪除鍵效果與引號字元，可與 `OutputTestOutput.gif` 比對。

#### `StringTest`

執行 `StringTest/Main.jack` 應顯示：

```text
new,appendChar: abcde
setInt: 12345
setInt: -32767
length: 5
charAt[2]: 99
setCharAt(2,'-'): ab-de
eraseLastChar: ab-d
intValue: 456
intValue: -32123
backSpace: 129
doubleQuote: 34
newLine: 128
```

可與 `StringTestOutput.gif` 比對。

#### `KeyboardTest`

互動式測試，依序要求：

1. 按空白鍵（key code 32）
2. 按數字 `3`（key code 51）
3. 輸入 `JACK` 後按 Enter
4. 輸入 `-32123` 後按 Enter

全部通過後顯示 `Test completed successfully`。

#### `SysTest`

按任意鍵後呼叫 `Sys.wait(2000)`，約 2 秒後顯示 `Time is up`。由於 `wait` 的實作依賴硬體/模擬器速度，實際等待時間可能略有誤差。

### 8.4 最終整合測試：Pong

講義建議的最終驗收方式：

1. 複製 `nand2tetris/projects/11/Pong` 資料夾。
2. 將自己編譯出的 8 個 OS `.vm` 檔（`Math.vm`、`Memory.vm`、`Screen.vm`、`Output.vm`、`Keyboard.vm`、`String.vm`、`Array.vm`、`Sys.vm`）複製到 Pong 資料夾。
3. 在 VM 模擬器中載入並執行 Pong。

若 Pong 能正常執行，表示 OS 已能支撐一個實際的互動式圖形應用程式。

---

## 9. 設計取捨與效能考量

### 9.1 數學運算

- 以加法取代乘法、以長除法取代重複減法，可將時間從與數值大小成正比降到與位數成正比。
- Hack 只有 16 位元，`log2(32768) = 15`，因此這些演算法在實務上幾乎是常數時間。
- 有號數的處理可利用二補數「結果對 `2^16` 取模」的特性，簡化乘法實作。
- 除法與平方根需特別注意中間結果溢位。

### 9.2 記憶體管理

- **First fit**：從 freeList 找到第一個足夠的區段，實作簡單，但可能留下較多碎片。
- **Best fit**：找最小的足夠區段，可減少浪費，但搜尋成本較高。
- **Defragmentation**：將相鄰自由區段合併，可降低碎片；講義將其視為不錯的延伸功能。
- `alloc` / `deAlloc` 的時間與 freeList 長度成正比；在教學用小型 heap 中可接受。

### 9.3 圖形輸出

- 直線使用 Bresenham 式增量演算法，只做加減法，不需要除法或浮點數。
- 圓形使用掃描線法，每個 `dy` 畫一條水平線；比逐點檢查圓方程式更有效率。
- 逐像素 `drawPixel` 會重複計算位址與遮罩；實務上可將同一 word 的 16 個像素批次處理以加速。
- 講義提到真實電腦通常有 GPU 加速圖形，但 Hack 平台沒有獨立的 GPU，所有繪圖都由 CPU 以軟體完成。

### 9.4 字串與輸入

- Jack 的 `String` 是固定容量，`appendChar` 不會自動重新配置；使用時需先配置足夠容量。
- `Keyboard.readLine` 需要選擇一個合理的行長度上限，或自行實作動態成長。
- `readInt` 可重用 `readLine` 與 `String.intValue`，減少重複程式碼。

---

## 10. 與完整作業系統的差異

講義最後指出，這個 OS 缺少許多一般作業系統的功能：

- 多執行緒（multi-threading）
- 多行程（multi-processing）
- 檔案系統（file system）
- Shell / 視窗管理（windowing）
- 安全與權限（security）
- 網路通訊（networking）
- 更多裝置驅動與系統服務

此外，在 Hack 平台上：

- OS 程式與使用者程式沒有真正的特權模式區分。
- OS 服務的呼叫只是普通函式呼叫，沒有 syscall / trap / 權限檢查。
- 記憶體保護與隔離並不存在；程式可以透過 `Memory.poke` 任意修改 RAM。
- 這是為了教學簡化，讓學習者能專注在 OS 的核心概念與演算法。

儘管如此，這個迷你 OS 已經展示了真實 OS 的幾個核心工作：

- 將硬體細節抽象化
- 管理記憶體
- 提供 I/O 驅動
- 實作語言執行環境所需的執行期服務
- 在效能與實作複雜度之間做取捨

---

## 11. 建議實作順序與檢查清單

### 建議順序

1. **`Memory`**：先完成 `init`、`peek`、`poke`，再實作 `alloc` / `deAlloc`。
2. **`Array`**：包裝 `Memory.alloc` / `deAlloc`。
3. **`Math`**：建立 `powersOfTwo`，完成乘法、除法、平方根與簡單函式。
4. **`Screen`**：先 `drawPixel`，再 `drawLine`、`drawRectangle`、`drawCircle`。
5. **`Output`**：使用已提供的字型表，完成游標與字元輸出。
6. **`String`**：完成固定容量字串與整數轉換。
7. **`Keyboard`**：以 `Memory.peek(24576)` 為基礎，完成輸入與回顯。
8. **`Sys`**：完成開機初始化、停止、等待與錯誤處理。

### 完成檢查清單

- [ ] `Memory.peek` / `poke` 能正確讀寫任意 RAM 位址
- [ ] `Memory.alloc` 回傳的區塊位於 heap 內且互不重疊
- [ ] `Memory.deAlloc` 能讓空間被重新配置
- [ ] `Array.new` / `dispose` 正常
- [ ] `Math.multiply` 通過有號數與溢位測試
- [ ] `Math.divide` 正確處理正負數與除數溢位
- [ ] `Math.sqrt(32767) == 181`
- [ ] `Screen.drawPixel` 能正確設定單一位元
- [ ] `Screen.drawLine` 能畫出四個方向的線
- [ ] `Screen.drawCircle` 能畫出實心圓且 `r <= 181`
- [ ] `Output` 能顯示完整字型與正確換行
- [ ] `String` 的長度、附加、刪除、整數轉換正確
- [ ] `Keyboard.readChar` 能等待按下與放開
- [ ] `Keyboard.readLine` 支援 backspace
- [ ] `Keyboard.readInt` 能解析負數
- [ ] `Sys.init` 能依序初始化並呼叫 `Main.main`
- [ ] `Sys.wait` 能等待約指定毫秒
- [ ] Pong 能使用自製 OS 正常執行

---

## 12. 參考資料

- Nand to Tetris, Chapter 12: Operating System（`lecture 12.pdf`）
- 《The Elements of Computing Systems》第 12 章
- nand2tetris 官方專案 12 原始碼與測試檔
- 本資料夾中的 `*.jack`、`*.tst`、`*.cmp` 與測試說明檔
