# memo

## operator ? / ?. / ??

| 構文        | 具体例                 | 結果          | 意味                                            |
| ----------- | ---------------------- | ------------- | ----------------------------------------------- |
| `a ? b : c` | `1 > 0 ? 'yes' : 'no'` | `'yes'`       | 条件`a`が真なら`b`、偽なら`c`                   |
| `a?.[i]`    | `arr?.[i]`             | `arr[i]`      | `arr[i]`があれば`arr[i]`                        |
|             |                        | `undefined`   | `arr[i]`がなければundefined、エラーにしない     |
| `a?.b`      | `obj?.['key']`         | `'obj['key']` | `obj['key']`があれば`obj['key']`を取得          |
|             |                        | `undefined`   | `obj['key']`がなければundefined、エラーにしない |
| `a?.b()`    | `obj?.fn()`            | `'obj.fn()'`  | `obj.fn`があればメソッド`fn`を実行              |
|             |                        | `undefined`   | `obj.fn`がなければ何もしない、エラーにしない    |
| `a?.()`     | `fn?.()`               | `fn()`        | 関数`fn`があれば実行                            |
|             |                        | `undefined`   | 関数`fn`がなければ何もしない、エラーにしない    |
| `a ?? b`    | `undefined ?? 1`       | `1`           | `undefined`なら`1`                              |
|             | `null ?? 1`            | `1`           | `null`なら`1`                                   |
|             | `0 ?? 1`               | `0`           | `0`はそのまま                                   |
|             | `'' ?? 'abc'`          | `''`          | 空文字はそのまま                                |
| `a ??= b`   | `x=val0;x ??= val`     | `x = val0`    | `x`に値があればそのまま                         |
|             | `x ??= val`            | `x = val`     | `x`が未定義なら代入                             |

`arr[i]=(arr[i]??0)+1;`　　　`arr[i]`が定義済みならば＋１、未定義ならば１

`obj[key]=(obj[key]??0)+1`　　　`obj[key]`が定義済みならば＋１、未定義ならば１

`(arr[i] ??= []).push(val)`　　　`arr[i]`が未定義ならば、新たにArray定義してvalを追加

`(obj[key] ??= []).push(val)`　　　`obj[key]`が未定義ならば、新たにArray定義してvalを追加

## Builtin Object

JavaScriptの代表的な標準データオブジェクト（組み込みオブジェクト）について、主なプロパティとメソッドを整理します。

### `Object`（全オブジェクトの基底）

| 種別             | 名前                                | 概要                                                               |
| ---------------- | ----------------------------------- | ------------------------------------------------------------------ |
| **静的メソッド** | `Object.keys(obj)`                  | 列挙可能な自身の文字列キー配列を返す                               |
| **静的メソッド** | `Object.values(obj)`                | 列挙可能な自身の値配列を返す                                       |
| **静的メソッド** | `Object.entries(obj)`               | `[key, value]` ペアの配列を返す                                    |
| **静的メソッド** | `Object.assign(target, ...sources)` | ソースからターゲットへ列挙可能なプロパティをコピーする             |
| **静的メソッド** | `Object.freeze(obj)`                | オブジェクトを凍結し、変更・追加・削除を防ぐ                       |
| **静的メソッド** | `Object.fromEntries(iterable)`      | キーと値のペアからオブジェクトを生成する                           |
| **プロトタイプ** | `hasOwnProperty(prop)`              | 自身に直接そのプロパティを持つか判定する（`Object.hasOwn()` 推奨） |
| **プロトタイプ** | `toString()`                        | オブジェクトの文字列表現を返す                                     |

### `Array`（配列）

| 種別             | 名前                                     | 概要                                                             |
| ---------------- | ---------------------------------------- | ---------------------------------------------------------------- |
| **プロパティ**   | `length`                                 | 配列の要素数（最大インデックス + 1）                             |
| **静的メソッド** | `Array.isArray(val)`                     | 値が配列かどうかを判定する                                       |
| **静的メソッド** | `Array.from(arrayLike, mapFn?)`          | 反復可能オブジェクトや配列風オブジェクトから配列を作る           |
| **プロトタイプ** | `push(...items)` / `pop()`               | 末尾に要素を追加 / 末尾の要素を削除して返す                      |
| **プロトタイプ** | `unshift(...items)` / `shift()`          | 先頭に要素を追加 / 先頭の要素を削除して返す                      |
| **プロトタイプ** | `map(callback)`                          | 各要素を変換した新しい配列を返す                                 |
| **プロトタイプ** | `filter(callback)`                       | 条件を満たす要素だけの新しい配列を返す                           |
| **プロトタイプ** | `find(callback)` / `findIndex(callback)` | 条件を満たす最初の要素 / そのインデックスを返す                  |
| **プロトタイプ** | `reduce(callback, initial?)`             | 要素を左から右へ累積処理し単一の値を返す                         |
| **プロトタイプ** | `some(callback)` / `every(callback)`     | 1つ以上が条件を満たすか / すべてが条件を満たすか判定する         |
| **プロトタイプ** | `includes(val, fromIndex?)`              | 指定した要素が含まれるか判定する                                 |
| **プロトタイプ** | `slice(start?, end?)`                    | 指定範囲を切り出した浅いコピーの配列を返す                       |
| **プロトタイプ** | `splice(start, deleteCount?, ...items)`  | 要素の削除・置換・挿入を行い、削除した要素の配列を返す（破壊的） |
| **プロトタイプ** | `toSorted(compareFn?)` / `toReversed()`  | 元の配列を変更せずソート / 反転した新しい配列を返す              |
| **プロトタイプ** | `join(separator?)`                       | 要素を区切り文字で連結した文字列を返す                           |

### `String`（文字列）

| 種別             | 名前                                                   | 概要                                                            |
| ---------------- | ------------------------------------------------------ | --------------------------------------------------------------- |
| **プロパティ**   | `length`                                               | UTF-16コードユニット数（文字列の長さ）                          |
| **プロトタイプ** | `at(index)` / `charAt(index)`                          | 指定インデックスの文字を取得する（`at` は負のインデックス対応） |
| **プロトタイプ** | `includes(search, pos?)`                               | 部分文字列が含まれるか判定する                                  |
| **プロトタイプ** | `startsWith(search, pos?)` / `endsWith(search, len?)`  | 指定文字列で始まるか / 終わるか判定する                         |
| **プロトタイプ** | `indexOf(search, pos?)`                                | 最初に一致した位置を返す（見つからなければ `-1`）               |
| **プロトタイプ** | `slice(start, end?)`                                   | 部分文字列を抽出して返す                                        |
| **プロトタイプ** | `split(separator, limit?)`                             | 区切り文字で分割した配列を返す                                  |
| **プロトタイプ** | `trim()` / `trimStart()` / `trimEnd()`                 | 前後 / 先頭 / 末尾の空白文字を除去した文字列を返す              |
| **プロトタイプ** | `replace(pattern, repl)` / `replaceAll(pattern, repl)` | 一致箇所を置換した新しい文字列を返す                            |
| **プロトタイプ** | `toLowerCase()` / `toUpperCase()`                      | 小文字 / 大文字に変換した文字列を返す                           |
| **プロトタイプ** | `padStart(len, pad?)` / `padEnd(len, pad?)`            | 指定長になるよう先頭 / 末尾をパディングする                     |

### `Number` / `Math`（数値・数学演算）

`Number`

| 種別               | 名前                                                      | 概要                                                            |
| ------------------ | --------------------------------------------------------- | --------------------------------------------------------------- |
| **静的プロパティ** | `Number.MAX_SAFE_INTEGER` / `Number.MIN_SAFE_INTEGER`     | 安全に扱える整数の最大値（$2^{53}-1$）・最小値（$-(2^{53}-1)$） |
| **静的プロパティ** | `Number.NaN` / `Number.POSITIVE_INFINITY`                 | 非数（NaN）・正の無限大                                         |
| **静的メソッド**   | `Number.isNaN(val)` / `Number.isFinite(val)`              | 厳密に `NaN` か / 有限数か判定する                              |
| **静的メソッド**   | `Number.isInteger(val)` / `Number.isSafeInteger(val)`     | 整数か / 安全な整数か判定する                                   |
| **静的メソッド**   | `Number.parseInt(str, radix?)` / `Number.parseFloat(str)` | 文字列を整数 / 浮動小数点数に変換する                           |
| **プロトタイプ**   | `toFixed(digits?)`                                        | 小数点以下を指定桁数に丸めた文字列を返す                        |

`Math`

| 種別               | 名前                                               | 概要                              |
| ------------------ | -------------------------------------------------- | --------------------------------- |
| **静的プロパティ** | `Math.PI` / `Math.E`                               | 円周率 / ネイピア数               |
| **静的メソッド**   | `Math.floor(x)` / `Math.ceil(x)` / `Math.round(x)` | 切り捨て / 切り上げ / 四捨五入    |
| **静的メソッド**   | `Math.trunc(x)` / `Math.abs(x)`                    | 小数部切り捨て / 絶対値           |
| **静的メソッド**   | `Math.min(...vals)` / `Math.max(...vals)`          | 最小値 / 最大値を返す             |
| **静的メソッド**   | `Math.random()`                                    | `0` 以上 `1` 未満の擬似乱数を返す |

### `Date`（日付・時刻）

| 種別                               | 名前                                                        | 概要                                           |
| ---------------------------------- | ----------------------------------------------------------- | ---------------------------------------------- |
| **静的メソッド**                   | `Date.now()`                                                | 1970-01-01T00:00:00Z からの経過ミリ秒を返す    |
| **静的メソッド**                   | `Date.parse(str)`                                           | 日付文字列をタイムスタンプ（ミリ秒）に変換する |
| **プロトタイプ（取得・ローカル）** | `getFullYear()` / `getMonth()` / `getDate()`                | 年 / 月（0〜11） / 日（1〜31）を取得する       |
| **プロトタイプ（取得・ローカル）** | `getDay()` / `getHours()` / `getMinutes()` / `getSeconds()` | 曜日（0〜6） / 時 / 分 / 秒を取得する          |
| **プロトタイプ（UTC版）**          | `getUTCFullYear()` / `getUTCMonth()` / `getUTCDate()` など  | 各取得メソッドの UTC 版                        |
| **プロトタイプ（変換）**           | `toISOString()` / `toLocaleDateString(locales?, opts?)`     | ISO 8601 形式文字列 / ローカル日付文字列を返す |
| **プロトタイプ（タイムスタンプ）** | `getTime()` / `setTime(ms)`                                 | エポックミリ秒の取得 / 設定                    |

### `Map` / `Set`（コレクション）

`Map`（キーと値のペア、任意の型をキーに可能）

| 種別             | 名前                                                | 概要                                                    |
| ---------------- | --------------------------------------------------- | ------------------------------------------------------- |
| **プロパティ**   | `size`                                              | エントリ数                                              |
| **プロトタイプ** | `set(key, val)` / `get(key)`                        | キーと値を設定（チェーン可能） / キーに対応する値を取得 |
| **プロトタイプ** | `has(key)` / `delete(key)` / `clear()`              | キーの存在確認 / 削除 / 全削除                          |
| **プロトタイプ** | `keys()` / `values()` / `entries()` / `forEach(cb)` | キー・値・ペアのイテレータ取得 / 反復処理               |

`Set`（一意な値の集合）

| 種別             | 名前                                                | 概要                                  |
| ---------------- | --------------------------------------------------- | ------------------------------------- |
| **プロパティ**   | `size`                                              | 要素数                                |
| **プロトタイプ** | `add(val)` / `has(val)` / `delete(val)` / `clear()` | 要素を追加 / 存在確認 / 削除 / 全削除 |
| **プロトタイプ** | `keys()` / `values()` / `entries()` / `forEach(cb)` | イテレータ取得 / 反復処理             |

### `JSON` / `RegExp` / `Promise`

`JSON`

**静的メソッド:** `JSON.parse(text, reviver?)`（JSON文字列をJS値へ変換）、`JSON.stringify(value, replacer?, space?)`（JS値をJSON文字列へ変換）

`RegExp`

**プロパティ:** `source`（パターン文字列）、`flags`（フラグ文字列）、`lastIndex`（次回マッチ開始位置）

**プロトタイプメソッド:** `test(str)`（マッチするかの真偽値）、`exec(str)`（マッチ詳細配列または `null`）

`Promise`

**静的メソッド:** `Promise.all(iterable)`（全成功で配列、1つ失敗で即拒否）、`Promise.allSettled(iterable)`（全完了を待ち結果配列を返す）、`Promise.race(iterable)`（最初に settled になった結果）、`Promise.any(iterable)`（最初に成功した結果）

**プロトタイプメソッド:** `then(onFulfilled, onRejected?)`、`catch(onRejected)`、`finally(onFinally)`

---

## sub...

| Type        | Contiguous | Order Matters |
| ----------- | ---------- | ------------- |
| substring   | Yes        | Yes           |
| subsequence | No         | Yes           |
| subset      | No         | No            |

## Question Pattern

### 1. 全探索 (Brute Force)

全ての区間や組み合わせを試す。

```js
for(let i=0;i<n;i++){
    for(let j=i;j<n;j++){
        ...
    }
}
```

- O(n²), O(n³)

- Subarray Sum

### 2. Two Pointers

左右から探索。ソート済み　＞　左右から縮める

```js
let l=0,r=n-1;
while(l<r){
    ...
}
```

- Two Sum II
- Container With Most Water
- Valid Palindrome
- 3Sum

### 3. Sliding Window

連続部分配列を扱う。最長、最短、連続区間

```js
let l=0;

for(let r=0;r<n;r++){
    ...
    while(condition){
        l++;
    }
}
```

- Longest Substring Without Repeating Characters
- Max Consecutive Ones III
- Minimum Size Subarray Sum

### 4. Prefix Sum

区間和を高速化。区間和、部分配列の和

```js
prefix[i + 1] = prefix[i] + nums[i];
```

区間和:

```text
prefix[r+1]-prefix[l]
```

- Range Sum Query
- Subarray Sum Equals K

### 5. Prefix Sum + HashMap

部分配列の個数を数える定番。
条件を満たす部分配列の個数

```js
sum += x;
ans += cnt.get(sum - k) || 0;
cnt.set(sum, (cnt.get(sum) || 0) + 1);
```

- Subarray Sum Equals K
- Binary Subarrays With Sum
- Count Number of Nice Subarrays
- Subarray Sums Divisible by K

### 6. Monotonic Stack

単調増加・単調減少スタック。次に大きい要素、次に小さい要素

```js
while (st.length && nums[st.at(-1)] < nums[i]) {
  st.pop();
}
```

- Daily Temperatures
- Next Greater Element
- Largest Rectangle in Histogram

### 7. Monotonic Queue (Deque)

スライディングウィンドウの最大値・最小値。区間最大、区間最小

- Sliding Window Maximum

### 8. Binary Search

探索空間を半分にする。ソート済み　＞　答えを二分探索

```js
while (l <= r) {
  const m = (l + r) >> 1;
}
```

- Search Insert Position
- Find Peak Element

### 9. Binary Search on Answer

答えそのものを二分探索。最小値、最大値を求める

- Koko Eating Bananas
- Capacity To Ship Packages

### 10. Hash Set / Hash Map

出現確認。存在判定、重複判定、頻度集計

```js
const s = new Set();
```

- Contains Duplicate
- Longest Consecutive Sequence
- Two Sum

### 11. Sorting

並び替えて解く。順序が重要

```js
nums.sort((a, b) => a - b);
```

- Merge Intervals
- 3Sum
- Meeting Rooms

### 12. Greedy

その時点で最善を選ぶ。最適解を構築

- Jump Game
- Gas Station
- Partition Labels

### 13. Dynamic Programming (DP)

過去の結果を利用。i番目までの最適解

- House Robber
- Maximum Subarray
- Coin Change

t

### 14. Heap (Priority Queue)

最大値・最小値を頻繁に取得。Top K、優先順位

- Kth Largest Element
- Top K Frequent Elements

### LeetCodeの見分け方　配列

| 問題文のキーワード          | 解法候補                    |
| --------------------------- | --------------------------- |
| sorted                      | Two Pointers, Binary Search |
| subarray sum                | Prefix Sum                  |
| count subarrays             | Prefix Sum + HashMap        |
| longest / shortest subarray | Sliding Window              |
| next greater                | Monotonic Stack             |
| window maximum              | Monotonic Queue             |
| top k                       | Heap                        |
| minimum feasible value      | Binary Search on Answer     |
| maximum/minimum ending at i | DP                          |

```
連続区間？
↓
Yes → Sliding Window / Prefix Sum

個数を数える？
↓
Yes → Prefix Sum + HashMap

次に大きい・小さい？
↓
Yes → Monotonic Stack

最長・最短？
↓
Yes → Sliding Window

最適解？
↓
Yes → DP or Greedy
```

### LeetCodeの見分け方　グラフ

| 問題文のキーワード                  | 解法候補              |
| ----------------------------------- | --------------------- |
| connected / connectivity            | DFS, BFS, Union-Find  |
| connected components                | DFS, BFS, Union-Find  |
| same group / same component         | Union-Find            |
| union / merge groups                | Union-Find            |
| cycle / redundant connection        | Union-Find, DFS       |
| can reach / reachable               | DFS, BFS              |
| all paths                           | DFS                   |
| island / region / area              | DFS, BFS              |
| shortest path                       | BFS                   |
| minimum number of steps             | BFS                   |
| level / layer                       | BFS                   |
| multi-source                        | Multi-source BFS      |
| weighted shortest path              | Dijkstra              |
| negative edge                       | Bellman-Ford          |
| dependency / prerequisite           | Topological Sort      |
| course schedule / ordering          | Topological Sort      |
| directed cycle                      | DFS, Topological Sort |
| indegree                            | Topological Sort      |
| bipartite / two colors              | BFS, DFS              |
| color / alternate colors            | BFS, DFS              |
| minimum spanning tree               | Kruskal, Prim         |
| connect all nodes with minimum cost | MST                   |
| minimum cost to connect             | Kruskal, Prim         |
| ancestor / subtree                  | DFS                   |
| tree diameter                       | DFS, BFS              |
| tree depth / height                 | DFS, BFS              |
| clone graph                         | DFS, BFS              |

```
「最短距離」？
      ↓ Yes
     BFS

「到達できるか？」
      ↓
DFS / BFS

「連結成分を全部調べる？」
      ↓
DFS / BFS

「辺を追加していって、
同じグループか判定する？」
      ↓
Union-Find

「この辺を追加するとcycle？」
      ↓
Union-Find

「依存関係・順序？」
      ↓
DFS / BFS
（Topological Sort）

「重み付き最短経路？」
      ↓
Dijkstra など
```

---

## sleep function

```js
const sleep = (ms) => new Promise((res) => setTimeout(res, ms));
```

---

## 2d Array

```js
let a = Array(10)
  .fill()
  .map((x) => Array(10).fill(0);
```

---

## Count Lowercase

```js
const fn = (s) => {
  let c = Array(26).fill(0);
  for (let i of s) c[i.charCodeAt(0) - 97]++;
  let a = {};
  for (let i = 0; i < 26; i++) {
    if (c[i] > 0) a[String.fromCharCode(i + 97)] = c[i];
  }
  return a;
};
```

---

## Monotonic stack

```js
function nextGreaterElement(nums) {
  const result = new Array(nums.length).fill(-1); // 見つからない場合は -1
  const stack = []; // インデックスを保存する単調減少スタック

  for (let i = 0; i < nums.length; i++) {
    // スタックが空でなく、現在の要素がスタックのトップの要素より大きい場合
    while (stack.length > 0 && nums[i] > nums[stack[stack.length - 1]]) {
      const index = stack.pop(); // 条件を満たした要素のインデックスを取り出す
      result[index] = nums[i]; // その要素の「次に大きい数」を確定
    }
    stack.push(i); // 現在のインデックスをスタックに保存
  }

  return result;
}

const nums = [2, 1, 2, 4, 3];
console.log(nextGreaterElement(nums)); // [4, 2, 4, -1, -1]
```

```js
function findNearestSmaller(heights) {
    const n = heights.length;
    const leftSmaller = new Array(n).fill(-1);  // 左側に低い棒がない場合は -1
    const rightSmaller = new Array(n).fill(n);  // 右側に低い棒がない場合は 配列の長さ(n)
    const stack = []; // インデックスを保持する単調増加スタック

    for (let i = 0; i < n; i++) {
        // スタックのトップにある棒が、現在の棒（heights[i]）以上なら、
        // そのトップの棒にとって「現在の棒」が【右側の最初の低い棒】になる
        while (stack.length > 0 && heights[stack[stack.length - 1]] >= heights[i]) {
            const poppedIndex = stack.pop();
            rightSmaller[poppedIndex] = i;
        }

        // ループのこの時点で、スタックのトップにある棒は必ず現在の棒より低い。
        // つまり、それが現在の棒にとっての【左側の最初の低い棒】になる
        if (stack.length > 0) {
            leftSmaller[i] = stack[stack.length - 1];
        }

        stack.push(i); // 現在の棒のインデックスをスタックに追加
    }

    return { leftSmaller, rightSmaller };
}

const heights =［2, 1, 5, 6, 2, 3］;
const result = findNearestSmaller(heights);

console.log("左側の低い棒(Index):", result.leftSmaller); // [-1, -1, 1, 2, 1, 4]
console.log("右側の低い棒(Index):", result.rightSmaller); // [ 1,  6, 4, 4, 6, 6]
```

---

## Kadane"s algorithm

```js
function maxSubarraySum(nums) {
  if (nums.length == 0) return 0;
  let currentSum = nums[0];
  let maxSum = nums[0];
  for (let i = 1; i < nums.length; i++) {
    currentSum = Math.max(nums[i], currentSum + nums[i]);
    maxSum = Math.max(maxSum, currentSum);
  }
  return maxSum;
}

const nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4];
console.log(maxSubarraySum(nums)); //  [4, -1, 2, 1]
```

---

## Union find

```js
const union = (n, e) => {
  let a = Array(n)
    .fill()
    .map((_, i) => i);
  let b = Array(n).fill(1);

  for (let [i1, i2] of e) {
    let c1 = a[i1],
      c2 = a[i2];
    if (c1 == c2) continue;
    if (b[c1] < b[c2]) [c1, c2] = [c2, c1];
    for (let i = 0; i < n; i++) if (a[i] == c2) a[i] = c1;
    b[c1] += b[c2];
    b[c2] = 0;
  }

  for (let i = 0; i < n; i++) console.log([i, a[i], b[i]]);
};

((n = 8),
  (e = [
    [0, 1],
    [2, 3],
    [1, 2],
    [4, 5],
    [5, 6],
    [1, 2],
  ]));
union(n, e);
```

```js
const unionFind = (n, e) => {
  let a = Array(n)
    .fill()
    .map((_, i) => i);
  let b = Array(n).fill(1);
  for (let [i1, i2] of e) {
    while (a[i1] != i1) {
      //a[i1] = a[a[i1]]; //path compression
      i1 = a[i1];
    }
    while (a[i2] != i2) {
      //a[i2] = a[a[i2]]; //path compresssion
      i2 = a[i2];
    }
    if (i1 == i2) continue;
    if (b[i1] < b[i2]) [i1, i2] = [i2, i1];
    a[i2] = i1;
    b[i1] += b[i2];
  }

  for (let i = 0; i < n; i++) {
    const ii = find(i);
    console.log([i, ii, b[ii]]);
  }
};

((n = 8),
  (e = [
    [0, 1],
    [2, 3],
    [1, 2],
    [4, 5],
    [5, 6],
    [1, 2],
  ]));
unionFind(n, e);
```

---

## Merge Sort

```js
const mergeSort = (arr) => {
  if (arr.length < 2) return arr;
  const n = arr.length >> 1;
  const arr1 = mergeSort(arr.slice(0, n)),
    arr2 = mergeSort(arr.slice(n));
  let a = [],
    i1 = 0,
    i2 = 0;
  while (i1 < arr1.length && i2 < arr2.length) {
    if (arr1[i1] < arr2[i2]) a.push(arr1[i1++]);
    else a.push(arr2[i2++]);
  }
  a.push(...arr1.slice(i1), ...arr2.slice(i2));
  return a;
};
```

---

## TreeNode

### use function

```js
const TreeNode = (val, left = null, right = null) => ({ val, left, right });

const n = TreeNode(val, left, right);

const n = TreeNode(1, TreeNode(2), TreeNode(3));

const root = TreeNode(1);
root.left = TreeNode(2);
root.right = TreeNode(3);
```

### use class

```js
class TreeNode {
  constructor(val = 0, left = null, right = null) {
    this.val = val;
    this.left = left;
    this.right = right;
  }
}

const n = new TreeNode(val, left, right);
```

### array to binary tree, using function

```js
const TreeNode = (val, left = null, right = null) => ({ val, left, right });

const buildTree = (arr) => {
  if (!arr.length) return null;
  const root = TreeNode(arr[0]);
  const queue = [root];
  let i = 1;

  while (queue.length && i < arr.length) {
    const node = queue.shift();
    if (arr[i] != null) {
      node.left = TreeNode(arr[i]);
      queue.push(node.left);
    }
    i++;
    if (i < arr.length && arr[i] != null) {
      node.right = TreeNode(arr[i]);
      queue.push(node.right);
    }
    i++;
  }

  return root;
};

const arr = [0, 1, 2, 3, null, null, 6];
const root = buildTree(arr);

console.log(root);
console.log(JSON.stringify(root, null, 2));
```

or without shift()

```js
const buildTree = (arr) => {
  if (!arr.length) return null;
  const root = TreeNode(arr[0]);
  const queue = [root];
  let head = 0;
  let i = 1;

  while (head < queue.length && i < arr.length) {
    const node = queue[head++];
    if (arr[i] != null) {
      node.left = TreeNode(arr[i]);
      queue.push(node.left);
    }
    i++;
    if (i < arr.length && arr[i] != null) {
      node.right = TreeNode(arr[i]);
      queue.push(node.right);
    }
    i++;
  }

  return root;
};
```

---

## Trie

```js
let tr = {};

const add = (s) => {
  let n = tr;
  for (let i of s) {
    n[i] ??= {};
    n = n[i];
  }
  n.end = true;
  n.word = s;
};

const exist = (s) => {
  let n = tr;
  for (let i of s) {
    if (!n[i]) return false;
    n = n[i];
  }
  return n.end == true;
};

const pref = (p) => {
  let n = tr;
  for (let i of p) {
    if (!n[i]) return false;
    n = n[i];
  }
  return true;
};

add("abc");
add("abd");
add("abea");
add("bcd");
add("abcde");

console.log(Object.entries(tr));

console.log(exist("abc"));
console.log(exist("abcd"));
console.log(exist("abe"));

console.log(pref("ab"));
console.log(pref("abcd"));
console.log(pref("ac"));
```

---

## Shortest path

### Label Correcting

```js
const shortestPath = (n, a, s) => {
  let b = Array(n).fill(Infinity);
  b[s] = 0;
  let q = [s];
  while (q.length) {
    let q0 = [];
    while (q.length) {
      const i0 = q.pop();
      for (let [i1, w] of a[i0]) {
        let c = b[i0] + w;
        if (c >= b[i1]) continue;
        b[i1] = c;
        q0.push(i1);
      }
    }
    q = q0;
  }
  return b;
};

const n = 4;
let a = Array(n)
  .fill()
  .map(() => []);
for (let [i1, i2, w] of [
  [0, 1, 2],
  [0, 2, 5],
  [1, 2, 1],
  [2, 3, 3],
]) {
  a[i1].push([i2, w]);
  a[i2].push([i1, w]);
}

console.log(shortestPath(n, a, 0));
```

### Dijkstra method

```js
const dijkstra = (n, a, s) => {
  let d = Array(n).fill(Infinity);
  let q = [[s, 0]];
  d[s] = 0;
  while (q.length) {
    q.sort((x1, x2) => x2[1] - x1[1]);
    let [i0, t0] = q.pop();
    if (t > d[i0]) continue;
    for (let [i1, w] of a[i0]) {
      let t1 = t0 + w;
      if (t1 >= d[i1]) continue;
      d[i1] = t1;
      q.push([i1, t1]);
    }
  }
  return d;
};

const n = 4;
let a = Array(n)
  .fill()
  .map(() => []);
for (let [i1, i2, w] of [
  [0, 1, 2],
  [0, 2, 5],
  [1, 2, 1],
  [2, 3, 3],
]) {
  a[i1].push([i2, w]);
  a[i2].push([i1, w]);
}

console.log(dijkstra(n, a, 0));
```

---

## Heap

Keep an array, to which new elements are added, in a constantly sorted state.
Javascript does not has heap function, so implement your own heap functions.
Or keep the sorted order using binary search instead of a heap.

```js

```

```js
class Heap {
  constructor(cmp = (x1, x2) => x1 - x2) {
    this.data = [];
    this.cmp = cmp;
  }

  get size() {
    return this.data.length;
  }

  peek() {
    return this.data[0];
  }

  push(x) {
    this._move(this.data.push(x) - 1, x, -1);
  }

  pop() {
    const h = this.data;
    const top = h[0];
    const last = h.pop();
    if (h.length > 0) this._move(0, last, 1);
    return top;
  }

  _move(i, x, dir) {
    const h = this.data;
    const cmp = this.cmp;
    while (true) {
      let j;
      if (dir < 0) {
        if (i === 0) break;
        j = (i - 1) >> 1;
        if (cmp(h[j], x) <= 0) break;
      } else {
        j = i * 2 + 1;
        if (j >= h.length) break;
        if (j + 1 < h.length && cmp(h[j + 1], h[j]) < 0) j++;
        if (cmp(x, h[j]) <= 0) break;
      }
      h[i] = h[j];
      i = j;
    }
    h[i] = x;
  }
}
```

min heap:

```js
const minH = new MinHeap();
minH.push(5);
minH.push(2);
minH.push(8);
console.log(minH.pop()); // 2
```

max heap:

```js
const maxH = new MinHeap((x1, x2) => x2 - x1);
maxH.push(5);
maxH.push(2);
maxH.push(8);
console.log(maxH.pop()); // 8
```

stream median

```js
class MedianFinder {
  constructor() {
    this.lower = new MinHeap((x1, x2) => x2 - x1); // 下半分（最大値が先頭）
    this.upper = new MinHeap(); // 上半分（最小値が先頭）
  }

  addNum(num) {
    this.lower.push(num);
    this.upper.push(this.lower.pop());
    if (this.lower.size < this.upper.size) this.lower.push(this.upper.pop());
  }

  findMedian() {
    return this.lower.size > this.upper.size
      ? this.lower.peek()
      : (this.lower.peek() + this.upper.peek()) / 2;
  }
}

const data = [4, 2, 8, 10, 6, 0, 12];
const mf = new MedianFinder();
for (let x of data) {
  const median = mf.addAndFindMedian(x);
  console.log({ x, median });
}
```

min-heap using binary search

```js
function findIndex(arr, value) {
  let l = 0,
    r = arr.length;
  while (l < r) {
    const m = (l + r) >> 1;
    [l, r] = arr[m] < value ? [m + 1, r] : [l, m];
    // [l, r] = arr[m] > value ? [m + 1, r] : [l, m]; // max-heap
  }
  return l;
}

function insertSorted(arr, value) {
  const idx = findIndex(arr, value);
  arr.splice(idx, 0, value);
  return idx;
}

function removeSorted(arr, value) {
  const idx = findIndex(arr, value);
  if (idx < arr.length && arr[idx] == value) {
    arr.splice(idx, 1);
    return true;
  }
  return false;
}

const nums = [];
insertSorted(nums, 10);
insertSorted(nums, 3);
insertSorted(nums, 7);
insertSorted(nums, 7);
console.log(nums); // [3, 7, 7, 10]

removeSorted(nums, 7);
console.log(nums); // [3, 7, 10]
```

---

---

---
