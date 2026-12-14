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

`(arr[i] ??= []).push(val)`　　　`arr[i]`がArray未定義ならば、新たにArray定義してvalを追加

`(obj[key] ??= []).push(val)`　　　`obj[key]`がArray未定義ならば、新たにArray定義してvalを追加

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

Min-heap Function

```js
let heap = [];

const set = (x) => {
  let i = heap.length;
  while (i > 0) {
    const p = (i - 1) >> 1;
    if (heap[p] <= x) break;
    heap[i] = heap[p];
    i = p;
  }
  heap[i] = x;
};

const get = () => {
  const x = heap.pop(),
    n = heap.length;
  if (!n) return x;
  const a = heap[0];
  let i = 0;
  while (true) {
    let c = i * 2 + 1;
    if (c >= n) break;
    if (heap[c + 1] < heap[c]) c++;
    if (heap[c] >= x) break;
    heap[i] = heap[c];
    i = c;
  }
  heap[i] = x;
  return a;
};
```

Min-heap Class

```js
class MinHeap {
  constructor(nums) {
    this.heap = [...nums].sort((x1, x2) => x1 - x2);
  }

  set(x) {
    const a = this.heap;
    let i = a.length;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (a[p] <= x) break;
      a[i] = a[p];
      i = p;
    }
    a[i] = x;
  }

  get() {
    const a = this.heap,
      x = a.pop(),
      n = a.length;
    if (!n) return x;
    const b = a[0];
    let i = 0;
    while (true) {
      let c = i * 2 + 1;
      if (c >= n) break;
      if (a[c + 1] < a[c]) c++;
      if (a[c] >= x) break;
      a[i] = a[c];
      i = c;
    }
    a[i] = x;
    return b;
  }

  top() {
    return this.heap[0];
  }

  size() {
    return this.heap.length;
  }
}
```

General heap Class

```js
class Heap {
  constructor(fn1 = (a, b) => a < b) {
    this.data = [];
    this.fn1 = fn1;
  }
  size() {
    return this.data.length;
  }
  isEmpty() {
    return this.data.length == 0;
  }
  top() {
    return this.data[0];
  }
  push(value) {
    const a = this.data;
    a.push(value);
    let i = a.length - 1;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.fn1(a[p], a[i])) break;
      [a[p], a[i]] = [a[i], a[p]];
      i = p;
    }
  }
  pop() {
    const a = this.data;
    if (a.length == 0) return undefined;
    if (a.length == 1) return a.pop();
    const top = a[0];
    a[0] = a.pop();
    let i = 0;
    while (true) {
      let l = i * 2 + 1;
      let r = i * 2 + 2;
      let id = i;
      if (l < a.length && !this.fn1(a[id], a[l])) id = l;
      if (r < a.length && !this.fn1(a[id], a[r])) id = r;
      if (id == i) break;
      [a[i], a[id]] = [a[id], a[i]];
      i = id;
    }
    return top;
  }
}
```

min heap:

```js
const h = new Heap((a, b) => a < b);

h.push(5);
h.push(2);
h.push(8);

console.log(h.pop()); // 2
```

max heap:

```js
const h = new Heap((a, b) => a > b);

h.push(5);
h.push(2);
h.push(8);

console.log(h.pop()); // 8
```

オブジェクト 1. score 降順、2. name 昇順

```js
const h = new Heap((a, b) => {
  if (a.score !== b.score) return a.score > b.score;
  else return a.name < b.name;
});
```

---

---

---

# Easy Problems

# Javascript

## Create Hello World Function

https://leetcode.com/problems/create-hello-world-function/description/

```js
/*
 * @return {Function}
 */
const createHelloWorld = () => {
  return () => "Hello World";
};

/*
 * const f = createHelloWorld();
 * f(); // "Hello World"
 */
```

## Counter

https://leetcode.com/problems/counter/description/

```js
/*
 * @param {number} n
 * @return {Function} counter
 */
const createCounter = (n) => () => n++;

/*
 * const counter = createCounter(10)
 * counter() // 10
 * counter() // 11
 * counter() // 12
 */
```

## Counter Ⅱ

https://leetcode.com/problems/counter-ii/description/

```js
/*
 * @param {integer} init
 * @return { increment: Function, decrement: Function, reset: Function }
 */
const createCounter = (init) => {
  let val = init;
  const increment = () => ++val;
  const decrement = () => --val;
  const reset = () => {
    val = init;
    return val;
  };

  return { increment, decrement, reset };
};

/*
 * const counter = createCounter(5)
 * counter.increment(); // 6
 * counter.reset(); // 5
 * counter.decrement(); // 4
 */
```

## Apply Transform Over Each Element In Array

https://leetcode.com/problems/apply-transform-over-each-element-in-array/description/

```js
/*
 * @param {number[]} arr
 * @param {Function} fn
 * @return {number[]}
 */
const map = (arr, fn) => {
  let a = [];
  for (let i = 0; i < arr.length; i++) a[i] = fn(arr[i], i);
  return a;
};
```

## Filter Elements From Array

https://leetcode.com/problems/filter-elements-from-array/description/

```js
/*
 * @param {number[]} arr
 * @param {Function} fn
 * @return {number[]}
 */
const filter = (arr, fn) => {
  let a = [];
  for (let i = 0; i < arr.length; i++) {
    if (fn(arr[i], i)) a.push(arr[i]);
  }
  return a;
};
```

## Array Reduce Transformation

https://leetcode.com/problems/array-reduce-transformation/description/

```js
/*
 * @param {number[]} nums
 * @param {Function} fn
 * @param {number} init
 * @return {number}
 */
const reduce = (nums, fn, init) => {
  let val = init;
  for (let i of nums) val = fn(val, i);
  return val;
};
```

## Function Composition

https://leetcode.com/problems/function-composition/description/

```js
/*
 * @param {Function[]} functions
 * @return {Function}
 */
const compose = (functions) => {
  return (x) => {
    for (let fn of functions.reverse()) x = fn(x);
    return x;
  };
};

/*
 * const fn = compose([x => x + 1, x => 2 * x])
 * fn(4) // 9
 */
```

## Allow One Function Call

https://leetcode.com/problems/allow-one-function-call/description/

```js
/*
 * @param {Function} fn
 * @return {Function}
 */
const once = (fn) => {
  let a = false;
  return (...args) => {
    if (a) return undefined;
    a = true;
    return fn(...args);
  };
};

/
 * let fn = (a,b,c) => (a + b + c)
 * let onceFn = once(fn)
 *
 * onceFn(1,2,3); // 6
 * onceFn(2,3,6); // returns undefined without calling fn
 */
```

## Sleep

https://leetcode.com/problems/sleep/description/

```js
/*
 * @param {number} millis
 * @return {Promise}
 */
const sleep = (millis) => new Promise((res) => setTimeout(res, millis));

/*
 * let t = Date.now()
 * sleep(100).then(() => console.log(Date.now() - t)) // 100
 */
```

## Promise Time Limit

https://leetcode.com/problems/promise-time-limit/description/

```js
/*
 * @param {Function} fn
 * @param {number} t
 * @return {Function}
 */
const timeLimit =
  (fn, t) =>
  (...args) =>
    Promise.race([
      fn(...args),
      new Promise((_, rej) => setTimeout(() => rej("Time Limit Exceeded"), t)),
    ]);

/*
 * const limited = timeLimit((t) => new Promise(res => setTimeout(res, t)), 100);
 * limited(150).catch(console.log) // "Time Limit Exceeded" at t=100ms
 */
```

## Chunk Array

https://leetcode.com/problems/chunk-array/description/

```js
/*
 * @param {Array} arr
 * @param {number} size
 * @return {Array}
 */
const chunk = (arr, size) => {
  let a = [];
  while (arr.length > 0) a.push(arr.splice(0, size));
  return a;
};
```

## Array Prototype Last

https://leetcode.com/problems/array-prototype-last/description/

```js
/*
 * @return {null|boolean|number|string|Array|Object}
 */
Array.prototype.last = function () {
  if (this.length == 0) return -1;
  return this.pop();
};

/*
 * const arr = [1, 2, 3];
 * arr.last(); // 3
 */
```

## Array Wrapper

https://leetcode.com/problems/array-wrapper/

```js
/*
 * @param {number[]} nums
 * @return {void}
 */
var ArrayWrapper = function (nums) {
  this.nums = nums;
};

/*
 * @return {number}
 */
ArrayWrapper.prototype.valueOf = function () {
  return this.nums.reduce((a, x) => a + x, 0);
};

/*
 * @return {string}
 */
ArrayWrapper.prototype.toString = function () {
  return "[" + String(this.nums) + "]";
};

/*
 * const obj1 = new ArrayWrapper([1,2]);
 * const obj2 = new ArrayWrapper([3,4]);
 * obj1 + obj2; // 10
 * String(obj1); // "[1,2]"
 * String(obj2); // "[3,4]"
 */
```

## Generate Fibonacci Sequence

https://leetcode.com/problems/generate-fibonacci-sequence/description/

```js
/*
 * @return {Generator<number>}
 */
const fibGenerator = function* () {
  let a = 0,
    b = 1;
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
};

/*
 * const gen = fibGenerator();
 * gen.next().value; // 0
 * gen.next().value; // 1
 */
```

---

---

---

# Arrays & Hashing

## Concatenation of Array

https://neetcode.io/problems/concatenation-of-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  getConcatenation(nums) {
    return [...nums, ...nums];
  }
}
```

## Contains Duplicate -75 -150

https://neetcode.io/problems/duplicate-integer/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {boolean}
   */
  hasDuplicate(nums) {
    let a = {};
    for (let i of nums) {
      if (a[i]) return true;
      a[i] = true;
    }
    return false;
  }
}
```

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {boolean}
   */
  hasDuplicate(nums) {
    nums.sort();
    for (let i = 1; i < nums.length; i++) {
      if (nums[i - 1] == nums[i]) return true;
    }
    return false;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {boolean}
   */
  hasDuplicate(nums) {
    const s = new Set(nums);
    return nums.length != s.size;
  }
}
```

## Valid Anagram -75 -150

https://neetcode.io/problems/is-anagram/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {string} t
   * @return {boolean}
   */
  isAnagram(s, t) {
    if (s.length != t.length) return false;
    const c1 = s.split("").sort();
    const c2 = t.split("").sort();

    for (let i = 0; i < s.length; i++) if (c1[i] != c2[i]) return false;
    return true;
  }
}
```

```js
class Solution {
  /*
   * @param {string} s
   * @param {string} t
   * @return {boolean}
   */
  isAnagram(s, t) {
    if (s.length != t.length) return false;
    let c = Array(26).fill(0);
    for (let i of s) c[i.charCodeAt(0) - 97]++;
    for (let i of t) c[i.charCodeAt(0) - 97]--;
    return c.every((x) => x == 0);
  }
}
```

## Replace Elements With Greatest Element On Right Side

https://neetcode.io/problems/replace-elements-with-greatest-element-on-right-side/question

```js
class Solution {
  /*
   * @param {number[]} arr
   * @return {number[]}
   */
  replaceElements(arr) {
    let a = [];
    for (let i = 1; i < arr.length; i++) a.push(Math.max(...arr.slice(i)));
    a.push(-1);
    return a;
  }
}
```

## Is Subsequence

https://neetcode.io/problems/is-subsequence/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {string} t
   * @return {boolean}
   */
  isSubsequence(s, t) {
    if (!s) return true;
    let i1 = 0,
      i2 = 0;
    while (i2 < t.length) {
      if (s[i1] == t[i2]) {
        i1++;
        if (i1 == s.length) return true;
      }
      i2++;
    }
    return false;
  }
}
```

## Subarrays Distinct Element Sum of Squares I

https://neetcode.io/problems/subarrays-distinct-element-sum-of-squares-i/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  sumCounts(nums) {
    const n = nums.length;
    let a = 0;
    for (let i1 = 0; i1 < n; i1++) {
      let b = Array(n).fill(false),
        c = 0;
      for (let i2 = i1; i2 < n; i2++) {
        if (!b[nums[i2]]) {
          c++;
          b[nums[i2]] = true;
        }
        a += c ** 2;
      }
    }
    return a;
  }
}
```

## Score of a String

https://neetcode.io/problems/score-of-a-string/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  scoreOfString(s) {
    let a = 0;
    for (let i = 1; i < s.length; i++)
      a += Math.abs(s.charCodeAt(i - 1) - s.charCodeAt(i));
    return a;
  }
}
```

## Length Of Last Word

https://neetcode.io/problems/length-of-last-word/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  lengthOfLastWord(s) {
    let i1 = s.length - 1;
    while (i1 > -1) {
      if (s[i1] != " ") break;
      i1--;
    }
    let i2 = i1 - 1;
    while (i2 > -1) {
      if (s[i2] == " ") break;
      i2--;
    }
    return i1 - i2;
  }
}
```

## Number of Senior Citizens

https://neetcode.io/problems/number-of-senior-citizens/question

```js
class Solution {
  /*
   * @param {string[]} details
   * @return {number}
   */
  countSeniors(details) {
    let a = 0;
    for (let s of details) {
      if (s.slice(11, 13) > 60) a++;
    }
    return a;
  }
}
```

## Two Sum -75 -150

https://neetcode.io/problems/two-integer-sum/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @param {number} target
   * @return {number[]}
   */
  twoSum(nums, target) {
    let a = {};
    for (let i = 0; i < nums.length; i++) {
      if (target - nums[i] in a) return [a[target - nums[i]], i];
      a[nums[i]] = i;
    }
  }
}
```

```js
class Solution {
  /**
   * @param {number[]} nums
   * @param {number} target
   * @return {number[]}
   */
  twoSum(nums, target) {
    const n = nums.length;
    let a = [];
    for (let i = 0; i < n; i++) a.push([nums[i], i]);
    a.sort((x1, x2) => x1[0] - x2[0]);
    let l = 0,
      r = n - 1;
    while (l < r) {
      const b = a[l][0] + a[r][0];
      if (b == target) return [a[l][1], a[r][1]];
      else if (b < target) l++;
      else r--;
    }
  }
}
```

## Max Consecutive Ones

https://neetcode.io/problems/max-consecutive-ones/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  findMaxConsecutiveOnes(nums) {
    let a = nums.map(String).join("");
    let b = "";
    while (a.includes(b)) b += "1";
    return b.length - 1;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  findMaxConsecutiveOnes(nums) {
    let a0 = 0,
      a = 0;
    for (let i of nums) {
      a = i ? a + 1 : 0;
      a0 = a > a0 ? a : a0;
    }
    return a0;
  }
}
```

## Longest Common Prefix

https://neetcode.io/problems/longest-common-prefix/question

```js
class Solution {
  /*
   * @param {string[]} strs
   * @return {string}
   */
  longestCommonPrefix(strs) {
    let s = strs[0],
      n = s.length;
    for (let i = 0; i < strs.length; i++) {
      while (s != strs[i].slice(0, n)) {
        n--;
        if (n == 0) return "";
        s = s.slice(0, n);
      }
    }
    return s;
  }
}
```

## String Matching in an Array

https://neetcode.io/problems/string-matching-in-an-array/question

```js
class Solution {
  /*
   * @param {string[]} words
   * @return {string[]}
   */
  stringMatching(words) {
    let a = words.join("-");
    let b = [];
    for (let s of words) {
      if (a.length - a.replaceAll(s, "").length > s.length) b.push(s);
    }
    return b;
  }
}
```

## Pascal's Triangle

https://neetcode.io/problems/pascals-triangle/question

```js
class Solution {
  /*
   * @param {number} numRows
   * @return {number[][]}
   */
  generate(numRows) {
    let a = [[1]];
    for (let i = 1; i < numRows; i++) {
      a[i] = [];
      a[i].push(1);
      for (let j = 0; j < i - 1; j++) a[i].push(a[i - 1][j] + a[i - 1][j + 1]);
      a[i].push(1);
    }
    return a;
  }
}
```

## Remove Element

https://neetcode.io/problems/remove-element/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} val
   * @return {number}
   */
  removeElement(nums, val) {
    let k = 0;
    for (let i = 0; i < nums.length; i++) {
      if (nums[i] != val) nums[k++] = nums[i];
    }
    return k;
  }
}
```

## Unique Email Addresses

https://neetcode.io/problems/unique-email-addresses/question

```js
class Solution {
  /*
   * @param {string[]} emails
   * @return {number}
   */
  numUniqueEmails(emails) {
    let a = new Set();
    for (let s of emails) {
      let [b, c] = s.split("@");
      b = b.split("+")[0].replaceAll(".", "");
      a.add(b + "@" + c);
    }
    return a.size;
  }
}
```

## Isomorphic Strings

https://neetcode.io/problems/isomorphic-strings/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {string} t
   * @return {boolean}
   */
  isIsomorphic(s, t) {
    let a1 = {},
      a2 = {};
    for (let i = 0; i < s.length; i++) {
      a1[s[i]] ??= [];
      a1[s[i]].push(i);
    }
    for (let i = 0; i < t.length; i++) {
      a2[t[i]] ??= [];
      a2[t[i]].push(i);
    }
    return (
      Object.values(a1).sort().join("") == Object.values(a2).sort().join("")
    );
  }
}
```

## Can Place Flowers

https://neetcode.io/problems/can-place-flowers/question

```js
class Solution {
  /*
   * @param {number[]} flowerbed
   * @param {number} n
   * @return {boolean}
   */
  canPlaceFlowers(arr, n) {
    if (!n) return true;
    arr.unshift(0);
    arr.push(0);
    for (let i = 1; i < arr.length - 1; i++) {
      if (arr[i - 1] + arr[i] + arr[i + 1] == 0) {
        n--;
        if (!n) return true;
        i++;
      }
    }
    return false;
  }
}
```

## Majority Element

https://neetcode.io/problems/majority-element/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  majorityElement(nums) {
    let a = {};
    for (let i of nums) {
      a[i] = (a[i] ?? 0) + 1;
      if (a[i] == Math.ceil(nums.length / 2)) return i;
    }
  }
}
```

## Maximum Difference Between Even and Odd Frequency I

https://neetcode.io/problems/maximum-difference-between-even-and-odd-frequency-i/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  maxDifference(s) {
    let a = {};
    for (let i = 0; i < s.length; i++) a[s[i]] = (a[s[i]] ?? 0) + 1;
    const b = Math.max(...Object.values(a).filter((x) => x % 2 != 0));
    const c = Math.min(...Object.values(a).filter((x) => x % 2 == 0));
    return b - c;
  }
}
```

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  maxDifference(s) {
    let a = {};
    for (let i = 0; i < s.length; i++) a[s[i]] = (a[s[i]] ?? 0) + 1;
    let b = 0,
      c = Infinity;
    for (let k in a) {
      if (a[k] % 2) {
        b = a[k] > b ? a[k] : b;
      } else {
        c = a[k] < c ? a[k] : c;
      }
    }
    return b - c;
  }
}
```

## Next Greater Element I

https://neetcode.io/problems/next-greater-element-i/question

```js
class Solution {
  /*
   * @param {number[]} nums1
   * @param {number[]} nums2
   * @return {number[]}
   */
  nextGreaterElement(nums1, nums2) {
    let a = [];
    for (let i = 0; i < nums1.length; i++) {
      a[i] = -1;
      for (let ii of nums2.slice(nums2.indexOf(nums1[i]) + 1)) {
        if (ii > nums1[i]) {
          a[i] = ii;
          break;
        }
      }
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums1
   * @param {number[]} nums2
   * @return {number[]}
   */
  nextGreaterElement(nums1, nums2) {
    const n = nums2.length;
    let a = Array(n).fill(-1),
      b = [];
    for (let i = 0; i < n; i++) {
      while (b.length && nums2[i] > nums2[b.at(-1)]) a[b.pop()] = nums2[i];
      b.push(i);
    }
    const c = {};
    for (let i = 0; i < n; i++) c[nums2[i]] = i;
    return nums1.map((x) => a[c[x]]);
  }
}
```

## Longest Strictly Increasing or Strictly Decreasing Subarray

https://neetcode.io/problems/longest-strictly-increasing-or-strictly-decreasing-subarray/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  longestMonotonicSubarray(nums) {
    let a0 = 1,
      a1 = 1,
      a2 = 1;
    for (let i = 1; i < nums.length; i++) {
      a1 = nums[i] > nums[i - 1] ? a1 + 1 : 1;
      a2 = nums[i] < nums[i - 1] ? a2 + 1 : 1;
      a0 = Math.max(a0, a1, a2);
    }
    return a0;
  }
}
```

## Maximum Ascending Subarray Sum

https://neetcode.io/problems/maximum-ascending-subarray-sum/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  maxAscendingSum(nums) {
    let a = nums[0],
      a0 = a;
    for (let i = 1; i < nums.length; i++) {
      a = nums[i] > nums[i - 1] ? a + nums[i] : nums[i];
      a0 = a > a0 ? a : a0;
    }
    return a0;
  }
}
```

## Find Pivot Index

https://neetcode.io/problems/find-pivot-index/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  pivotIndex(nums) {
    if (nums.length < 2) return 0;
    let a = nums.slice(1).reduce((a, x) => a + x);
    let b = 0,
      c = 0;
    while (c < nums.length) {
      if (a == b) return c;
      //if(a<b) return -1;
      b += nums[c];
      c++;
      a -= nums[c];
    }
    return -1;
  }
}
```

## Kth Distinct String in an Array

https://neetcode.io/problems/kth-distinct-string-in-an-array/question

```js
class Solution {
  /*
   * @param {string[]} arr
   * @param {number} k
   * @return {string}
   */
  kthDistinct(arr, k) {
    let a = {};
    for (let i = 0; i < arr.length; i++)
      a[arr[i]] = a[arr[i]] ? Infinity : i + 1;
    const b = Object.entries(a);
    if (b.length < k) return "";
    const c = b.sort((x1, x2) => x1[1] - x2[1])[k - 1];
    if (c[1] == Infinity) return "";
    return c[0];
  }
}
```

```js
class Solution {
  /*
   * @param {string[]} arr
   * @param {number} k
   * @return {string}
   */
  kthDistinct(arr, k) {
    let a = {};
    for (let i of arr) a[i] = (a[i] ?? 0) + 1;
    for (let i of arr) {
      if (a[i] == 1) {
        k--;
        if (k == 0) return i;
      }
    }
    return "";
  }
}
```

## Range Sum Query Immutable

https://neetcode.io/problems/range-sum-query-immutable/question

```js
class NumArray {
  /*
   * @param {number[]} nums
   */
  constructor(nums) {
    this.nums = nums;
  }

  /*
   * @param {number} left
   * @param {number} right
   * @return {number}
   */
  sumRange(left, right) {
    return this.nums.slice(left, right + 1).reduce((a, x) => a + x);
  }
}
```

## Find All Numbers Disappeared in An Array

https://neetcode.io/problems/find-all-numbers-disappeared-in-an-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  findDisappearedNumbers(nums) {
    let a = [];
    let b = new Set(nums);
    for (let i = 1; i <= nums.length; i++) if (!b.has(i)) a.push(i);
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  findDisappearedNumbers(nums) {
    for (let i = 0; i < nums.length; i++) {
      let idx = Math.abs(nums[i]) - 1;
      if (nums[idx] > 0) nums[idx] *= -1;
    }
    let res = [];
    for (let i = 0; i < nums.length; i++) {
      if (nums[i] > 0) res.push(i + 1);
    }
    return res;
  }
}
```

## Find Missing and Repeated Values

https://neetcode.io/problems/find-missing-and-repeated-values/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number[]}
   */
  findMissingAndRepeatedValues(grid) {
    let c = grid.flat();
    let d = new Set(c);
    let e = 0;
    for (let i of d) e ^= i;
    let a = e;
    for (let i of c) a ^= i;
    let b = e;
    for (let i = 1; i <= grid.length ** 2; i++) b ^= i;
    return [a, b];
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number[]}
   */
  findMissingAndRepeatedValues(grid) {
    const n = grid.length,
      n2 = n ** 2;
    let c1 = 0,
      c2 = 0;
    for (let i of grid.flat()) [c1, c2] = [c1 + i, c2 + i ** 2];

    const d1 = (n2 * (n2 + 1)) / 2;
    const d2 = (n2 * (n2 + 1) * (2 * n2 + 1)) / 6;
    const e1 = c1 - d1;
    const e2 = (c2 - d2) / e1;

    return [(e1 + e2) / 2, (e1 + e2) / 2 - e1];
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number[]}
   */
  findMissingAndRepeatedValues(grid) {
    const n = BigInt(grid.length);
    const n2 = n ** 2n;
    let c1 = 0n,
      c2 = 0n;

    for (let v of grid.flat()) {
      const x = BigInt(v);
      c1 += x;
      c2 += x ** 2n;
    }

    const d1 = (n2 * (n2 + 1n)) / 2n;
    const d2 = (n2 * (n2 + 1n) * (2n * n2 + 1n)) / 6n;
    const e1 = c1 - d1;
    const e2 = (c2 - d2) / e1;

    return [Number((e1 + e2) / 2n), Number((e1 + e2) / 2n - e1)];
  }
}
```

## Maximum Number of Balloons

https://neetcode.io/problems/maximum-number-of-balloons/question

```js
class Solution {
  /*
   * @param {string} text
   * @return {number}
   */
  maxNumberOfBalloons(text) {
    let a = {};
    for (let i of text) a[i] = (a[i] ?? 0) + 1;
    return Math.min(a.b, a.a, a.l >> 1, a.o >> 1, a.n) || 0;
  }
}
```

```js
class Solution {
  /*
   * @param {string} text
   * @return {number}
   */
  maxNumberOfBalloons(text) {
    let b = 0,
      a = 0,
      l = 0,
      o = 0,
      n = 0;
    for (let i of text) {
      if (i == "b") b++;
      else if (i == "a") a++;
      else if (i == "l") l++;
      else if (i == "o") o++;
      else if (i == "n") n++;
    }
    return Math.min(b, a, l >> 1, o >> 1, n);
  }
}
```

## Word Pattern

https://neetcode.io/problems/word-pattern/question

```js
class Solution {
  /*
   * @param {string} pattern
   * @param {string} s
   * @return {boolean}
   */
  wordPattern(pattern, s) {
    const a = [...pattern];
    const b = s.split(" ");
    if (a.length != b.length) return false;
    let c1 = Object.create(null);
    let c2 = Object.create(null);
    for (let i = 0; i < a.length; i++) {
      if (c1[a[i]] && c1[a[i]] != b[i]) return false;
      if (c2[b[i]] && c2[b[i]] != a[i]) return false;
      c1[a[i]] = b[i];
      c2[b[i]] = a[i];
    }
    return true;
  }
}
```

```js
class Solution {
  /*
   * @param {string} pattern
   * @param {string} s
   * @return {boolean}
   */
  wordPattern(pattern, s) {
    const a = [...pattern];
    const b = s.split(" ");
    if (a.length != b.length) return false;
    if (new Set(a).size != new Set(b).size) return false;
    let c = {};
    for (let i = 0; i < a.length; i++) {
      if (c[a[i]] && c[a[i]] != b[i]) return false;
      c[a[i]] = b[i];
    }
    return true;
  }
}
```

## Design Hashset

https://neetcode.io/problems/design-hashset/question

```js
class MyHashSet {
  constructor() {
    this.hash = {};
  }

  /*
   * @param {number} key
   * @return {void}
   */
  add(key) {
    this.hash[key] = true;
  }

  /*
   * @param {number} key
   * @return {void}
   */
  remove(key) {
    delete this.hash[key];
  }

  /*
   * @param {number} key
   * @return {boolean}
   */
  contains(key) {
    return !(key in this.hash);
  }
}

/*
 * Your MyHashSet object will be instantiated and called as such:
 * var obj = new MyHashSet()
 * obj.add(key)
 * obj.remove(key)
 * var param_3 = obj.contains(key)
 */
```

## Design HashMap

https://neetcode.io/problems/design-hashmap/question

```js
class MyHashMap {
  constructor() {
    this.hash = {};
  }

  /*
   * @param {number} key
   * @param {number} value
   * @return {void}
   */
  put(key, value) {
    this.hash[key] = value;
  }

  /*
   * @param {number} key
   * @return {number}
   */
  get(key) {
    return key in this.hash ? this.hash[key] : -1;
  }

  /*
   * @param {number} key
   * @return {void}
   */
  remove(key) {
    delete this.hash[key];
  }
}

/*
 * Your MyHashMap object will be instantiated and called as such:
 * var obj = new MyHashMap()
 * obj.put(key,value)
 * var param_2 = obj.get(key)
 * obj.remove(key)
 */
```

## Height Checker

https://neetcode.io/problems/height-checker/question

```js
class Solution {
  /*
   * @param {number[]} heights
   * @return {number}
   */
  heightChecker(nums) {
    const nums0 = [...nums];
    const nums1 = nums.sort((x1, x2) => x1 - x2);
    let a = 0;
    for (let i = 0; i < nums.length; i++) a = nums0[i] != nums1[i] ? a + 1 : a;
    return a;
  }
}
```

## Find Lucky Integer in an Array

https://neetcode.io/problems/find-lucky-integer-in-an-array/question

```js
class Solution {
  /*
   * @param {number[]} arr
   * @return {number}
   */
  findLucky(arr) {
    let a = {},
      b = -1;
    for (let i of arr) a[i] = (a[i] ?? 0) + 1;
    for (let i in a) {
      if (+i == a[i]) b = a[i] > b ? a[i] : b;
    }
    return b;
  }
}
```

## Special Array I

https://neetcode.io/problems/special-array-i/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {boolean}
   */
  isArraySpecial(nums) {
    for (let i = 1; i < nums.length; i++) {
      if (nums[i] % 2 == nums[i - 1] % 2) return false;
    }
    return true;
  }
}
```

## Check if Array Is Sorted and Rotated

https://neetcode.io/problems/check-if-array-is-sorted-and-rotated/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {boolean}
   */
  check(nums) {
    let a = true;
    for (let i = 1; i < nums.length; i++) {
      if (nums[i] < nums[i - 1]) {
        if (!a) return false;
        a = false;
      }
    }
    return a || nums[0] >= nums.at(-1);
  }
}
```

## Monotonic Array

https://neetcode.io/problems/monotonic-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {boolean}
   */
  isMonotonic(nums) {
    let a1 = true,
      a2 = true,
      i = 1;
    while ((a1 || a2) && i < nums.length) {
      a1 = a1 && nums[i] >= nums[i - 1];
      a2 = a2 && nums[i] <= nums[i - 1];
      i++;
    }
    return a1 || a2;
  }
}
```

## Divide Array Into Equal Pairs

https://neetcode.io/problems/divide-array-into-equal-pairs/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {boolean}
   */
  divideArray(nums) {
    let a = {};
    for (let i of nums) a[i] = (a[i] ?? 0) + 1;
    return Object.values(a).reduce((a, x) => a && x % 2 == 0, true);
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {boolean}
   */
  divideArray(nums) {
    let a = {};
    for (let i of nums) a[i] = (a[i] ?? 0) + 1;
    return Object.values(a).every((x) => !(x & 1));
  }
}
```

## Number of Good Pairs

https://neetcode.io/problems/number-of-good-pairs/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  numIdenticalPairs(nums) {
    let a = 0;
    for (let i = 0; i < nums.length; i++) {
      for (let j = i + 1; j < nums.length; j++) {
        a = nums[i] == nums[j] ? a + 1 : a;
      }
    }
    return a;
  }
}
```

## Pascal's Triangle II

https://neetcode.io/problems/pascals-triangle-ii/question

```js
class Solution {
  /*
   * @param {number} rowIndex
   * @return {number[]}
   */
  getRow(rowIndex) {
    const fact = (n) => {
      if (n < 2) return 1;
      return n * fact(n - 1);
    };

    let a = [];
    for (let i = 0; i <= rowIndex; i++)
      a.push((fact(rowIndex) / fact(i) / fact(rowIndex - i)) | 0);
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number} rowIndex
   * @return {number[]}
   */
  getRow(rowIndex) {
    //C(n, k) = C(n, k-1) * (n - k + 1) / k
    let a = [1];
    for (let i = 1; i <= rowIndex; i++) {
      a[i] = (a[i - 1] * (rowIndex - i + 1)) / i;
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number} rowIndex
   * @return {number[]}
   */
  getRow(rowIndex) {
    let a = Array(rowIndex + 1).fill(1);
    for (let i = 1; i < rowIndex; i++) {
      for (let j = i; j > 0; j--) {
        a[j] += a[j - 1];
      }
    }
    return a;
  }
}
```

## Find Words That Can Be Formed by Characters

https://neetcode.io/problems/find-words-that-can-be-formed-by-characters/question

```js
class Solution {
  /*
   * @param {string[]} words
   * @param {string} chars
   * @return {number}
   */
  countCharacters(words, chars) {
    let a0 = {},
      a;
    let b = 0,
      c;
    for (let i of chars) a0[i] = (a0[i] ?? 0) + 1;
    for (let s of words) {
      a = { ...a0 };
      c = true;
      for (let i of s) {
        if (!a[i]) {
          c = false;
          break;
        }
        a[i]--;
      }
      if (c) b += s.length;
    }
    return b;
  }
}
```

## Count the Number of Consistent Strings

https://neetcode.io/problems/count-the-number-of-consistent-strings/question

```js
class Solution {
  /*
   * @param {string} allowed
   * @param {string[]} words
   * @return {number}
   */
  countConsistentStrings(allowed, words) {
    let a = 0;
    let b = new Set(allowed);
    for (let i of words) {
      if ([...i].every((x) => b.has(x))) a++;
    }
    return a;
  }
}
```

## Ransom Note

https://neetcode.io/problems/ransom-note/question

```js
class Solution {
  /*
   * @param {string} ransomNote
   * @param {string} magazine
   * @return {boolean}
   */
  canConstruct(ransomNote, magazine) {
    let a = {};
    for (let i of magazine) a[i] = (a[i] ?? 0) + 1;
    for (let i of ransomNote) {
      if (!a[i]) return false;
      a[i]--;
    }
    return true;
  }
}
```

## Largest 3-Same-Digit Number in String

https://neetcode.io/problems/largest-3-same-digit-number-in-string/question

```js
class Solution {
  /*
   * @param {string} num
   * @return {string}
   */
  largestGoodInteger(num) {
    let a = "";
    for (let i = 2; i < num.length; i++) {
      if (num[i - 2] == num[i] && num[i - 1] == num[i]) {
        a = num[i] > a ? num[i] : a;
      }
    }
    return a + a + a;
  }
}
```

## Destination City

https://neetcode.io/problems/destination-city/question

```js
/*
 * @param {string[][]} paths
 * @return {string}
 */
const destCity = (paths) => {
  let a = new Set(),
    b = new Set();
  for (let i of paths) {
    a.add(i[0]);
    b.add(i[1]);
  }
  for (let i of b) if (!a.has(i)) return i;
};
```

## Maximum Product Difference Between Two Pairs

https://neetcode.io/problems/maximum-product-difference-between-two-pairs/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  maxProductDifference(nums) {
    nums.sort((x1, x2) => x2 - x1);
    return nums[0] * nums[1] - nums.at(-1) * nums.at(-2);
  }
}
```

## Circular Sentence

https://neetcode.io/problems/circular-sentence/question

```js
/*
 * @param {string} sentence
 * @return {boolean}
 */
const isCircularSentence = (sentence) => {
  let a = sentence.split(" ");
  if (a[0][0] != a.at(-1).at(-1)) return false;
  for (let i = 1; i < a.length; i++) {
    if (a[i - 1].at(-1) != a[i][0]) return false;
  }
  return true;
};
```

## Maximum Score After Splitting a String

https://neetcode.io/problems/maximum-score-after-splitting-a-string/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  maxScore(s) {
    let a = 0,
      b = 0,
      c = 0;
    for (let i of s) a = i == "1" ? a + 1 : a;
    for (let i of s.slice(0, -1)) {
      if (i == "0") b++;
      else a--;
      c = a + b > c ? a + b : c;
    }
    return c;
  }
}
```

## Path Crossing

https://neetcode.io/problems/path-crossing/question

```js
class Solution {
  /*
   * @param {string} path
   * @return {boolean}
   */
  isPathCrossing(path) {
    let x = 0,
      y = 0;
    let a = new Set();
    a.add(x + "," + y);
    for (let i of Array.from(path)) {
      x = i == "W" ? x - 1 : i == "E" ? x + 1 : x;
      y = i == "N" ? y - 1 : i == "S" ? y + 1 : y;
      a.add(x + "," + y);
    }
    return !(path.length + 1 == a.size);
  }
}
```

## Minimum Changes To Make Alternating Binary String

https://neetcode.io/problems/minimum-changes-to-make-alternating-binary-string/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  minOperations(s) {
    let a = 0,
      b = 0,
      c = 1,
      d = 0;
    for (let i of Array.from(s)) {
      a = i == c ? a + 1 : a;
      b = i == d ? b + 1 : b;
      [c, d] = [d, c];
    }
    return Math.min(a, b);
  }
}
```

## Redistribute Characters to Make All Strings Equal

https://neetcode.io/problems/redistribute-characters-to-make-all-strings-equal/question

```js
class Solution {
  /*
   * @param {string[]} words
   * @return {boolean}
   */
  makeEqual(words) {
    let a = {};
    for (let i of words.join("")) a[i] = (a[i] ?? 0) + 1;
    return Object.values(a).every((x) => x % words.length == 0);
  }
}
```

## Longest Palindrome

https://neetcode.io/problems/longest-palindrome/question

```js
/*
 * @param {string} s
 * @return {number}
 */
const longestPalindrome = (s) => {
  let a = {};
  for (let i of s) a[i] = (a[i] ?? 0) + 1;
  let b = 0;
  let c = false;
  for (let i of Object.values(a)) {
    if (i % 2 == 0) {
      b += i;
    } else {
      b += i - 1;
      c = true;
    }
  }
  return c ? b + 1 : b;
};
```

```js
/*
 * @param {string} s
 * @return {number}
 */
const longestPalindrome = (s) => {
  let a = new Set();
  let b = 0;
  for (let i of s) {
    if (a.has(i)) {
      a.delete(i);
      b += 2;
    } else {
      a.add(i);
    }
  }
  return a.size > 0 ? b + 1 : b;
};
```

## Largest Substring Between Two Equal Characters

https://neetcode.io/problems/largest-substring-between-two-equal-characters/question

```js
/*
 * @param {string} s
 * @return {number}
 */
const maxLengthBetweenEqualCharacters = (s) => {
  let a = {};
  let b = -1;
  for (let i = 0; i < s.length; i++) {
    a[s[i]] ??= i;
    b = Math.max(b, i - a[s[i]] - 1);
  }
  return b;
};
```

## Set Mismatch

https://neetcode.io/problems/set-mismatch/question

```js
/*
 * @param {number[]} nums
 * @return {number[]}
 */
const findErrorNums = (nums) => {
  const n = nums.length;
  const a1 = nums.reduce((a, x) => a + x, 0);
  const b1 = (n * (n + 1)) / 2;
  const a2 = nums.reduce((a, x) => a + x ** 2, 0);
  const b2 = (n * (n + 1) * (2 * n + 1)) / 6;
  const c1 = a1 - b1;
  const c2 = (a2 - b2) / c1;
  return [(c1 + c2) / 2, (c2 - c1) / 2];
};
```

## First Unique Character in a String

https://neetcode.io/problems/first-unique-character-in-a-string/question?list=allNC

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  firstUniqChar(s) {
    let a = {};
    for (let i = 0; i < s.length; i++) a[s[i]] = s[i] in a ? Infinity : i;
    let b = Math.min(...Object.values(a));
    return b === Infinity ? -1 : b;
  }
}
```

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  firstUniqChar(s) {
    let a = {};
    for (let i of s) a[i] = (a[i] ?? 0) + 1;
    for (let i = 0; i < s.length; i++) if (a[s[i]] == 1) return i;
    return -1;
  }
}
```

## Intersection of Two Arrays

https://neetcode.io/problems/intersection-of-two-arrays/question

```js
class Solution {
  /*
   * @param {number[]} nums1
   * @param {number[]} nums2
   * @return {number[]}
   */
  intersection(nums1, nums2) {
    let a = [];
    let b = new Set(nums1);
    let c = new Set(nums2);
    for (let i of b) {
      if (c.has(i)) a.push(i);
    }
    return a;
  }
}
```

## Find Common Characters

https://neetcode.io/problems/find-common-characters/question

```js
/*
 * @param {string[]} words
 * @return {string[]}
 */
const commonChars = (words) => {
  let a = [];
  let b = Infinity,
    c = "";
  for (let s of words) [b, c] = s.length < b ? [s.length, s] : [b, c];
  for (let i of c) {
    if (words.every((x) => x.includes(i))) {
      words = words.map((x) => x.replace(i, ""));
      console.log(i, words);
      a.push(i);
    }
  }
  return a;
};
```

## Number of Students Unable to Eat Lunch

https://neetcode.io/problems/number-of-students-unable-to-eat-lunch/question

```js
class Solution {
  /*
   * @param {number[]} students
   * @param {number[]} sandwiches
   * @return {number}
   */
  countStudents(students, sandwiches) {
    let a = true;
    while (a && sandwiches.length) {
      a = false;
      for (let i = 0; i < students.length; i++) {
        if (students[i] == sandwiches[0]) {
          sandwiches.shift();
          students[i] = -1;
          a = true;
        }
      }
    }
    return sandwiches.length;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} students
   * @param {number[]} sandwiches
   * @return {number}
   */
  countStudents(students, sandwiches) {
    let a = 0;
    while (students.length && a < students.length) {
      if (students[0] == sandwiches[0]) {
        students.shift();
        sandwiches.shift();
        a = 0;
      } else {
        students.push(students.shift());
        a++;
      }
    }
    return students.length;
  }
}
```

## Time Needed to Buy Tickets

https://neetcode.io/problems/time-needed-to-buy-tickets/question

```js
/*
 * @param {number[]} tickets
 * @param {number} k
 * @return {number}
 */
const timeRequiredToBuy = (tickets, k) => {
  let a = 0;
  for (let i = 0; i < tickets.length; i++) {
    if (i <= k) a += Math.min(tickets[i], tickets[k]);
    else a += Math.min(tickets[i], tickets[k] - 1);
  }
  return a;
};
```

## Special Array With X Elements Greater Than or Equal X

https://neetcode.io/problems/special-array-with-x-elements-greater-than-or-equal-x/question

```js
/*
 * @param {number[]} nums
 * @return {number}
 */
const specialArray = (nums) => {
  const n = nums.length;
  nums.sort((x1, x2) => x2 - x1);
  if (nums.at(-1) >= n) return n;
  for (let i = 1; i < nums.length; i++) {
    if (nums[i - 1] >= i && nums[i] < i) return i;
  }
  return -1;
};
```

## Relative Sort Array

https://neetcode.io/problems/relative-sort-array/question

```js
/*
 * @param {number[]} arr1
 * @param {number[]} arr2
 * @return {number[]}
 */
const relativeSortArray = (arr1, arr2) => {
  let a = {};
  for (let i of arr1) a[i] = (a[i] ?? 0) + 1;
  let b = [];
  for (let i of arr2) {
    while (a[i] > 0) {
      b.push(i);
      a[i]--;
    }
  }
  let c = [];
  for (let i in a) {
    while (a[i] > 0) {
      c.push(+i);
      a[i]--;
    }
  }
  return [...b, ...c.sort((x1, x2) => x1 - x2)];
};
```

```js
/*
 * @param {number[]} arr1
 * @param {number[]} arr2
 * @return {number[]}
 */
const relativeSortArray = (arr1, arr2) => {
  const a = new Map(arr2.map((v, i) => [v, i]));
  return arr1.sort((x1, x2) => {
    if (a.has(x1) && a.has(x2)) return a.get(x1) - a.get(x2);
    if (a.has(x1)) return -1;
    if (a.has(x2)) return 1;
    return x1 - x2;
  });
};
```

## Sort the People

https://neetcode.io/problems/sort-the-people/question

```js
/*
 * @param {string[]} names
 * @param {number[]} heights
 * @return {string[]}
 */
const sortPeople = (names, heights) => {
  let a = [];
  for (let i = 0; i < names.length; i++) a.push([names[i], heights[i]]);
  a.sort((x1, x2) => x2[1] - x1[1]);
  let b = [];
  for (let [i, _] of a) b.push(i);
  return b;
};
```

## Sort Array by Increasing Frequency

https://neetcode.io/problems/sort-array-by-increasing-frequency/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  frequencySort(nums) {
    const a = {};
    for (let i of nums) a[i] = (a[i] ?? 0) + 1;
    return nums.sort((x1, x2) => {
      if (a[x1] != a[x2]) return a[x1] - a[x2];
      return x2 - x1;
    });
  }
}
```

## Find The Index of The First Occurrence in a String

https://neetcode.io/problems/find-the-index-of-the-first-occurrence-in-a-string/question

```js
class Solution {
  /*
   * @param {string} haystack
   * @param {string} needle
   * @return {number}
   */
  strStr(haystack, needle) {
    return haystack.indexOf(needle);
  }
}
```

## Sign of the Product of an Array

https://leetcode.com/problems/sign-of-the-product-of-an-array/description/

```js
/*
 * @param {number[]} nums
 * @return {number}
 */
const arraySign = (nums) => {
  return nums.reduce((a, x) => Math.sign(a * x), 1);
};
```

## Find the Difference of Two Arrays

https://neetcode.io/problems/find-the-difference-of-two-arrays/question

```js
class Solution {
  /*
   * @param {number[]} nums1
   * @param {number[]} nums2
   * @return {number[][]}
   */
  findDifference(nums1, nums2) {
    let a = new Set(nums1),
      b = new Set(nums2);
    for (let i of nums2) if (a.has(i)) a.delete(i);
    for (let i of nums1) if (b.has(i)) b.delete(i);
    return [[...a], [...b]];
  }
}
```

## Uncommon Words from Two Sentences

https://leetcode.com/problems/uncommon-words-from-two-sentences/description/

```js
/*
 * @param {string} s1
 * @param {string} s2
 * @return {string[]}
 */
const uncommonFromSentences = (s1, s2) => {
  let a = {};
  for (let i of [...s1.split(" "), ...s2.split(" ")]) a[i] = (a[i] ?? 0) + 1;
  let b = [];
  for (let i in a) if (a[i] == 1) b.push(i);
  return b;
};
```

## Design Parking System

https://leetcode.com/problems/design-parking-system/description/

```js
/*
 * @param {number} big
 * @param {number} medium
 * @param {number} small
 */
var ParkingSystem = function (big, medium, small) {
  this.slots = [big, medium, small];
};

/*
 * @param {number} carType
 * @return {boolean}
 */
ParkingSystem.prototype.addCar = function (carType) {
  if (this.slots[carType - 1] > 0) {
    this.slots[carType - 1]--;
    return true;
  }
  return false;
};
```

---

---

---

# Stack

## Crawler Log Folder

https://neetcode.io/problems/crawler-log-folder/question?

```js
class Solution {
  /*
   * @param {string[]} logs
   * @return {number}
   */
  minOperations(logs) {
    let a = 0;
    for (let i of logs) {
      if (i == "../") a = a > 0 ? a - 1 : a;
      else if (i != "./") a++;
    }
    return a;
  }
}
```

## Baseball Game

https://neetcode.io/problems/baseball-game/question

```js
class Solution {
  /*
   * @param {string[]} operations
   * @return {number}
   */
  calPoints(operations) {
    let a = [];
    for (let i = 0; i < operations.length; i++) {
      const b = operations[i];
      const c = a.length;
      if (b == "+") {
        a.push(a[c - 1] * 1 + a[c - 2] * 1);
      } else if (b == "D") {
        a.push(a[c - 1] * 2);
      } else if (b == "C") {
        a.pop();
      } else {
        a.push(+b);
      }
    }
    return a.reduce((a, x) => a + x, 0);
  }
}
```

## Valid Parentheses -75 -150

https://neetcode.io/problems/validate-parentheses/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {boolean}
   */
  isValid(s) {
    let n = s.length;
    while (true) {
      const s1 = s.replace("()", "").replace("[]", "").replace("{}", "");
      const n1 = s1.length;
      if (n1 == 0) return true;
      else if (n == n1) return false;
      s = s1;
      n = n1;
    }
  }
}
```

```js
class Solution {
  /*
   * @param {string} s
   * @return {boolean}
   */
  isValid(s) {
    let a = [];
    a.push(s[0]);
    for (let i = 1; i < s.length; i++) {
      const b = s[i],
        c = a[a.length - 1];
      if (b == ")") {
        if (c == "(") a.pop();
        else return false;
      } else if (b == "]") {
        if (c == "[") a.pop();
        else return false;
      } else if (b == "}") {
        if (c == "{") a.pop();
        else return false;
      } else a.push(b);
    }
    return a.length == 0;
  }
}
```

## Implement Stack Using Queues

https://neetcode.io/problems/implement-stack-using-queues/question

```js
class MyStack {
  constructor() {
    this.a = [];
  }

  /*
   * @param {number} x
   * @return {void}
   */
  push(x) {
    this.a.push(x);
  }

  /*
   * @return {number}
   */
  pop() {
    return this.a.pop();
  }

  /*
   * @return {number}
   */
  top() {
    return this.a[this.a.length - 1];
  }

  /*
   * @return {boolean}
   */
  empty() {
    return this.a.length == 0;
  }
}

/*
 * Your MyStack object will be instantiated and called as such:
 * var obj = new MyStack()
 * obj.push(x)
 * var param_2 = obj.pop()
 * var param_3 = obj.top()
 * var param_4 = obj.empty()
 */
```

## Implement Queue using Stacks

https://neetcode.io/problems/implement-queue-using-stacks/question

```js
class MyQueue {
  constructor() {
    this.a = [];
  }

  /*
   * @param {number} x
   * @return {void}
   */
  push(x) {
    this.a.push(x);
  }

  /*
   * @return {number}
   */
  pop() {
    return this.a.shift();
  }

  /*
   * @return {number}
   */
  peek() {
    return this.a[0];
  }

  /*
   * @return {boolean}
   */
  empty() {
    return this.a.length == 0;
  }
}

/*
 * Your MyQueue object will be instantiated and called as such:
 * var obj = new MyQueue()
 * obj.push(x)
 * var param_2 = obj.pop()
 * var param_3 = obj.peek()
 * var param_4 = obj.empty()
 */
```

## Final Prices With a Special Discount in a Shop

https://neetcode.io/problems/final-prices-with-a-special-discount-in-a-shop/question

```js
/*
 * @param {number[]} prices
 * @return {number[]}
 */
const finalPrices = (prices) => {
  const a = [];
  for (let i = 0; i < prices.length; i++) {
    while (a.length && prices[a.at(-1)] >= prices[i]) {
      const j = a.pop();
      prices[j] -= prices[i];
    }
    a.push(i);
  }
  return prices;
};
```

## Make the String Great

https://neetcode.io/problems/make-the-string-great/question

```js
/*
 * @param {string} s
 * @return {string}
 */
const makeGood = (s) => {
  let a = [];
  for (let i of s) {
    if (a.length && Math.abs(a.at(-1).charCodeAt(0) - i.charCodeAt(0)) == 32)
      a.pop();
    else a.push(i);
  }
  return a.join("");
};
```

## Minimum String Length After Removing Substrings

https://neetcode.io/problems/minimum-string-length-after-removing-substrings/question

```js
/*
 * @param {string} s
 * @return {number}
 */
const minLength = (s) => {
  let a = [];
  for (let i of s) {
    if ((a.length && a.at(-1) + i == "AB") || a.at(-1) + i == "CD") a.pop();
    else a.push(i);
  }
  return a.length;
};
```

## Clear Digits

https://neetcode.io/problems/clear-digits/question

```js
/*
 * @param {string} s
 * @return {string}
 */
const clearDigits = (s) => {
  let a = [];
  for (let i of s) {
    if (/[a-z]/.test(a.at(-1)) && /[0-9]/.test(i)) a.pop();
    else a.push(i);
  }
  return a.join("");
};
```

---

---

---

# Two Pointers

## Reverse String

https://neetcode.io/problems/reverse-string/question

```js
class Solution {
  /*
   * @param {character[]} s
   * @return {void} Do not return anything, modify s in-place instead.
   */
  reverseString(s) {
    return s.reverse();
  }
}
```

## Valid Palindrome -75 -150

https://neetcode.io/problems/is-palindrome/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {boolean}
   */
  isPalindrome(s) {
    const re = /[^a-z0-9]/g;
    const ss = s.toLowerCase().replace(re, "");
    let l = 0,
      r = ss.length - 1;
    while (l < r) if (ss[l++] != ss[r--]) return false;
    return true;
  }
}
```

## Valid Palindrome II

https://neetcode.io/problems/valid-palindrome-ii/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {boolean}
   */
  isPalindrome(s) {
    const ss = s;
    //const re=/[^a-z0-9]/g
    //const ss=s.toLowerCase().replace(re,'');
    let l = 0,
      r = ss.length - 1;
    while (l < r) if (ss[l++] != ss[r--]) return false;
    return true;
  }

  /*
   * @param {string} s
   * @return {boolean}
   */
  validPalindrome(s) {
    if (s.length < 3) return true;
    let l = 0,
      r = s.length - 1;
    while (l < r) {
      if (s[l] != s[r]) {
        return (
          this.isPalindrome(s.slice(l, r)) ||
          this.isPalindrome(s.slice(l + 1, r + 1))
        );
      }
      l++;
      r--;
    }
    return true;
  }
}
```

## Valid Word Abbreviation

https://neetcode.io/problems/valid-word-abbreviation/question

```js
class Solution {
  /*
   * @param {string} word
   * @param {string} abbr
   * @return {boolean}
   */
  validWordAbbreviation(word, abbr) {
    let i1 = 0,
      i2 = 0;
    while (i1 < word.length && i2 < abbr.length) {
      if (isNaN(abbr[i2])) {
        if (word[i1] != abbr[i2]) return false;
        (i1++, i2++);
      } else {
        if (abbr[i2] == "0") return false;
        let a = 0;
        while (i2 < abbr.length && !isNaN(abbr[i2])) {
          a = a * 10 + (abbr[i2] - "0");
          i2++;
        }
        i1 += a;
      }
    }
    return i1 == word.length && i2 == abbr.length;
  }
}
```

## Merge Strings Alternately

https://neetcode.io/problems/merge-strings-alternately/question

```js
class Solution {
  /*
   * @param {string} word1
   * @param {string} word2
   * @return {string}
   */
  mergeAlternately(word1, word2) {
    const n = Math.min(word1.length, word2.length);
    let c = "";
    for (let i = 0; i < n; i++) c += word1[i] + word2[i];
    c += word1.slice(n) + word2.slice(n);
    return c;
  }
}
```

## Merge Sorted Array

https://neetcode.io/problems/merge-sorted-array/question

```js
class Solution {
  /*
   * @param {number[]} nums1
   * @param {number} m
   * @param {number[]} nums2
   * @param {number} n
   * @return {void} Do not return anything, modify nums1 in-place instead.
   */
  merge(nums1, m, nums2, n) {
    for (let i = m; i < m + n; i++) nums1[i] = nums2[i - m];
    nums1.sort((x1, x2) => x1 - x2);
  }
}
```

## Merge Two 2D Arrays by Summing Values

https://neetcode.io/problems/merge-two-2d-arrays-by-summing-values/question

```js
/*
 * @param {number[][]} nums1
 * @param {number[][]} nums2
 * @return {number[][]}
 */
const mergeArrays = (nums1, nums2) => {
  let a = {};
  for (let [k, v] of [...nums1, ...nums2]) a[k] = (a[k] ?? 0) + v;
  return Object.entries(a)
    .map((x) => [+x[0], x[1]])
    .sort((x1, x2) => x1[0] - x2[0]);
};
```

## Move Zeroes

https://neetcode.io/problems/move-zeroes/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {void} Do not return anything, modify nums in-place instead.
   */
  moveZeroes(nums) {
    let i1 = 0;
    for (let i2 = 0; i2 < nums.length; i2++) {
      if (nums[i2] != 0) {
        [nums[i1], nums[i2]] = [nums[i2], nums[i1]];
        i1++;
      }
    }
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {void} Do not return anything, modify nums in-place instead.
   */
  moveZeroes(nums) {
    let i1 = 0;
    for (let i of nums) if (i != 0) nums[i1++] = i;
    while (i1 < nums.length) nums[i1++] = 0;
    return nums;
  }
}
```

## Remove Duplicates From Sorted Array

https://neetcode.io/problems/remove-duplicates-from-sorted-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  removeDuplicates(nums) {
    let k = 0;
    for (let i = 1; i < nums.length; i++) {
      if (nums[i] != nums[k]) k++;
      nums[k] = nums[i];
    }
    return k + 1;
  }
}
```

## Squares of a Sorted Array

https://neetcode.io/problems/squares-of-a-sorted-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  sortedSquares(nums) {
    return nums.map((x) => x ** 2).sort((x1, x2) => x1 - x2);
  }
}
```

## Assign Cookies

https://neetcode.io/problems/assign-cookies/question

```js
class Solution {
  /*
   * @param {number[]} g
   * @param {number[]} s
   * @return {number}
   */
  findContentChildren(g, s) {
    g.sort((x1, x2) => x1 - x2);
    s.sort((x1, x2) => x1 - x2);
    const n = s.length;
    while (g.length) if (g.pop() <= s.at(-1)) s.pop();
    return n - s.length;
  }
}
```

## Find First Palindromic String in the Array

https://neetcode.io/problems/find-first-palindromic-string-in-the-array/question

```js
/*
 * @param {string[]} words
 * @return {string}
 */
const firstPalindrome = (words) => {
  for (let s of words) {
    let i1 = 0,
      i2 = s.length - 1;
    while (s[i1++] == s[i2--]) {
      if (i1 >= i2) return s;
    }
  }
  return "";
};
```

## Sort Array by Parity

https://neetcode.io/problems/sort-array-by-parity/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  sortArrayByParity(nums) {
    let a = [],
      b = [];
    for (let i of nums) {
      if (i % 2 == 0) a.push(i);
      else b.push(i);
    }
    return [...a, ...b];
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  sortArrayByParity(nums) {
    let i1 = 0;
    for (let i2 = 0; i2 < nums.length; i2++) {
      if (nums[i2] % 2 == 0) {
        [nums[i1], nums[i2]] = [nums[i2], nums[i1]];
        i1++;
      }
    }
    return nums;
  }
}
```

## Reverse Words in a String III

https://neetcode.io/problems/reverse-words-in-a-string-iii/question

```js
/*
 * @param {string} s
 * @return {string}
 */
const reverseWords = (s) => {
  return s
    .split(" ")
    .map((x) => x.split("").reverse().join(""))
    .join(" ");
};
```

## Backspace String Compare

https://neetcode.io/problems/backspace-string-compare/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {string} t
   * @return {boolean}
   */
  backspaceCompare(s, t) {
    let a = [],
      b = [];
    for (let i of s) {
      if (i == "#") a.pop();
      else a.push(i);
    }
    for (let i of t) {
      if (i == "#") b.pop();
      else b.push(i);
    }
    return a.join("") == b.join("");
  }
}
```

```js
class Solution {
  /*
   * @param {string} s
   * @param {string} t
   * @return {boolean}
   */
  backspaceCompare(s, t) {
    const fn = (str) => {
      const a = [];
      for (let i of str) i == "#" ? a.pop() : a.push(i);
      return a.join("");
    };

    return fn(s) == fn(t);
  }
}
```

## Check If Two String Arrays are Equivalent

https://neetcode.io/problems/check-if-two-string-arrays-are-equivalent/question

```js
/*
 * @param {string[]} word1
 * @param {string[]} word2
 * @return {boolean}
 */
const arrayStringsAreEqual = (word1, word2) => {
  return word1.join("") == word2.join("");
};
```

## Apply Operations to an Array

https://neetcode.io/problems/apply-operations-to-an-array/question

```js
/*
 * @param {number[]} nums
 * @return {number[]}
 */
const applyOperations = (nums) => {
  for (let i = 1; i < nums.length; i++) {
    if (nums[i - 1] == nums[i]) {
      nums[i - 1] *= 2;
      nums[i] = 0;
    }
  }
  let i1 = 0;
  for (let i of nums) if (i != 0) nums[i1++] = i;
  while (i1 < nums.length) nums[i1++] = 0;
  return nums;
};
```

---

---

---

# Sliding Window

## Contains Duplicate II

https://neetcode.io/problems/contains-duplicate-ii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {boolean}
   */
  containsNearbyDuplicate(nums, k) {
    const s = new Set();
    for (let i = 0; i < nums.length; i++) {
      if (s.has(nums[i])) return true;
      s.add(nums[i]);
      if (s.size > k) s.delete(nums[i - k]);
    }
    return false;
  }
}
```

## Best Time to Buy and Sell Stock -75 -150

https://neetcode.io/problems/buy-and-sell-crypto/question

```js
class Solution {
  /*
   * @param {number[]} prices
   * @return {number}
   */
  maxProfit(prices) {
    let a = 0,
      b = prices[0];
    for (let i = 1; i < prices.length; i++) {
      a = Math.max(a, prices[i] - b);
      b = Math.min(b, prices[i]);
    }
    return a;
  }
}
```

## Minimum Recolors to Get K Consecutive Black Blocks

https://neetcode.io/problems/minimum-recolors-to-get-k-consecutive-black-blocks/question

```js
class Solution {
  /*
   * @param {string} blocks
   * @param {number} k
   * @return {number}
   */
  minimumRecolors(blocks, k) {
    let a = blocks.slice(0, k).replaceAll("B", "").length;
    let a0 = a;
    for (let i = k; i < blocks.length; i++) {
      a = a - (blocks[i - k] == "W" ? 1 : 0) + (blocks[i] == "W" ? 1 : 0);
      a0 = a < a0 ? a : a0;
    }
    return a0;
  }
}
```

## Minimum Difference Between Highest And Lowest of K Scores

https://neetcode.io/problems/minimum-difference-between-highest-and-lowest-of-k-scores/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  minimumDifference(nums, k) {
    nums.sort((x1, x2) => x1 - x2);
    let a = Infinity;
    k--;
    for (let i = k; i < nums.length; i++) {
      a = nums[i] - nums[i - k] < a ? nums[i] - nums[i - k] : a;
    }
    return a;
  }
}
```

## Defuse the Bomb

https://neetcode.io/problems/defuse-the-bomb/question

```js
/*
 * @param {number[]} code
 * @param {number} k
 * @return {number[]}
 */
const mod = (a, m) => ((a % m) + m) % m;

const decrypt = (code, k) => {
  const n = code.length;
  let a = [];
  for (let i1 = 0; i1 < code.length; i1++) {
    let b = 0;
    if (k > 0) {
      for (let i2 = i1 + 1; i2 <= i1 + k; i2++) b += code[mod(i2, n)];
    } else {
      for (let i2 = i1 - 1; i2 >= i1 + k; i2--) b += code[mod(i2, n)];
    }
    a.push(b);
  }
  return a;
};
```

```js
/*
 * @param {number[]} code
 * @param {number} k
 * @return {number[]}
 */
const decrypt = (code, k) => {
  const n = code.length;
  let a = Array(n).fill(0);
  if (k == 0) return a;
  let b = 0;
  let l, r;
  [l, r] = k > 0 ? [1, k] : [k, -1];
  for (let i = l; i <= r; i++) b += code[(i + n) % n];
  for (let i = 0; i < n; i++) {
    a[i] = b;
    b -= code[(l + i + n) % n];
    b += code[(r + i + 1 + n) % n];
  }
  return a;
};
```

---

---

---

# Binary Search

## Binary Search -150

https://neetcode.io/problems/binary-search/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number}
   */
  search(nums, target) {
    let l = 0,
      r = nums.length - 1,
      m;
    while (l <= r) {
      m = Math.floor((l + r) / 2);
      //console.log([l,r,m]);
      if (nums[m] == target) return m;
      [l, r] = nums[m] < target ? [m + 1, r] : [l, m - 1];
    }
    return -1;
  }
}
```

## Search Insert Position

https://neetcode.io/problems/search-insert-position/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number}
   */
  searchInsert(nums, target) {
    let l = 0,
      r = nums.length - 1,
      m;
    while (l <= r) {
      m = Math.floor((l + r) / 2);
      //console.log([l,r,m]);
      if (nums[m] == target) return m;
      [l, r] = nums[m] < target ? [m + 1, r] : [l, m - 1];
    }
    return nums[m] < target ? m + 1 : m;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number}
   */
  searchInsert(nums, target) {
    let l = 0,
      r = nums.length - 1;
    while (l <= r) {
      const m = Math.floor((l + r) / 2);
      if (nums[m] === target) return m;
      if (nums[m] < target) {
        l = m + 1;
      } else {
        r = m - 1;
      }
    }
    return l;
  }
}
```

## Guess Number Higher Or Lower

https://neetcode.io/problems/guess-number-higher-or-lower/question

```js
/*
 * Forward declaration of guess API.
 * @param {number} num   your guess
 * @return 	     -1 if num is higher than the picked number
 *			      1 if num is lower than the picked number
 *               otherwise return 0
 * function guess(num) {}
 */

class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  guessNumber(n) {
    let l = 1,
      r = n,
      m;
    while (l <= r) {
      m = Math.floor((l + r) / 2);
      if (guess(m) == 0) return m;
      [l, r] = guess(m) > 0 ? [m + 1, r] : [l, m - 1];
    }
  }
}
/*
 * Forward declaration of guess API.
 * @param {number} num   your guess
 * @return 	     -1 if num is higher than the picked number
 *			      1 if num is lower than the picked number
 *               otherwise return 0
 * function guess(num) {}
 */

class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  guessNumber(n) {
    let l = 1,
      r = n,
      m;
    while (l <= r) {
      m = Math.floor((l + r) / 2);
      if (guess(m) == 0) return m;
      [l, r] = guess(m) > 0 ? [m + 1, r] : [l, m - 1];
    }
  }
}
```

## Arranging Coins

https://neetcode.io/problems/arranging-coins/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  arrangeCoins(n) {
    let a = 1;
    while ((a * (a + 1)) / 2 <= n) a++;
    return a - 1;
  }
}
```

## Valid Perfect Square

https://neetcode.io/problems/valid-perfect-square/question

```js
class Solution {
  /*
   * @param {number} num
   * @return {boolean}
   */
  isPerfectSquare(num) {
    return num  0.5 % 1 == 0;
  }
}
```

## Sqrt(x)

https://neetcode.io/problems/sqrtx/question

```js
class Solution {
  /*
   * @param {number} x
   * @return {number}
   */
  mySqrt(x) {
    let l = 0,
      r = x,
      m;
    while (l <= r) {
      m = Math.floor((l + r) / 2);
      if (m ** 2 == x) return m;
      [l, r] = m ** 2 < x ? [m + 1, r] : [l, m - 1];
    }
    return m ** 2 > x ? m - 1 : m;
  }
}
```

---

---

---

# Linked List

## Reverse Linked List -75 -150

https://neetcode.io/problems/reverse-a-linked-list/question

```js
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /**
   * @param {ListNode} head
   * @return {ListNode}
   */
  reverseList(head) {
    let a = null;
    while (head) [head.next, a, head] = [a, head, head.next];
    return a;
  }
}
```

## Merge Two Sorted Linked Lists -75 -150

https://neetcode.io/problems/merge-two-sorted-linked-lists/question

```js
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /**
   * @param {ListNode} list1
   * @param {ListNode} list2
   * @return {ListNode}
   */
  mergeTwoLists(list1, list2) {
    let n0 = new ListNode(),
      n = n0;
    while (list1 && list2) {
      [n.next, list1, list2] =
        list1.val < list2.val
          ? [list1, list1.next, list2]
          : [list2, list1, list2.next];
      n = n.next;
    }
    n.next = list1 || list2;
    return n0.next;
  }
}
```

## Linked List Cycle Detection -75 -150

https://neetcode.io/problems/linked-list-cycle-detection/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /*
   * @param {ListNode} head
   * @return {boolean}
   */
  hasCycle(head) {
    let n1 = head,
      n2 = head;
    while (n2 && n2.next) {
      [n1, n2] = [n1.next, n2.next.next];
      if (n1 === n2) return true;
    }
    return false;
  }
}
```

## Palindrome Linked List

https://neetcode.io/problems/palindrome-linked-list/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} head
   * @return {boolean}
   */
  isPalindrome(head) {
    let a = [],
      b = head;
    while (b) {
      a.push(b.val);
      b = b.next;
    }
    let l = 0,
      r = a.length - 1;
    while (l < r) if (a[l++] != a[r--]) return false;
    return true;
  }
}
```

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} head
   * @return {boolean}
   */
  isPalindrome(head) {
    let n1 = head,
      n2 = head;
    while (n2 && n2.next) [n1, n2] = [n1.next, n2.next.next];
    let n = !n2 ? n1 : n1.next;
    let a = null;
    while (n) [n.next, a, n] = [a, n, n.next];
    while (a) {
      if (a.val != head.val) return false;
      [head, a] = [head.next, a.next];
    }
    return true;
  }
}
```

## Remove Linked List Elements

https://neetcode.io/problems/remove-linked-list-elements/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /
   * @param {ListNode} head
   * @param {number} val
   * @return {ListNode}
   */
  removeElements(head, val) {
    while (head && head.val == val) head = head.next;
    let a = head;
    while (a && a.next) {
      if (a.next.val == val) a.next = a.next.next;
      else a = a.next;
    }
    return head;
  }
}
```

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} head
   * @param {number} val
   * @return {ListNode}
   */
  removeElements(head, val) {
    const a = new ListNode();
    let n = a;
    while (head) {
      if (head.val != val) {
        n.next = head;
        n = n.next;
      }
      head = head.next;
    }
    n.next = null;
    return a.next;
  }
}
```

## Remove Duplicates from Sorted List

https://leetcode.com/problems/remove-duplicates-from-sorted-list/description/

```js
/*
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/*
 * @param {ListNode} head
 * @return {ListNode}
 */
const deleteDuplicates = (head) => {
  let a = head;
  while (a && a.next) {
    if (a.val == a.next.val) a.next = a.next.next;
    else a = a.next;
  }
  return head;
};
```

## Middle of the Linked List

https://neetcode.io/problems/middle-of-the-linked-list/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} head
   * @return {ListNode}
   */
  middleNode(head) {
    let n1 = head,
      n2 = head;
    while (n2 && n2.next) {
      n1 = n1.next;
      n2 = n2.next.next;
    }
    return n1;
  }
}
```

## Intersection of Two Linked Lists

https://neetcode.io/problems/intersection-of-two-linked-lists/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} headA
   * @param {ListNode} headB
   * @return {ListNode}
   */
  getIntersectionNode(headA, headB) {
    let a = headA;
    while (a) [a.val, a] = [-a.val, a.next];
    let b = headB,
      c = null;
    while (b && b.val > 0) b = b.next;
    c = b;
    while (b) [b.val, b] = [-b.val, b.next];
    return c;
  }
}
```

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} headA
   * @param {ListNode} headB
   * @return {ListNode}
   */
  getIntersectionNode(headA, headB) {
    let a = headA,
      b = headB;
    while (a != b) {
      a = a ? a.next : headB;
      b = b ? b.next : headA;
    }
    return a;
  }
}
```

---

---

---

# Trees

## Binary Tree Inorder Traversal

https://neetcode.io/problems/binary-tree-inorder-traversal/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[]}
   */
  inorderTraversal(root) {
    let a = [],
      b = [];
    while (root || b.length) {
      while (root) {
        b.push(root);
        root = root.left;
      }
      root = b.pop();
      a.push(root.val);
      root = root.right;
    }
    return a;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[]}
   */
  inorderTraversal(root) {
    const a = [];
    const dfs = (n) => {
      if (!n) return;
      dfs(n.left);
      a.push(n.val);
      dfs(n.right);
    };
    dfs(root);
    return a;
  }
}
```

## Binary Tree Preorder Traversal

https://neetcode.io/problems/binary-tree-preorder-traversal/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[]}
   */
  preorderTraversal(root) {
    let a = [],
      b = [];
    while (root || b.length) {
      while (root) {
        a.push(root.val);
        b.push(root.right);
        root = root.left;
      }
      root = b.pop();
    }
    return a;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[]}
   */
  preorderTraversal(root) {
    const a = [];
    const dfs = (n) => {
      if (!n) return;
      a.push(n.val);
      dfs(n.left);
      dfs(n.right);
    };
    dfs(root);
    return a;
  }
}
```

## Binary Tree Postorder Traversal

https://neetcode.io/problems/binary-tree-postorder-traversal/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[]}
   */
  postorderTraversal(root) {
    let a = [],
      b = [root],
      c = [false];
    while (b.length) {
      root = b.pop();
      const d = c.pop();
      if (root) {
        if (d) a.push(root.val);
        else {
          b.push(root);
          c.push(true);
          b.push(root.right);
          c.push(false);
          b.push(root.left);
          c.push(false);
        }
      }
    }
    return a;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[]}
   */
  postorderTraversal(root) {
    const a = [];
    const dfs = (n) => {
      if (!n) return;
      dfs(n.left);
      dfs(n.right);
      a.push(n.val);
    };
    dfs(root);
    return a;
  }
}
```

## N-ary Tree Postorder Traversal

https://neetcode.io/problems/n-ary-tree-postorder-traversal/question

```js
/*
 * Definition for a binary tree node.
 * class Node {
 *     constructor(val = 0, children = []) {
 *         this.val = val;
 *         this.children = children;
 *     }
 * }
 */
class Solution {
  /*
   * @param {Node|null} root
   * @return {number[]}
   */
  postorder(root) {
    const a = [];
    const dfs = (n) => {
      if (!n) return;
      for (let i of n.children) dfs(i);
      a.push(n.val);
    };
    dfs(root);
    return a;
  }
}
```

## Invert Binary Tree -75 -150

https://neetcode.io/problems/invert-a-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {TreeNode}
   */
  invertTree(root) {
    const dfs = (n) => {
      if (!n) return;
      [n.left, n.right] = [n.right, n.left];
      dfs(n.left);
      dfs(n.right);
    };
    dfs(root);
    return root;
  }
}
```

## Maximum Depth of Binary Tree -75 -150

https://neetcode.io/problems/depth-of-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {number}
   */
  maxDepth(root) {
    let a0 = 0;
    const dfs = (n, a) => {
      if (!n) return;
      a++;
      a0 = a > a0 ? a : a0;
      dfs(n.left, a);
      dfs(n.right, a);
      return;
    };
    dfs(root, 0);
    return a0;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {number}
   */
  maxDepth(n) {
    if (!n) return 0;
    const l = this.maxDepth(n.left);
    const r = this.maxDepth(n.right);
    return 1 + Math.max(l, r);
  }
}
```

## Diameter of Binary Tree -150

https://neetcode.io/problems/binary-tree-diameter/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {number}
   */
  diameterOfBinaryTree(n) {
    let a = 0;
    const dfs = (n) => {
      if (!n) return 0;
      const l = dfs(n.left);
      const r = dfs(n.right);
      a = l + r > a ? l + r : a;
      return 1 + Math.max(l, r);
    };
    dfs(n);
    return a;
  }
}
```

## Balanced Binary Tree -150

https://neetcode.io/problems/balanced-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {boolean}
   */
  isBalanced(root) {
    const dfs = (n) => {
      if (!n) return 0;
      const l = dfs(n.left);
      const r = dfs(n.right);
      if (l == -1 || r == -1 || Math.abs(l - r) > 1) return -1;
      return 1 + Math.max(l, r);
    };
    return dfs(root) > -1;
  }
}
```

## Same Binary Tree -75 -150

https://neetcode.io/problems/same-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} p
   * @param {TreeNode} q
   * @return {boolean}
   */
  isSameTree(p, q) {
    const dfs = (n1, n2) => {
      if (!n1 || !n2) return n1 === n2;
      const l = dfs(n1.left, n2.left);
      const r = dfs(n1.right, n2.right);
      return l && r && n1.val == n2.val;
    };
    return dfs(p, q);
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} p
   * @param {TreeNode} q
   * @return {boolean}
   */
  isSameTree(p, q) {
    if (!p || !q) return p === q;
    return (
      p.val == q.val &&
      this.isSameTree(p.left, q.left) &&
      this.isSameTree(p.right, q.right)
    );
  }
}
```

## Subtree of Another Tree -75 -150

https://neetcode.io/problems/subtree-of-a-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @param {TreeNode} subRoot
   * @return {boolean}
   */
  isSubtree(root, subRoot) {
    const fn = (n1, n2) => {
      if (!n1 || !n2) return n1 === n2;
      return n1.val == n2.val && fn(n1.left, n2.left) && fn(n1.right, n2.right);
    };
    const dfs = (n) => {
      if (!n) return false;
      if (fn(n, subRoot)) return true;
      return dfs(n.left) || dfs(n.right);
    };
    return dfs(root);
  }
}
```

## Convert Sorted Array to Binary Search Tree

https://neetcode.io/problems/convert-sorted-array-to-binary-search-tree/question

```js
/*
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/*
 * @param {number[]} nums
 * @return {TreeNode}
 */
const sortedArrayToBST = (nums) => {
  const dfs = (l, r) => {
    if (l > r) return null;
    const m = (l + r) >> 1;
    return { val: nums[m], left: dfs(l, m - 1), right: dfs(m + 1, r) };
  };
  return dfs(0, nums.length - 1);
};
```

## Merge Two Binary Trees

https://neetcode.io/problems/merge-two-binary-trees/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root1
   * @param {TreeNode} root2
   * @return {TreeNode}
   */
  mergeTrees(root1, root2) {
    if (!root1 && !root2) return null;
    return new TreeNode(
      (root1?.val ?? 0) + (root2?.val ?? 0),
      this.mergeTrees(root1?.left, root2?.left),
      this.mergeTrees(root1?.right, root2?.right),
    );
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root1
   * @param {TreeNode} root2
   * @return {TreeNode}
   */
  mergeTrees(root1, root2) {
    if (!root1) return root2;
    if (!root2) return root1;
    return new TreeNode(
      (root1.val += root2.val),
      this.mergeTrees(root1.left, root2.left),
      this.mergeTrees(root1.right, root2.right),
    );
  }
}
```

## Path Sum

https://neetcode.io/problems/path-sum/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {number} targetSum
   * @return {boolean}
   */
  hasPathSum(root, targetSum) {
    const dfs = (n, s) => {
      if (!n) return false;
      s += n.val;
      if (!n.left && !n.right) return s == targetSum;
      return dfs(n.left, s) || dfs(n.right, s);
    };
    return dfs(root, 0);
  }
}
```

## Range Sum of BST

https://neetcode.io/problems/range-sum-of-bst/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {number} low
   * @param {number} high
   * @return {number}
   */
  rangeSumBST(root, low, high) {
    let a = 0;
    const dfs = (n) => {
      if (!n) return;
      if (n.val >= low && n.val <= high) a += n.val;
      dfs(n.left);
      dfs(n.right);
    };
    dfs(root);
    return a;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {number} low
   * @param {number} high
   * @return {number}
   */
  rangeSumBST(root, low, high) {
    const dfs = (node) => {
      if (!node) return 0;
      if (node.val < low) return dfs(node.right);
      if (node.val > high) return dfs(node.left);
      return node.val + dfs(node.left) + dfs(node.right);
    };
    return dfs(root);
  }
}
```

## Leaf-Similar Trees

https://neetcode.io/problems/leaf-similar-trees/question

```js
/*
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/*
 * @param {TreeNode} root1
 * @param {TreeNode} root2
 * @return {boolean}
 */
const leafSimilar = (root1, root2) => {
  const fn = (n, a) => {
    if (!n) return;
    if (!n.left && !n.right) {
      a.push(n.val);
      return;
    }
    fn(n.left, a);
    fn(n.right, a);
  };

  const a1 = [];
  fn(root1, a1);
  const a2 = [];
  fn(root2, a2);
  return a1.join(",") == a2.join(",");
};
```

```js
/*
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/*
 * @param {TreeNode} root1
 * @param {TreeNode} root2
 * @return {boolean}
 */
const leafSimilar = (root1, root2) => {
  const dfs = (n) => {
    if (!n) return "";
    if (!n.left && !n.right) return n.val + ",";
    return dfs(n.left) + dfs(n.right);
  };
  return dfs(root1) == dfs(root2);
};
```

## Evaluate Boolean Binary Tree

https://neetcode.io/problems/evaluate-boolean-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {boolean}
   */
  evaluateTree(n) {
    const dfs = (n) => {
      if (n.val < 2) return !!n.val;
      const left = dfs(n.left),
        right = dfs(n.right);
      return n.val == 2 ? left || right : left && right;
    };
    return dfs(n);
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {boolean}
   */
  evaluateTree(n) {
    if (!n.left && !n.right) return !!n.val;
    const l = this.evaluateTree(n.left);
    const r = this.evaluateTree(n.right);
    if (n.val == 2) return l || r;
    if (n.val == 3) return l && r;
  }
}
```

## Minimum Distance Between BST Nodes

https://neetcode.io/problems/minimum-distance-between-bst-nodes/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {number}
   */
  minDiffInBST(root) {
    let a = -Infinity,
      b = Infinity;
    const dfs = (n) => {
      if (!n) return;
      dfs(n.left);
      b = n.val - a < b ? n.val - a : b;
      a = n.val;
      dfs(n.right);
    };
    dfs(root);
    return b;
  }
}
```

## Symmetric Tree

https://neetcode.io/problems/symmetric-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {boolean}
   */
  isSymmetric(root) {
    const dfs1 = (n) => {
      if (!n) {
        a1.push(null);
        return;
      }
      a1.push(n.val);
      dfs1(n.left);
      dfs1(n.right);
    };
    let a1 = [];
    dfs1(root.left);

    const dfs2 = (n) => {
      if (!n) {
        a2.push(null);
        return;
      }
      a2.push(n.val);
      dfs2(n.right);
      dfs2(n.left);
    };
    let a2 = [];
    dfs2(root.right);

    return a1.join(",") == a2.join(",");
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {boolean}
   */
  isSymmetric(root) {
    const dfs = (l, r) => {
      if (!l && !r) return true;
      if (!l || !r) return false;
      if (l.val != r.val) return false;
      return dfs(l.left, r.right) && dfs(l.right, r.left);
    };
    return dfs(root.left, root.right);
  }
}
```

---

---

---

# Tries

## Count Prefix and Suffix Pairs I

https://neetcode.io/problems/count-prefix-and-suffix-pairs-i/question

```js
class Solution {
  /*
   * @param {string[]} words
   * @return {number}
   */
  isPrefixAndSuffix(str1, str2) {
    const n = str1.length;
    return str2.slice(0, n) == str1 && str2.slice(-n) == str1;
  }

  countPrefixSuffixPairs(words) {
    let a = 0;
    for (let i = 0; i < words.length - 1; i++) {
      for (let j = i + 1; j < words.length; j++) {
        a += this.isPrefixAndSuffix(words[i], words[j]) ? 1 : 0;
      }
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {string[]} words
   * @return {number}
   */
  countPrefixSuffixPairs(words) {
    const map = new Map();
    let res = 0;
    for (const w of words) {
      const n = w.length;
      for (let len = 1; len <= n; len++) {
        const pre = w.slice(0, len);
        const suf = w.slice(n - len);
        if (pre == suf && map.has(pre)) {
          res += map.get(pre);
        }
      }
      map.set(w, (map.get(w) || 0) + 1);
    }
    return res;
  }
}
```

## Counting Words With a Given Prefix

https://neetcode.io/problems/counting-words-with-a-given-prefix/question

```js
class Solution {
  /*
   * @param {string[]} words
   * @param {string} pref
   * @return {number}
   */
  prefixCount(words, pref) {
    const re = new RegExp("^" + pref);
    let a = 0;
    for (let i of words) a = re.test(i) ? a + 1 : a;
    return a;
  }
}
```

```js
class TrieNode {
  constructor() {
    this.child = {};
    this.n = 0;
  }
}

class Trie {
  constructor() {
    this.root = new TrieNode();
  }

  add(w, len) {
    let a = this.root;
    for (let i = 0; i < Math.min(w.length, len); i++) {
      const c = w[i];
      if (!(c in a.child)) a.child[c] = new TrieNode();
      a = a.child[c];
      a.n++;
    }
  }

  count(pref) {
    let a = this.root;
    for (let c of pref) {
      if (!(c in a.child)) return 0;
      a = a.child[c];
    }
    return a.n;
  }
}

class Solution {
  /*
   * @param {string[]} words
   * @param {string} pref
   * @return {number}
   */
  prefixCount(words, pref) {
    const tr = new Trie();
    for (let w of words) {
      if (w.length >= pref.length) tr.add(w, pref.length);
    }
    return tr.count(pref);
  }
}
```

---

---

---

# Heap/Priority Queue

## Kth Largest Element in a Stream -150

https://neetcode.io/problems/kth-largest-integer-in-a-stream/question

```js
class KthLargest {
  /*
   * @param {number} k
   * @param {number[]} nums
   */
  constructor(k, nums) {
    this.k = k;
    this.nums = nums;
  }

  /*
   * @param {number} val
   * @return {number}
   */
  add(val) {
    this.nums.push(val);
    this.nums.sort((x1, x2) => x2 - x1).slice(0, this.k);
    return this.nums[this.k - 1];
  }
}
```

```js
class KthLargest {
  /*
   * @param {number} k
   * @param {number[]} nums
   */
  constructor(k, nums) {
    this.k = k;
    this.heap = [];
    for (let x of nums) this.add(x);
  }

  add(x) {
    const a = this.heap;
    if (a.length === this.k && x <= a[0]) return a[0];
    let i = a.length;
    a.push(x);
    while (i) {
      const p = (i - 1) >> 1;
      if (a[p] <= x) break;
      a[i] = a[p];
      i = p;
    }
    a[i] = x;
    if (a.length > this.k) {
      x = a.pop();
      i = 0;
      while (true) {
        let c = i * 2 + 1;
        if (c >= a.length) break;
        if (a[c + 1] < a[c]) c++;
        if (a[c] >= x) break;
        a[i] = a[c];
        i = c;
      }
      a[i] = x;
    }
    return a[0];
  }
}
```

## Last Stone Weight -150

https://neetcode.io/problems/last-stone-weight/question

```js
class Solution {
  /*
   * @param {number[]} stones
   * @return {number}
   */
  lastStoneWeight(stones) {
    this.stones = stones;
    while (this.stones.length > 1) {
      this.stones.sort((x1, x2) => x1 - x2);
      const b = this.stones.pop() - this.stones.pop();
      if (b) this.stones.push(b);
    }
    return this.stones[0] ?? 0;
  }
}
```

```js
class MaxHeap {
  constructor(nums) {
    this.heap = [...nums].sort((x1, x2) => x2 - x1);
  }
  set(num) {
    const a = this.heap;
    let i = a.length;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (a[p] >= num) break;
      a[i] = a[p];
      i = p;
    }
    a[i] = num;
  }
  get() {
    const a = this.heap,
      x = a.pop(),
      n = a.length;
    if (!n) return x;
    const b = a[0];
    let i = 0;
    while (true) {
      let c = i * 2 + 1;
      if (c >= n) break;
      if (a[c + 1] > a[c]) c++;
      if (a[c] <= x) break;
      a[i] = a[c];
      i = c;
    }
    a[i] = x;
    return b;
  }
  size() {
    return this.heap.length;
  }
}

class Solution {
  /*
   * @param {number[]} stones
   * @return {number}
   */
  lastStoneWeight(stones) {
    let a = new MaxHeap(stones);
    while (a.size() > 1) {
      const b = a.get() - a.get();
      if (b) a.set(b);
    }
    return a.get() ?? 0;
  }
}
```

## Take Gifts From the Richest Pile

https://neetcode.io/problems/take-gifts-from-the-richest-pile/question

```js
class Solution {
  /*
   * @param {number[]} gifts
   * @param {number} k
   * @return {number}
   */
  pickGifts(gifts, k) {
    for (let i = 0; i < k; i++) {
      const ii = gifts.indexOf(Math.max(...gifts));
      gifts[ii] = Math.floor(gifts[ii]  0.5);
    }
    return gifts.reduce((a, x) => a + x, 0);
  }
}
```

```js
class MaxHeap {
  constructor(nums) {
    this.heap = [...nums].sort((x1, x2) => x2 - x1);
  }
  set(num) {
    const a = this.heap;
    let i = a.length;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (a[p] >= num) break;
      a[i] = a[p];
      i = p;
    }
    a[i] = num;
  }
  get() {
    const a = this.heap,
      x = a.pop(),
      n = a.length;
    if (!n) return x;
    const b = a[0];
    let i = 0;
    while (true) {
      let c = i * 2 + 1;
      if (c >= n) break;
      if (a[c + 1] > a[c]) c++;
      if (a[c] <= x) break;
      a[i] = a[c];
      i = c;
    }
    a[i] = x;
    return b;
  }
  size() {
    return this.heap.length;
  }
}

class Solution {
  /*
   * @param {number[]} gifts
   * @param {number} k
   * @return {number}
   */
  pickGifts(gifts, k) {
    let a = new MaxHeap(gifts);
    for (let i = 0; i < k; i++) a.set((a.get()  0.5) | 0);
    let b = 0;
    while (a.size()) b += a.get();
    return b;
  }
}
```

## Final Array State After K Multiplication Operations I

https://neetcode.io/problems/final-array-state-after-k-multiplication-operations-i/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @param {number} multiplier
   * @return {number[]}
   */
  getFinalState(nums, k, multiplier) {
    for (let i = 0; i < k; i++) {
      const ii = nums.indexOf(Math.min(...nums));
      nums[ii] = nums[ii] * multiplier;
    }
    return nums;
  }
}
```

---

---

---

# Back Tracking

## Sum of All Subsets XOR Total

https://neetcode.io/problems/sum-of-all-subset-xor-totals/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  subsetXORSum(nums) {
    let a = 0;
    for (let i of nums) a |= i;
    return a << (nums.length - 1);
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  subsetXORSum(nums) {
    const dfs = (i, x) =>
      i == nums.length ? x : dfs(i + 1, x ^ nums[i]) + dfs(i + 1, x);

    return dfs(0, 0);
  }
}
```

---

---

---

# Intervals

## Meeting Rooms -75 -150

https://neetcode.io/problems/meeting-schedule/question

```js
/*
 * Definition of Interval:
 * class Interval {
 *   constructor(start, end) {
 *     this.start = start;
 *     this.end = end;
 *   }
 * }
 */

class Solution {
  /*
   * @param {Interval[]} intervals
   * @returns {boolean}
   */
  canAttendMeetings(intervals) {
    intervals.sort((x1, x2) => x1.start - x2.start);
    for (let i = 1; i < intervals.length; i++) {
      if (intervals[i].start < intervals[i - 1].end) return false;
    }
    return true;
  }
}
```

---

---

---

# Greedy

## Buy Two Chocolates

https://neetcode.io/problems/buy-two-chocolates/question

```js
class Solution {
  /*
   * @param {number[]} prices
   * @param {number} money
   * @return {number}
   */
  buyChoco(prices, money) {
    prices.sort((x1, x2) => x1 - x2);
    const a = prices[0] + prices[1];
    return money < a ? money : money - a;
  }
}
```

## Lemonade Change

https://neetcode.io/problems/lemonade-change/question

```js
class Solution {
  /*
   * @param {number[]} bills
   * @return {boolean}
   */
  lemonadeChange(bills) {
    let a05 = 0,
      a10 = 0,
      a20 = 0;
    for (let i of bills) {
      if (i == 5) {
        a05++;
      } else if (i == 10) {
        (a05--, a10++);
      } else {
        if (a10 > 0) {
          (a05--, a10--);
        } else {
          a05 -= 3;
        }
      }
      if (a05 < 0) return false;
    }
    return true;
  }
}
```

## Minimum Number of Moves to Seat Everyone

https://neetcode.io/problems/minimum-number-of-moves-to-seat-everyone/question

```js
class Solution {
  /*
   * @param {number[]} seats
   * @param {number[]} students
   * @return {number}
   */
  minMovesToSeat(seats, students) {
    seats.sort((x1, x2) => x1 - x2);
    students.sort((x1, x2) => x1 - x2);
    let a = 0;
    for (let i = 0; i < seats.length; i++)
      a += Math.abs(seats[i] - students[i]);
    return a;
  }
}
```

## Maximum Odd Binary Number

https://neetcode.io/problems/maximum-odd-binary-number/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {string}
   */
  maximumOddBinaryNumber(s) {
    return s.replaceAll("0", "").slice(1) + s.replaceAll("1", "") + "1";
  }
}
```

## Maximum Nesting Depth of the Parentheses

https://neetcode.io/problems/maximum-nesting-depth-of-the-parentheses/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  maxDepth(s) {
    let a = 0,
      b = 0;
    for (let i of s) {
      if (i == "(") b++;
      else if (i == ")") b--;
      a = Math.max(b, a);
    }
    return a;
  }
}
```

## Check if One String Swap Can Make Strings Equal

https://neetcode.io/problems/check-if-one-string-swap-can-make-strings-equal/question

```js
class Solution {
  /*
   * @param {string} s1
   * @param {string} s2
   * @return {boolean}
   */
  areAlmostEqual(s1, s2) {
    if (s1 == s2) return true;
    let a = [];
    for (let i = 0; i < s1.length; i++) {
      if (s1[i] != s2[i]) {
        a.push(i);
        if (a.length > 2) return false;
      }
    }
    return a.length == 2 && s1[a[0]] == s2[a[1]] && s1[a[1]] == s2[a[0]];
  }
}
```

## Make Two Arrays Equal by Reversing Subarrays

https://neetcode.io/problems/make-two-arrays-equal-by-reversing-subarrays/question

```js
class Solution {
  /*
   * @param {number[]} target
   * @param {number[]} arr
   * @return {boolean}
   */
  canBeEqual(target, arr) {
    return target.sort().join(",") == arr.sort().join(",");
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} target
   * @param {number[]} arr
   * @return {boolean}
   */
  canBeEqual(target, arr) {
    let a = {};
    for (let i of target) a[i] = (a[i] ?? 0) + 1;
    for (let i of arr) {
      if (!a[i]) return false;
      a[i]--;
    }
    return true;
  }
}
```

---

---

---

# Graphs

## Island Perimeter

https://neetcode.io/problems/island-perimeter/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  islandPerimeter(grid) {
    let a = 0,
      b = 0;
    for (let i = 0; i < grid.length; i++) {
      for (let j = 0; j < grid[0].length; j++) {
        if (grid[i][j]) {
          a++;
          if (i > 0 && grid[i - 1][j]) b++;
          if (j > 0 && grid[i][j - 1]) b++;
        }
      }
    }
    return a * 4 - b * 2;
  }
}
```

## Verifying An Alien Dictionary

https://neetcode.io/problems/verifying-an-alien-dictionary/question

```js
class Solution {
  /*
   * @param {string[]} words
   * @param {string} order
   * @return {boolean}
   */
  isAlienSorted(words, order) {
    let a = {};
    for (let i = 0; i < 26; i++) a[order[i]] = String.fromCharCode(97 + i);
    //console.log(a);
    let b0 = "";
    for (let i of words) {
      let b = "";
      for (let j of i) b += a[j];
      if (b < b0) return false;
      b0 = b;
    }
    return true;
  }
}
```

## Find the Town Judge

https://neetcode.io/problems/find-the-town-judge/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} trust
   * @return {number}
   */
  findJudge(n, trust) {
    let c = Array(n + 1).fill(0);
    for (let [a, b] of trust) {
      c[a]--;
      c[b]++;
    }
    return c.findIndex((x) => x == n - 1);
  }
}
```

## Flood Fill

https://neetcode.io/problems/flood-fill/question

```js
class Solution {
  /*
   * @param {number[][]} image
   * @param {number} sr
   * @param {number} sc
   * @param {number} color
   * @return {number[][]}
   */
  floodFill(image, sr, sc, color) {
    const m = image.length;
    const n = image[0].length;
    const org = image[sr][sc];
    if (org == color) return image;
    const dfs = (y, x) => {
      if (y < 0 || x < 0 || y >= m || x >= n) return;
      if (image[y][x] != org) return;
      image[y][x] = color;
      dfs(y + 1, x);
      dfs(y - 1, x);
      dfs(y, x + 1);
      dfs(y, x - 1);
    };

    dfs(sr, sc);
    return image;
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} image
   * @param {number} sr
   * @param {number} sc
   * @param {number} color
   * @return {number[][]}
   */
  floodFill(image, sr, sc, color) {
    const m = image.length,
      n = image[0].length,
      org = image[sr][sc];
    if (org == color) return image;
    let q = [[sr, sc]];
    image[sr][sc] = color;
    while (q.length) {
      let q0 = [];
      for (const [y, x] of q) {
        for (const [dy, dx] of [
          [-1, 0],
          [0, -1],
          [1, 0],
          [0, 1],
        ]) {
          const y1 = y + dy,
            x1 = x + dx;
          if (y1 < 0 || y1 >= m || x1 < 0 || x1 >= n || image[y1][x1] != org)
            continue;
          image[y1][x1] = color;
          q0.push([y1, x1]);
        }
      }
      q = q0;
    }
    return image;
  }
}
```

---

---

---

# 1-D DP

## Climbing Stairs -75 -150

https://neetcode.io/problems/climbing-stairs/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  climbStairs(n) {
    let a = 1,
      b = 1;
    for (let i = 2; i <= n; i++) [a, b] = [b, a + b];
    return b;
  }
}
```

## Min Cost Climbing Stairs -150

https://neetcode.io/problems/min-cost-climbing-stairs/question

```js
class Solution {
  /*
   * @param {number[]} cost
   * @return {number}
   */
  minCostClimbingStairs(cost) {
    const n = cost.length;
    let dp = Array(n + 1).fill(Infinity);
    dp[0] = 0;
    dp[1] = 0;
    for (let i = 2; i <= n; i++) {
      dp[i] = Math.min(dp[i - 1] + cost[i - 1], dp[i - 2] + cost[i - 2]);
    }
    return dp[n];
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} cost
   * @return {number}
   */
  minCostClimbingStairs(cost) {
    let a = 0,
      b = 0;
    for (let i = 2; i <= cost.length; i++) {
      [a, b] = [b, Math.min(b + cost[i - 1], a + cost[i - 2])];
    }
    return b;
  }
}
```

## N-th Tribonacci Number

https://neetcode.io/problems/n-th-tribonacci-number/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  tribonacci(n) {
    let dp = Array(n + 1).fill(0);
    ((dp[1] = 1), (dp[2] = 1));
    for (let i = 3; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2] + dp[i - 3];
    return dp[n];
  }
}
```

```js
class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  tribonacci(n) {
    if (n == 0) return 0;
    let a = 0,
      b = 1,
      c = 1;
    for (let i = 3; i <= n; i++) [a, b, c] = [b, c, a + b + c];
    return c;
  }
}
```

---

---

---

# Bit Manupulation

## Single Number -150

https://neetcode.io/problems/single-number/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  singleNumber(nums) {
    let a = 0;
    for (let i of nums) a ^= i;
    return a;
  }
}
```

## Number of 1 Bits -75 -150

https://neetcode.io/problems/number-of-one-bits/question

```js
class Solution {
  /*
   * @param {number} n - a positive integer
   * @return {number}
   */
  hammingWeight(n) {
    let a = 0;
    while (n) {
      n &= n - 1;
      a++;
    }
    return a;
  }
}
```

## Counting Bits -75 -150

https://neetcode.io/problems/counting-bits/question

```js
class Solution {
  /**
   * @param {number} n
   * @return {number[]}
   */
  countBits(n) {
    let a = [0, 1];
    while (a.length <= n) a = [...a, ...a.map((x) => x + 1)];
    return a.slice(0, n + 1);
  }
}
```

```js
class Solution {
  /*
   * @param {number} n
   * @return {number[]}
   */
  countBits(n) {
    let a = [];
    for (let i = 0; i <= n; i++) {
      let b = i,
        c = 0;
      while (b) {
        b &= b - 1;
        c++;
      }
      a.push(c);
    }
    return a;
  }
}
```

## Add Binary

https://neetcode.io/problems/add-binary/question

```js
class Solution {
  /*
   * @param {string} a
   * @param {string} b
   * @return {string}
   */
  addBinary(a, b) {
    a = Array.from(a).map(Number).reverse();
    b = Array.from(b).map(Number).reverse();
    let c = [],
      d = 0;

    for (let i = 0; i < Math.max(a.length, b.length); i++) {
      const ai = a[i] ?? 0;
      const bi = b[i] ?? 0;
      c[i] = ai ^ bi ^ d;
      d = ai & bi || ai & d || bi & d;
    }
    if (d) c.push(d);
    return c.reverse().join("");
  }
}
```

```js
class Solution {
  /*
   * @param {string} a
   * @param {string} b
   * @return {string}
   */
  addBinary(a, b) {
    return (BigInt("0b" + a) + BigInt("0b" + b)).toString(2);
  }
}
```

## Minimum Bit Flips to Convert Number

https://neetcode.io/problems/minimum-bit-flips-to-convert-number/question

```js
class Solution {
  /*
   * @param {number} start
   * @param {number} goal
   * @return {number}
   */
  minBitFlips(start, goal) {
    let a = start ^ goal,
      b = 0;
    while (a) [a, b] = [a & (a - 1), b + 1];
    return b;
  }
}
```

## Reverse Bits -75 -150

https://neetcode.io/problems/reverse-bits/question

```js
class Solution {
  /*
   * @param {number} n - a positive integer
   * @return {number} - a positive integer
   */
  reverseBits(n) {
    let a = n.toString(2).padStart(32, "0");
    a = Array.from(a).reverse().join("");
    return Number("0b" + a);
  }
}
```

```js
class Solution {
  /**
   * @param {number} n - a positive integer
   * @return {number} - a positive integer
   */
  reverseBits(n) {
    let a = 0;
    for (let i = 0; i < 32; i++) {
      a = (a << 1) | (n & 1);
      n >>>= 1;
    }
    return a >>> 0;
  }
}
```

## Missing Number -75 -150

https://neetcode.io/problems/missing-number/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  missingNumber(nums) {
    for (let i = 0; i <= nums.length; i++) {
      if (!nums.includes(i)) return i;
    }
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  missingNumber(nums) {
    let a = 0;
    for (let i = 1; i <= nums.length; i++) a ^= i;
    for (let i of nums) a ^= i;
    return a;
  }
}
```

## Shuffle the Array

https://neetcode.io/problems/shuffle-the-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} n
   * @return {number[]}
   */
  shuffle(nums, n) {
    let a = [];
    for (let i = 0; i < n; i++) a.push(nums[i], nums[n + i]);
    return a;
  }
}
```

## Add to Array-Form of Integer

https://neetcode.io/problems/add-to-array-form-of-integer/question

```js
class Solution {
  /*
   * @param {number[]} num
   * @param {number} k
   * @return {number[]}
   */
  addToArrayForm(num, k) {
    const a = BigInt(num.join(""));
    const b = BigInt(k);
    return [...String(a + b)].map(Number);
  }
}
```

```js
/*
 * @param {number[]} num
 * @param {number} k
 * @return {number[]}
 */
const addToArrayForm = (num, k) => {
  let i = num.length - 1;
  while (k > 0 || i >= 0) {
    if (i >= 0) {
      k += num[i];
      num[i] = k % 10;
      i--;
    } else {
      num.unshift(k % 10);
    }
    k = (k / 10) | 0;
  }
  return num;
};
```

## Find the Difference

https://neetcode.io/problems/find-the-difference/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {string} t
   * @return {character}
   */
  findTheDifference(s, t) {
    let a = {};
    for (let i of s) a[i] = (a[i] ?? 0) + 1;
    for (let i of t) {
      if (!a[i]) return i;
      a[i]--;
    }
  }
}
```

## Power of Two

https://neetcode.io/problems/power-of-two/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {boolean}
   */
  isPowerOfTwo(n) {
    return Number.isInteger(Math.log2(n));
  }
}
```

---

---

---

# Math & Geometry

## Excel Sheet Column Title

https://neetcode.io/problems/excel-sheet-column-title/question

```js
class Solution {
  /*
   * @param {number} columnNumber
   * @return {string}
   */
  convertToTitle(columnNumber) {
    let n = columnNumber;
    let a = "";
    while (n > 0) {
      n--;
      a = String.fromCharCode((n % 26) + 65) + a;
      n = Math.floor(n / 26);
    }
    return a;
  }
}
```

## Greatest Common Divisor of Strings

https://neetcode.io/problems/greatest-common-divisor-of-strings/question

```js
class Solution {
  /*
   * @param {string} str1
   * @param {string} str2
   * @return {string}
   */
  gcdOfStrings(str1, str2) {
    let a = 0,
      b;
    if (str2.length > str1.length) [str2, str1] = [str1, str2];
    while (true) {
      a++;
      b = str2.slice(0, str2.length / a);
      if (str1.split(b).join("") == "" || b == "") return b;
    }
  }
}
```

## Count Odd Numbers in an Interval Range

https://neetcode.io/problems/count-odd-numbers-in-an-interval-range/question

```js
class Solution {
  /*
   * @param {number} low
   * @param {number} high
   * @return {number}
   */
  countOdds(low, high) {
    return ((high + 1) >> 1) - (low >> 1);
  }
}
```

## Matrix Diagonal Sum

https://neetcode.io/problems/matrix-diagonal-sum/question

```js
class Solution {
  /*
   * @param {number[][]} mat
   * @return {number}
   */
  diagonalSum(mat) {
    const n = mat.length;
    let a = 0;
    for (let i = 0; i < n; i++) {
      a += mat[i][i] + mat[i][n - i - 1];
    }
    if (n % 2) a -= mat[n >> 1][n >> 1];
    return a;
  }
}
```

## Calculate Money in Leetcode Bank

https://neetcode.io/problems/calculate-money-in-leetcode-bank/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  totalMoney(n) {
    const w = Math.floor(n / 7),
      d = n % 7;
    return 28 * w + (7 * w * (w - 1)) / 2 + d * w + (d * (d + 1)) / 2;
  }
}
```

## Largest Odd Number in String

https://neetcode.io/problems/largest-odd-number-in-string/question

```js
class Solution {
  /*
   * @param {string} num
   * @return {string}
   */
  largestOddNumber(num) {
    let n = num.length;
    while (n > 0) {
      if (num.at(n - 1) % 2 != 0) break;
      n--;
    }
    return num.slice(0, n);
  }
}
```

## Transpose Matrix

https://neetcode.io/problems/transpose-matrix/question

```js
class Solution {
  /*
   * @param {number[][]} matrix
   * @return {number[][]}
   */
  transpose(matrix) {
    let a = new Array(matrix[0].length);
    for (let i = 0; i < a.length; i++) a[i] = [];

    for (let i = 0; i < matrix.length; i++) {
      for (let j = 0; j < matrix[0].length; j++) a[j][i] = matrix[i][j];
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} matrix
   * @return {number[][]}
   */
  transpose(matrix) {
    return matrix[0].map((_, c) => matrix.map((r) => r[c]));
  }
}
```

## Image Smoother

https://neetcode.io/problems/image-smoother/question

```js
class Solution {
  /*
   * @param {number[][]} img
   * @return {number[][]}
   */
  imageSmoother(img) {
    const m = img.length,
      n = img[0].length;
    let a = Array.from({ length: m }, () => Array(n));
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        let b = 0,
          c = 0;
        for (let ii = -1; ii <= 1; ii++) {
          for (let jj = -1; jj <= 1; jj++) {
            if (i + ii < 0 || i + ii > m - 1 || j + jj < 0 || j + jj > n - 1)
              continue;
            b += img[i + ii][j + jj];
            c++;
          }
        }
        a[i][j] = (b / c) | 0;
      }
    }
    return a;
  }
}
```

## Count of Matches in Tournament

https://neetcode.io/problems/count-of-matches-in-tournament/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  numberOfMatches(n) {
    return n - 1;
  }
}
```

## Water Bottles

https://neetcode.io/problems/water-bottles/question

```js
class Solution {
  /*
   * @param {number} numBottles
   * @param {number} numExchange
   * @return {number}
   */
  numWaterBottles(numBottles, numExchange) {
    let a = numBottles,
      b = a;
    while (b >= numExchange) {
      const c = (b / numExchange) | 0;
      a += c;
      b = c + (b % numExchange);
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number} numBottles
   * @param {number} numExchange
   * @return {number}
   */
  numWaterBottles(numBottles, numExchange) {
    return (numBottles + (numBottles - 1) / (numExchange - 1)) | 0;
  }
}
```

## Largest Local Values in a Matrix

https://leetcode.com/problems/largest-local-values-in-a-matrix/description/

```js
/*
 * @param {number[][]} grid
 * @return {number[][]}
 */
const largestLocal = (grid) => {
  const n = grid.length;
  let a = [...Array(n)].map(() => Array(n - 2));
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n - 2; j++) {
      a[i][j] = Math.max(grid[i][j], grid[i][j + 1], grid[i][j + 2]);
    }
  }
  let b = [...Array(n - 2)].map(() => Array(n - 2));
  for (let j = 0; j < n - 2; j++) {
    for (let i = 0; i < n - 2; i++) {
      b[i][j] = Math.max(a[i][j], a[i + 1][j], a[i + 2][j]);
    }
  }
  return b;
};
```

```js
/*
 * @param {number[][]} grid
 * @return {number[][]}
 */
const largestLocal = (grid) => {
  const n = grid.length;
  const a = Array.from({ length: n - 2 }, () => Array(n - 2).fill(0));
  for (let i = 0; i < n - 2; i++) {
    for (let j = 0; j < n - 2; j++) {
      let b = 0;
      for (let x = 0; x < 3; x++) {
        for (let y = 0; y < 3; y++) b = Math.max(b, grid[i + x][j + y]);
      }
      a[i][j] = b;
    }
  }
  return a;
};
```

## Power of Four

https://neetcode.io/problems/power-of-four/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {boolean}
   */
  isPowerOfFour(n) {
    return Number.isInteger(Math.log2(n) / 2);
  }
}
```

## Lucky Numbers in a Matrix

https://neetcode.io/problems/lucky-numbers-in-a-matrix/question

```js
class Solution {
  /*
   * @param {number[][]} matrix
   * @return {number[]}
   */
  luckyNumbers(matrix) {
    const m = matrix.length;
    const n = matrix[0].length;
    let a = [];
    for (let i = 0; i < m; i++) {
      const c = Math.min(...matrix[i]);
      a.push(matrix[i].indexOf(c));
    }
    let b = [];
    for (let j = 0; j < n; j++) {
      let c = -Infinity,
        d;
      for (let i = 0; i < m; i++) {
        if (matrix[i][j] > c) [c, d] = [matrix[i][j], i];
      }
      b.push(d);
    }
    let c = [];
    for (let i = 0; i < m; i++) {
      if (b[a[i]] == i) c.push(matrix[i][a[i]]);
    }
    return c;
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} matrix
   * @return {number[]}
   */
  luckyNumbers(matrix) {
    const m = matrix.length;
    const n = matrix[0].length;
    const a = [];
    for (let i = 0; i < m; i++) {
      const b = Math.min(...matrix[i]);
      const c = matrix[i].indexOf(b);
      let d = true;
      for (let k = 0; k < m; k++) {
        if (matrix[k][c] > b) {
          d = false;
          break;
        }
      }
      if (d) a.push(b);
    }
    return a;
  }
}
```

## Non-Cyclical Number -150

https://neetcode.io/problems/non-cyclical-number/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {boolean}
   */
  isHappy(n) {
    let a = [];
    while (true) {
      const arr = Array.from(n + "");
      const b = arr.map((x) => x ** 2).reduce((x, a) => x + a);
      if (b == 1) return true;
      if (a.indexOf(b) != -1) return false;
      a.push(b);
      n = b;
    }
  }
}
```

## Plus One -150

https://neetcode.io/problems/plus-one/question

```js
class Solution {
  /*
   * @param {number[]} digits
   * @return {number[]}
   */
  plusOne(digits) {
    const a = digits.join("") * 1 + 1;
    return Array.from(a + "").map(Number);
  }
}
```

## Palindrome Number

https://neetcode.io/problems/palindrome-number/question

```js
class Solution {
  /*
   * @param {number} x
   * @return {boolean}
   */
  isPalindrome(x) {
    if (x < 0) return false;
    return [...(x + "")].reverse().join("") == x + "";
  }
}
```

## Ugly Number

https://neetcode.io/problems/ugly-number/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {boolean}
   */
  isUgly(n) {
    if (n <= 0) return false;
    while (n > 1) {
      const a = n;
      if (n % 2 == 0) n /= 2;
      if (n % 3 == 0) n /= 3;
      if (n % 5 == 0) n /= 5;
      if (n == a) return false;
    }
    return true;
  }
}
```

## Convert 1D Array Into 2D Array

https://neetcode.io/problems/convert-1d-array-into-2d-array/question

```js
class Solution {
  /*
   * @param {number[]} original
   * @param {number} m
   * @param {number} n
   * @return {number[][]}
   */
  construct2DArray(original, m, n) {
    const l = original.length;
    if (l != m * n) return [];
    let a = Array(m)
      .fill()
      .map(() => Array(n));
    for (let i = 0; i < l; i++) a[(i / n) | 0][i % n] = original[i];
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} original
   * @param {number} m
   * @param {number} n
   * @return {number[][]}
   */
  construct2DArray(original, m, n) {
    return original.length !== m * n
      ? []
      : Array.from({ length: m }, (_, i) => original.slice(i * n, i * n + n));
  }
}
```

## Shift 2D Grid

https://leetcode.com/problems/shift-2d-grid/description/

```js
/*
 * @param {number[][]} grid
 * @param {number} k
 * @return {number[][]}
 */
const shiftGrid = (grid, k) => {
  const m = grid.length;
  const n = grid[0].length;
  grid = grid.flat();
  for (let i = 0; i < k; i++) grid.unshift(grid.pop());
  let a = [];
  for (let i = 0; i < m; i++) a[i] = grid.slice(i * n, i * n + n);
  return a;
};
```

## Roman to Integer

https://neetcode.io/problems/roman-to-integer/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  romanToInt(s) {
    let a = Array.from(s);
    let b = { I: 1, V: 5, X: 10, L: 50, C: 100, D: 500, M: 1000 };
    let c = 0;
    while (a.length > 0) {
      const d = a.pop();
      c += b[d];
      if (c >= 500) {
        b.C = -100;
      } else if (c >= 50) {
        b.X = -10;
      } else if (c >= 5) {
        b.I = -1;
      }
    }
    return c;
  }
}
```

## Widest Vertical Area Between Two Points Containing No Points

https://neetcode.io/problems/widest-vertical-area-between-two-points-containing-no-points/question

```js
class Solution {
  /*
   * @param {number[][]} points
   * @return {number}
   */
  maxWidthOfVerticalArea(points) {
    const n = points.length;
    let a = [];
    for (let i = 0; i < n; i++) a.push(points[i][0]);
    a.sort((x1, x2) => x1 - x2);
    let b = 0;
    for (let i = 1; i < n; i++) b = a[i] - a[i - 1] > b ? a[i] - a[i - 1] : b;
    return b;
  }
}
```

---

---

---

# Medium Problems

# Javascript

## Memorize

https://leetcode.com/problems/memoize/description/

```js
/*
 * @param {Function} fn
 * @return {Function}
 */
function memoize(fn) {
  let a = {};
  return function (...args) {
    const b = args.toString();
    if (b in a) return a[b];
    a[b] = fn(...args);
    return a[b];
  };
}
/*
 * let callCount = 0;
 * const memoizedFn = memoize(function (a, b) {
 *	 callCount += 1;
 *   return a + b;
 * })
 * memoizedFn(2, 3) // 5
 * memoizedFn(2, 3) // 5
 * console.log(callCount) // 1
 */
```

## Curry

https://leetcode.com/problems/curry/description/

```js
/*
 * @param {Function} fn
 * @return {Function}
 */
const curry = (fn) => {
  return function curried(...a) {
    if (a.length >= fn.length) return fn(...a);
    return (...b) => curried(...a, ...b);
  };
};
```

## Promise Pool

https://leetcode.com/problems/promise-pool/description/

```js
/*
 * @param {Function[]} functions
 * @param {number} n
 * @return {Promise<void>}
 */
const promisePool = async (functions, n) => {
  let i = 0;
  const run = async () => {
    if (i == functions.length) return;
    await functions[i++]();
    await run();
  };
  await Promise.all(
    Array(Math.min(n, functions.length))
      .fill()
      .map(() => run()),
  );
};
```

## Cache with Time Limit

https://leetcode.com/problems/cache-with-time-limit/description/

```js
class TimeLimitedCache {
  constructor() {
    this.m = new Map();
  }

  /*
   * @param {number} key
   * @param {number} value
   * @param {number} duration
   * @return {boolean}
   */
  set(key, value, duration) {
    const now = Date.now();
    const exist = this.m.has(key) && this.m.get(key)[1] > now;
    this.m.set(key, [value, now + duration]);
    return exist;
  }

  /*
   * @param {number} key
   * @return {number}
   */
  get(key) {
    const v = this.m.get(key);
    return v && v[1] > Date.now() ? v[0] : -1;
  }

  /*
   * @return {number}
   */
  count() {
    const now = Date.now();
    let c = 0;
    for (const [, exp] of this.m.values()) {
      if (exp > now) c++;
    }
    return c;
  }
}
```

## Debounce

https://leetcode.com/problems/debounce/description/

```js
/*
 * @param {Function} fn
 * @param {number} t milliseconds
 * @return {Function}
 */
const debounce = (fn, t) => {
  let id;
  return (...args) => {
    clearTimeout(id);
    id = setTimeout(fn, t, ...args);
  };
};

/*
 * const log = debounce(console.log, 100);
 * log('Hello'); // cancelled
 * log('Hello'); // cancelled
 * log('Hello'); // Logged at t=100ms
 */
```

## Throttle

https://leetcode.com/problems/throttle/description/

```js
/*
 * @param {Function} fn
 * @param {number} t
 * @return {Function}
 */
const throttle = (fn, t) => {
  let a = false,
    b;
  const run = (...args) => {
    b = args;
    if (a) return;
    fn(...args);
    a = true;
    b = undefined;
    setTimeout(() => {
      a = false;
      if (b) run(...b);
    }, t);
  };
  return run;
};
```

## JSON Deep Equal

https://leetcode.com/problems/json-deep-equal/description/

```js
/*
 * @param {*} o1
 * @param {*} o2
 * @return {boolean}
 */
const areDeeplyEqual = (o1, o2) => {
  if (o1 === o2) return true;
  if (o1 === null || o2 === null) return false;
  if (typeof o1 !== "object" || typeof o2 !== "object") return false;
  if (Array.isArray(o1) !== Array.isArray(o2)) return false;

  let a = Object.keys(o1),
    b = Object.keys(o2);
  if (a.length !== b.length) return false;

  for (let i = 0; i < a.length; i++) {
    if (!(a[i] in o2) || !areDeeplyEqual(o1[a[i]], o2[a[i]])) return false;
  }
  return true;
};
```

## Convert Object to JSON String

https://leetcode.com/problems/convert-object-to-json-string/description/

```js
/*
 * @param {null|boolean|number|string|Array|Object} object
 * @return {string}
 */
const jsonStringify = (object) => {
  if (object === null) return "null";
  if (typeof object === "string") return `"${object}"`;
  if (typeof object !== "object") return String(object);
  if (Array.isArray(object)) {
    return `[${object.map((x) => jsonStringify(x)).join(",")}]`;
  }
  return `{${Object.keys(object)
    .map((k) => `"${k}":${jsonStringify(object[k])}`)
    .join(",")}}`;
};
```

## Array of Objects to Matrix

https://leetcode.com/problems/array-of-objects-to-matrix/description/

```js
/*
 * @param {Array} arr
 * @return {Array}
 */
const jsonToMatrix = (arr) => {
  let a = [],
    b = [];
  const dfs = (o, k, r) => {
    if (o === null || typeof o !== "object") {
      r[k] = o;
      return;
    }
    for (let i of Object.keys(o)) {
      dfs(o[i], k ? k + "." + i : i, r);
    }
  };

  for (let o of arr) {
    let r = {};
    dfs(o, "", r);
    a.push(r);
    b.push(...Object.keys(r));
  }
  b = [...new Set(b)].sort();
  return [b, ...a.map((r) => b.map((k) => (k in r ? r[k] : "")))];
};
```

## Difference Between Two Objects

https://leetcode.com/problems/differences-between-two-objects/description/

```js
/*
 * @param {Object|Array} obj1
 * @param {Object|Array} obj2
 * @return {Object|Array}
 */
const objDiff = (obj1, obj2) => {
  if (obj1 === obj2) return {};
  if (obj1 === null || obj2 === null) return [obj1, obj2];
  if (typeof obj1 !== "object" || typeof obj2 !== "object") {
    return [obj1, obj2];
  }
  if (Array.isArray(obj1) !== Array.isArray(obj2)) {
    return [obj1, obj2];
  }

  let a = {};
  for (let k in obj1) {
    if (k in obj2) {
      let b = objDiff(obj1[k], obj2[k]);
      if (Array.isArray(b) || Object.keys(b).length > 0) {
        a[k] = b;
      }
    }
  }
  return a;
};
```

## Flatten Deeply Nested Array

https://leetcode.com/problems/flatten-deeply-nested-array/description/

```js
/*
 * @param {Array} arr
 * @param {number} depth
 * @return {Array}
 */
const flat = (arr, n) => {
  let a = arr.map((x) => [x, n]).reverse();
  let b = [];
  while (a.length) {
    const [v, d] = a.pop();
    if (Array.isArray(v) && d > 0) {
      for (let i = v.length - 1; i >= 0; i--) a.push([v[i], d - 1]);
    } else {
      b.push(v);
    }
  }
  return b;
};
```

## Group By

https://leetcode.com/problems/group-by/description/

```js
/*
 * @param {Function} fn
 * @return {Object}
 */
Array.prototype.groupBy = function (fn) {
  let a = {};
  for (let val of this) {
    const b = fn(val);
    a[b] = a[b] || [];
    a[b].push(val);
  }
  return a;
};

/*
 * [1,2,3].groupBy(String) // {"1":[1],"2":[2],"3":[3]}
 */
```

## Check if Object Instance of Class

https://leetcode.com/problems/check-if-object-instance-of-class/description/

```js
/*
 * @param {*} obj
 * @param {*} classFunction
 * @return {boolean}
 */
const checkIfInstanceOf = (obj, fn) => {
  if (obj == null || typeof fn !== "function") return false;
  for (
    let p = Object.getPrototypeOf(Object(obj));
    p;
    p = Object.getPrototypeOf(p)
  )
    if (p === fn.prototype) return true;
  return false;
};

/*
 * checkIfInstanceOf(new Date(), Date); // true
 */
```

## Call Function with Custom Context

https://leetcode.com/problems/call-function-with-custom-context/description/

```js
/*
 * @param {Object} context
 * @param {Array} args
 * @return {null|boolean|number|string|Array|Object}
 */
Function.prototype.callPolyfill = function (context, ...args) {
  const fn = this.bind(context);
  return fn(...args);
};

/*
 * function increment() { this.count++; return this.count; }
 * increment.callPolyfill({count: 1}); // 2
 */
```

## Event Emitter

https://leetcode.com/problems/event-emitter/description/

```js
class EventEmitter {
  constructor() {
    this.map = new Map();
  }
  /*
   * @param {string} eventName
   * @param {Function} callback
   * @return {Object}
   */
  subscribe(eventName, callback) {
    if (!this.map.has(eventName)) this.map.set(eventName, new Set());
    const set = this.map.get(eventName);
    set.add(callback);

    return {
      unsubscribe: () => set.delete(callback),
    };
  }

  /*
   * @param {string} eventName
   * @param {Array} args
   * @return {Array}
   */
  emit(eventName, args = []) {
    return [...(this.map.get(eventName) || [])].map((fn) => fn(...args));
  }
}

/*
 * const emitter = new EventEmitter();
 *
 * // Subscribe to the onClick event with onClickCallback
 * function onClickCallback() { return 99 }
 * const sub = emitter.subscribe('onClick', onClickCallback);
 *
 * emitter.emit('onClick'); // [99]
 * sub.unsubscribe(); // undefined
 * emitter.emit('onClick'); // []
 */
```

## Nested Array Generator

https://leetcode.com/problems/nested-array-generator/description/

```js
/*
 * @param {Array} arr
 * @return {Generator}
 */
const inorderTraversal = function* (arr) {
  for (const x of arr) {
    if (Array.isArray(x)) {
      yield* inorderTraversal(x);
    } else {
      yield x;
    }
  }
};

/*
 * const gen = inorderTraversal([1, [2, 3]]);
 * gen.next().value; // 1
 * gen.next().value; // 2
 * gen.next().value; // 3
 */
```

---

---

---

# Array & Hashing

## Append Characters to String to Make Subsequence

https://neetcode.io/problems/append-characters-to-string-to-make-subsequence/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {string} t
   * @return {number}
   */
  appendCharacters(s, t) {
    let i1 = 0,
      i2 = 0;
    while (i1 < s.length && i2 < t.length) {
      i2 = s[i1] == t[i2] ? i2 + 1 : i2;
      i1++;
    }
    return t.length - i2;
  }
}
```

## Group Anagrams -75 -150

https://neetcode.io/problems/anagram-groups/question

```js
class Solution {
  /*
   * @param {string[]} strs
   * @return {string[][]}
   */
  groupAnagrams(strs) {
    let a = {};
    for (let s of strs) {
      const b = [...s].sort().join("");
      a[b] ??= [];
      a[b].push(s);
    }
    return Object.values(a);
  }
}
```

## Count Vowel Strings in Ranges

https://leetcode.com/problems/count-vowel-strings-in-ranges/description/

```js
/*
 * @param {string[]} words
 * @param {number[][]} queries
 * @return {number[]}
 */
const vowelStrings = (words, queries) => {
  const re = /[aeiou]/;
  let a = [0];
  for (let i of words) {
    const c = re.test(i[0]) && re.test(i.at(-1)) ? 1 : 0;
    a.push(a.at(-1) + c);
  }
  let b = [];
  for (let [l, r] of queries) b.push(a[r + 1] - a[l]);
  return b;
};
```

```js
/*
 * @param {string[]} words
 * @param {number[][]} queries
 * @return {number[]}
 */
const vowelStrings = (words, queries) => {
  const re = /[aeiou]/;
  let a = [0];
  for (let i of words) {
    const c = re.test(i[0]) && re.test(i.at(-1)) ? 1 : 0;
    a.push(a.at(-1) + c);
  }
  return queries.map(([l, r]) => a[r + 1] - a[l]);
};
```

## Average Waiting Time

https://leetcode.com/problems/average-waiting-time/description/

```js
/*
 * @param {number[][]} customers
 * @return {number}
 */
const averageWaitingTime = (customers) => {
  let b = 0,
    c = 0;
  for (let [a, t] of customers) {
    c = c < a ? a + t : c + t;
    b += c - a;
  }
  return b / customers.length;
};
```

## Sort an Array

https://neetcode.io/problems/sort-an-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  sortArray(nums) {
    let a = true;
    while (a) {
      a = false;
      for (let i = 1; i < nums.length; i++) {
        if (nums[i] < nums[i - 1])
          [nums[i - 1], nums[i], a] = [nums[i], nums[i - 1], true];
      }
    }
    return nums;
  }
}
```

## Sort Colors

https://neetcode.io/problems/sort-colors/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {void} Do not return anything, modify nums in-place instead.
   */
  sortColors(nums) {
    let i = 0,
      i1 = 0,
      i2 = nums.length - 1;
    while (i <= i2) {
      if (nums[i] == 0) {
        [nums[i1], nums[i]] = [nums[i], nums[i1]];
        i1++;
        i++;
      } else if (nums[i] == 2) {
        [nums[i2], nums[i]] = [nums[i], nums[i2]];
        i2--;
      } else i++;
    }
    return nums;
  }
}
```

## Custom Sort String

https://neetcode.io/problems/custom-sort-string/question

```js
class Solution {
  /*
   * @param {string} order
   * @param {string} s
   * @return {string}
   */
  customSortString(order, s) {
    let a = {};
    for (let i of s) a[i] = (a[i] ?? "") + i;
    let b = "";
    for (let i of order) if (a[i]) [b, a[i]] = [b + a[i], ""];
    for (let i in a) b += a[i];
    return b;
  }
}
```

```js
class Solution {
  /*
   * @param {string} order
   * @param {string} s
   * @return {string}
   */
  customSortString(order, s) {
    const a = {};
    for (let i of s) a[i] = (a[i] ?? 0) + 1;
    let b = "";
    for (let i of order) {
      while (a[i] > 0) {
        b += i;
        a[i]--;
      }
    }
    for (let i in a) {
      while (a[i] > 0) {
        b += i;
        a[i]--;
      }
    }
    return b;
  }
}
```

## Top K Frequent Elements -75 -150

https://neetcode.io/problems/top-k-elements-in-list/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number[]}
   */
  topKFrequent(nums, k) {
    let a = {};
    for (let i of nums) a[i] = (a[i] ?? 0) + 1;
    return Object.entries(a)
      .sort((x1, x2) => x2[1] - x1[1])
      .slice(0, k)
      .map((x) => +x[0]);
  }
}
```

## Encode and Decode Strings -75 -150

https://neetcode.io/problems/string-encode-and-decode/question

```js
class Solution {
  /*
   * @param {string[]} strs
   * @returns {string}
   */
  encode(strs) {
    let a = "";
    for (let i of strs) a += i.length + "!" + i;
    return a;
  }

  /*
   * @param {string} str
   * @returns {string[]}
   */
  decode(str) {
    let a = [];
    while (str.length > 0) {
      const b = str.indexOf("!");
      const c = +str.slice(0, b);
      str = str.slice(b + 1);
      a.push(str.slice(0, c));
      str = str.slice(c);
    }
    return a;
  }
}
```

## Range Sum Query 2D Immutable

https://neetcode.io/problems/range-sum-query-2d-immutable/question

```js
class NumMatrix {
  /*
   * @param {number[][]} matrix
   */
  constructor(matrix) {
    this.matrix = matrix;
  }

  /*
   * @param {number} row1
   * @param {number} col1
   * @param {number} row2
   * @param {number} col2
   * @return {number}
   */
  sumRegion(row1, col1, row2, col2) {
    let a = 0;
    for (let i = row1; i <= row2; i++) {
      for (let j = col1; j <= col2; j++) a += this.matrix[i][j];
    }
    return a;
  }
}

/*
 * Your NumMatrix object will be instantiated and called as such:
 * var obj = new NumMatrix(matrix)
 * var param_1 = obj.sumRegion(row1,col1,row2,col2)
 */
```

## Analyze User Website Visit Pattern

https://neetcode.io/problems/analyze-user-website-visit-pattern/question

```js
class Solution {
  /*
   * @param {string[]} username
   * @param {number[]} timestamp
   * @param {string[]} website
   * @return {string[]}
   */
  mostVisitedPattern(username, timestamp, website) {
    const n = username.length;
    let arr = [];
    for (let i = 0; i < n; i++)
      arr.push([timestamp[i], username[i], website[i]]);
    arr.sort((x1, x2) => {
      if (x1[1] == x2[1]) return x1[0] - x2[0];
      return x1[1] < x2[1] ? -1 : 1;
    });

    let a = {},
      i = 0;
    while (i < n) {
      let j = i;
      let b = [];
      while (j < n && arr[j][1] === arr[i][1]) {
        b.push(arr[j][2]);
        j++;
      }

      let c = new Set();
      let d = b.length;

      for (let x = 0; x < d; x++) {
        for (let y = x + 1; y < d; y++) {
          for (let z = y + 1; z < d; z++) {
            const k = b[x] + "!" + b[y] + "!" + b[z];
            if (!c.has(k)) {
              c.add(k);
              a[k] = (a[k] || 0) + 1;
            }
          }
        }
      }
      i = j;
    }
    let e = null,
      f = 0;
    for (let k in a) {
      if (a[k] > f || (a[k] == f && k < e)) {
        e = k;
        f = a[k];
      }
    }
    return e.split("!");
  }
}
```

## Products of Array Except Self -75 -150

https://neetcode.io/problems/products-of-array-discluding-self/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  productExceptSelf(nums) {
    const n = nums.length;
    let a = [];
    let b = 1;
    for (let i = 0; i < n; i++) [a[i], b] = [b, b * nums[i]];
    b = 1;
    for (let i = n - 1; i >= 0; i--) [a[i], b] = [a[i] * b, b * nums[i]];
    return a;
  }
}
```

## Minimum Number of Operations to Move All Balls to Each Box

https://leetcode.com/problems/minimum-number-of-operations-to-move-all-balls-to-each-box/description/

```js
/*
 * @param {string} boxes
 * @return {number[]}
 */
const minOperations = (boxes) => {
  const n = boxes.length;
  let a = [];
  for (let i = 0; i < n; i++) {
    let b = 0;
    for (let j = 0; j < n; j++) {
      if (boxes[j] == "0") continue;
      b += Math.abs(i - j);
    }
    a.push(b);
  }
  return a;
};
```

```js
/*
 * @param {string} boxes
 * @return {number[]}
 */
const minOperations = (boxes) => {
  const n = boxes.length;
  let a = Array(n).fill(0);
  let b = 0,
    c = 0;
  for (let i = 0; i < n; i++) {
    a[i] += c;
    b += boxes[i] == "1";
    c += b;
  }
  ((b = 0), (c = 0));
  for (let i = n - 1; i >= 0; i--) {
    a[i] += c;
    b += boxes[i] == "1";
    c += b;
  }
  return a;
};
```

## Valid Sudoku -150

https://neetcode.io/problems/valid-sudoku/question

```js
class Solution {
  /*
   * @param {character[][]} board
   * @return {boolean}
   */
  isValidSudoku(board) {
    const row = Array(9)
      .fill()
      .map((x) => []);
    const col = Array(9)
      .fill()
      .map((x) => []);
    const box = Array(9)
      .fill()
      .map((x) => []);

    for (let r = 0; r < 9; r++) {
      for (let c = 0; c < 9; c++) {
        const v = board[r][c];
        if (v == ".") continue;
        const b = Math.floor(r / 3) * 3 + Math.floor(c / 3);
        if (row[r].includes(v) || col[c].includes(v) || box[b].includes(v))
          return false;

        row[r].push(v);
        col[c].push(v);
        box[b].push(v);
      }
    }
    return true;
  }
}
```

```js
class Solution {
  /*
   * @param {character[][]} board
   * @return {boolean}
   */
  isValidSudoku(board) {
    const row = Array(9)
      .fill()
      .map((x) => []);
    const col = Array(9)
      .fill()
      .map((x) => []);
    const box = Array(9)
      .fill()
      .map((x) => []);

    for (let r = 0; r < 9; r++) {
      for (let c = 0; c < 9; c++) {
        const v = board[r][c];
        if (v == ".") continue;
        const b = Math.floor(r / 3) * 3 + Math.floor(c / 3);
        if (row[r].includes(v) || col[c].includes(v) || box[b].includes(v))
          return false;

        row[r].push(v);
        col[c].push(v);
        box[b].push(v);
      }
    }
    return true;
  }
}
```

```js
class Solution {
  /*
   * @param {character[][]} board
   * @return {boolean}
   */
  isValidSudoku(board) {
    const row = Array(9)
      .fill()
      .map((x) => Array(10).fill(false));
    const col = Array(9)
      .fill()
      .map((x) => Array(10).fill(false));
    const box = Array(9)
      .fill()
      .map((x) => Array(10).fill(false));

    for (let r = 0; r < 9; r++) {
      for (let c = 0; c < 9; c++) {
        const v = board[r][c];
        if (v == ".") continue;
        const i = +v;
        const b = Math.floor(r / 3) * 3 + Math.floor(c / 3);
        if (row[r][i] || col[c][i] || box[b][i]) return false;

        row[r][i] = true;
        col[c][i] = true;
        box[b][i] = true;
      }
    }
    return true;
  }
}
```

```js
class Solution {
  /*
   * @param {character[][]} board
   * @return {boolean}
   */
  isValidSudoku(board) {
    const row = Array(9).fill(0);
    const col = Array(9).fill(0);
    const box = Array(9).fill(0);

    for (let r = 0; r < 9; r++) {
      for (let c = 0; c < 9; c++) {
        const v = board[r][c];
        if (v == ".") continue;
        const i = +v;
        const bit = 1 << i;
        const b = Math.floor(r / 3) * 3 + Math.floor(c / 3);
        if (row[r] & bit || col[c] & bit || box[b] & bit) return false;

        row[r] |= bit;
        col[c] |= bit;
        box[b] |= bit;
      }
    }
    return true;
  }
}
```

## Longest Consecutive Sequence -75 -150

https://neetcode.io/problems/longest-consecutive-sequence/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  longestConsecutive(nums) {
    if (nums.length == 0) return 0;
    let a = 1,
      b;
    for (let i of nums) {
      b = 1;
      while (nums.includes(++i)) b++;
      a = Math.max(b, a);
    }
    return a;
  }
}
```

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  longestConsecutive(nums) {
    let a = new Set(nums),
      b = 0;
    for (let i of a) {
      if (a.has(i - 1)) continue;
      let c = i,
        d = 1;
      while (a.has(++c)) d++;
      b = Math.max(b, d);
    }
    return b;
  }
}
```

## Encode and Decode TinyURL

https://leetcode.com/problems/encode-and-decode-tinyurl/description/

```js
const ids = new Map();
let id = 0;

/*
 * Encodes a URL to a shortened URL.
 *
 * @param {string} longUrl
 * @return {string}
 */

const encode = (longUrl) => {
  id++;
  ids.set(id.toString(), longUrl);
  return "http://tinyurl.com/" + id;
};

/*
 * Decodes a shortened URL to its original URL.
 *
 * @param {string} shortUrl
 * @return {string}
 */
const decode = (shortUrl) => {
  const id = shortUrl.split("/").pop();
  return ids.get(id);
};

/*
 * Your functions will be called as such:
 * decode(encode(url));
 */
```

## Brick Wall

https://leetcode.com/problems/brick-wall/description/

```js
/*
 * @param {number[][]} wall
 * @return {number}
 */
const leastBricks = (wall) => {
  let a = [];
  for (let arr of wall) {
    let b = 0;
    for (let i of arr.slice(0, -1)) {
      b += i;
      a.push(b);
    }
  }
  let c = {},
    d = 0;
  for (let i of a) {
    c[i] = (c[i] ?? 0) + 1;
    d = c[i] > d ? c[i] : d;
  }
  return wall.length - d;
};
```

```js
/*
 * @param {number[][]} wall
 * @return {number}
 */
const leastBricks = (wall) => {
  let a = {},
    b = 0;
  for (let arr of wall) {
    let c = 0;
    for (let i = 0; i < arr.length - 1; i++) {
      c += arr[i];
      a[c] = (a[c] ?? 0) + 1;
      b = a[c] > b ? a[c] : b;
    }
  }
  return wall.length - b;
};
```

## Best Time to Buy and Sell Stock II

https://neetcode.io/problems/best-time-to-buy-and-sell-stock-ii/question

```js
class Solution {
  /*
   * @param {number[]} prices
   * @return {number}
   */
  maxProfit(prices) {
    let a = 0;
    for (let i = 1; i < prices.length; i++) {
      a += prices[i] > prices[i - 1] ? prices[i] - prices[i - 1] : 0;
    }
    return a;
  }
}
```

## Majority Element II

https://neetcode.io/problems/majority-element-ii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  majorityElement(nums) {
    let a1,
      a2,
      b1 = 0,
      b2 = 0;
    for (let i of nums) {
      if (i == a1) b1++;
      else if (i == a2) b2++;
      else if (b1 == 0) [a1, b1] = [i, 1];
      else if (b2 == 0) [a2, b2] = [i, 1];
      else [b1, b2] = [b1 - 1, b2 - 1];
    }
    ((b1 = 0), (b2 = 0));
    for (let i of nums) {
      if (i == a1) b1++;
      else if (i == a2) b2++;
    }
    let c = [];
    if (b1 > nums.length / 3) c.push(a1);
    if (b2 > nums.length / 3) c.push(a2);
    return c;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  majorityElement(nums) {
    let a = [];
    for (let i of nums) a[i] = (a[i] ?? 0) + 1;
    let b = [];
    for (let i in a) {
      if (a[i] > nums.length / 3) b.push(i);
    }
    return b;
  }
}
```

## Minimum Index of a Valid Split

https://leetcode.com/problems/minimum-index-of-a-valid-split/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const minimumIndex = (nums) => {
  let a,
    b = 0;
  for (let i of nums) {
    if (i == a) b++;
    else if (b == 0) [a, b] = [i, 1];
    else b--;
  }
  b = 0;
  for (let i of nums) b += i == a ? 1 : 0;
  let c = 0;
  for (let i = 0; i < nums.length - 1; i++) {
    if (nums[i] == a) c++;
    if (c * 2 > i + 1 && (b - c) * 2 > nums.length - i - 1) return i;
  }
  return -1;
};
```

## Subarray Sum Equals K

https://neetcode.io/problems/subarray-sum-equals-k/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  subarraySum(nums, k) {
    let a = 0;
    for (let l = 0; l < nums.length; l++) {
      let b = 0;
      for (let r = l; r < nums.length; r++) {
        b += nums[r];
        if (b == k) a++;
      }
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  subarraySum(nums, k) {
    let a = { 0: 1 },
      b = 0,
      c = 0;
    for (let i of nums) {
      b += i;
      c += a[b - k] ?? 0;
      a[b] = (a[b] ?? 0) + 1;
    }
    return c;
  }
}
```

## Subarray Sums Divisible by K

https://leetcode.com/problems/subarray-sums-divisible-by-k/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const subarraysDivByK = (nums, k) => {
  let a = { 0: 1 },
    b = 0,
    c = 0;
  for (let i of nums) {
    b += i;
    const d = ((b % k) + k) % k;
    c += a[d] ?? 0;
    a[d] = (a[d] ?? 0) + 1;
  }
  return c;
};
```

## Make Sum Divisible by P

https://leetcode.com/problems/make-sum-divisible-by-p/description/

```js
/
 * @param {number[]} nums
 * @param {number} p
 * @return {number}
 */
const minSubarray = (nums, p) => {
  const n = nums.length;
  const e = nums.reduce((a, x) => a + x, 0) % p;
  if (e == 0) return 0;
  let a = { 0: -1 },
    b = 0,
    c = n;
  for (let i = 0; i < n; i++) {
    b = (b + nums[i]) % p;
    const d = (b - e + p) % p;
    if (d in a) c = i - a[d] < c ? i - a[d] : c;
    a[b] = i;
  }
  return c == n ? -1 : c;
};
```

## Unique Length-3 Palindromic Subsequences

https://leetcode.com/problems/unique-length-3-palindromic-subsequences/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const countPalindromicSubsequence = (s) => {
  let a = {};
  for (let i = 0; i < s.length; i++) {
    if (!a[s[i]]) a[s[i]] = [];
    a[s[i]].push(i);
  }
  let b = 0;
  for (let k in a) {
    let arr = a[k];
    if (arr.length < 2) continue;
    let l = arr[0];
    let r = arr.at(-1);
    b += new Set(s.slice(l + 1, r)).size;
  }
  return b;
};
```

```js
/
 * @param {string} s
 * @return {number}
 */
const countPalindromicSubsequence = (s) => {
  const n = s.length;
  let l = new Array(26).fill(0);
  let r = new Array(26).fill(0);
  let a = Array.from({ length: 26 }, () => new Array(26).fill(0));

  for (let c of s) r[c.charCodeAt(0) - 97]++;
  let b = 0;
  for (let i = 0; i < n; i++) {
    let m = s.charCodeAt(i) - 97;
    r[m]--;
    for (let x = 0; x < 26; x++) {
      if (l[x] && r[x] && !a[x][m]) [a[x][m], b] = [1, b + 1];
    }
    l[m]++;
  }
  return b;
};
```

## Number of Sub-arrays With Odd Sum

https://leetcode.com/problems/number-of-sub-arrays-with-odd-sum/description/

```js
/
 * @param {number[]} arr
 * @return {number}
 */
const numOfSubarrays = (arr) => {
  let a = 0,
    b = 0,
    c = 1,
    d = 0;
  for (let i of arr) {
    b += i;
    if (b % 2 == 0) [a, c] = [a + d, c + 1];
    else [a, d] = [a + c, d + 1];
    a %= 1e9 + 7;
  }
  return a;
};
```

## Minimum Number of Swaps to Make the String Balanced

https://leetcode.com/problems/minimum-number-of-swaps-to-make-the-string-balanced/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minSwaps = (s) => {
  let a = 0,
    b = 0;
  for (let i of s) {
    if (i == "[") a++;
    else {
      if (a > 0) a--;
      else [a, b] = [a + 1, b + 1];
    }
  }
  return b;
};
```

## Number of Pairs of Interchangeable Rectangles

https://leetcode.com/problems/number-of-pairs-of-interchangeable-rectangles/description/

```js
/
 * @param {number[][]} rectangles
 * @return {number}
 */
const interchangeableRectangles = (rectangles) => {
  let a = [];
  for (let [w, h] of rectangles) a[w / h] = (a[w / h] ?? 0) + 1;
  let b = 0;
  for (let i in a) {
    if (a[i] == 1) continue;
    b += (a[i] * (a[i] - 1)) / 2;
  }
  return b;
};
```

```js
/
 * @param {number[][]} rectangles
 * @return {number}
 */
const interchangeableRectangles = (rectangles) => {
  const a = {};
  let b = 0;
  for (let [w, h] of rectangles) {
    const c = a[w / h] ?? 0;
    [b, a[w / h]] = [b + c, c + 1];
  }
  return b;
};
```

## Maximum Product of the Length of Two Palindromic Subsequences

https://leetcode.com/problems/maximum-product-of-the-length-of-two-palindromic-subsequences/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const maxProduct = (s) => {
  let c = 0;
  const isPal = (str) => {
    let l = 0,
      r = str.length - 1;
    while (l < r) if (str[l++] !== str[r--]) return false;
    return true;
  };
  const dfs = (i, a, b) => {
    if (i === s.length) {
      if (isPal(a) && isPal(b)) c = Math.max(c, a.length * b.length);
      return;
    }
    dfs(i + 1, a + s[i], b);
    dfs(i + 1, a, b + s[i]);
    dfs(i + 1, a, b);
  };

  dfs(0, "", "");
  return c;
};
```

## Grid Game

https://leetcode.com/problems/grid-game/description/

```js
/
 * @param {number[][]} grid
 * @return {number}
 */
const gridGame = (grid) => {
  const n = grid[0].length;
  let a = grid[0].reduce((a, x) => a + x, 0),
    b = 0,
    c = Infinity;
  for (let i = 0; i < n; i++) {
    a -= grid[0][i];
    c = Math.min(c, Math.max(a, b));
    b += grid[1][i];
  }
  return c;
};
```

## Find All Anaglams in a String

https://leetcode.com/problems/find-all-anagrams-in-a-string/description/

```js
/
 * @param {string} s
 * @param {string} p
 * @return {number[]}
 */
const findAnagrams = (s, p) => {
  const a = [];
  const b = Array(26).fill(0);
  const c = Array(26).fill(0);

  for (let i of p) b[i.charCodeAt(0) - 97]++;
  let l = 0;
  for (let r = 0; r < s.length; r++) {
    c[s[r].charCodeAt(0) - 97]++;
    if (r - l + 1 > p.length) {
      c[s[l].charCodeAt(0) - 97]--;
      l++;
    }
    if (r - l + 1 == p.length) {
      let d = true;
      for (let i = 0; i < 26; i++) {
        if (c[i] != b[i]) {
          d = false;
          break;
        }
      }
      if (d) a.push(l);
    }
  }
  return a;
};
```

## Wiggle Sort

https://neetcode.io/problems/wiggle-sort/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {void} Do not return anything, modify nums in-place instead.
   */
  wiggleSort(nums) {
    nums.sort((x1, x2) => x1 - x2);
    for (let i = 1; i < nums.length - 1; i += 2) {
      [nums[i], nums[i + 1]] = [nums[i + 1], nums[i]];
    }
    return nums;
  }
}
```

## Largest Number

https://neetcode.io/problems/largest-number/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {string}
   */
  largestNumber(nums) {
    return (
      nums
        .map(String)
        .sort((x1, x2) => (x2 + x1 > x1 + x2 ? 1 : x2 + x1 < x1 + x2 ? -1 : 0))
        .join("")
        .replace(/^0+/, "") || "0"
    );
  }
}
```

## Continuous Subarray Sum

https://neetcode.io/problems/continuous-subarray-sum/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {boolean}
   */
  checkSubarraySum(nums, k) {
    for (let i = 0; i < nums.length - 1; i++) {
      let a = nums[i];
      for (let j = i + 1; j < nums.length; j++) {
        a += nums[j];
        if (a % k == 0) return true;
      }
    }
    return false;
  }
}
```

## Push Dominoes

https://leetcode.com/problems/push-dominoes/description/

```js
/
 * @param {string} dominoes
 * @return {string}
 */
const pushDominoes = (dominoes) => {
  let a = [...("L" + dominoes + "R")],
    i1 = 0;
  for (let i = 1; i < a.length; i++) {
    if (a[i] == ".") continue;
    else if (a[i] == "R") {
      if (a[i1] == "R") while (i1 < i) a[i1++] = "R";
    } else if (a[i1] == "L") while (i1 < i) a[i1++] = "L";
    else {
      let i2 = i;
      while (i1 < i2) [a[i1++], a[i2--]] = ["R", "L"];
    }
    i1 = i;
  }
  return a.slice(1, -1).join("");
};
```

```js
/
 * @param {string} dominoes
 * @return {string}
 */
const pushDominoes = (dominoes) => {
  let a = [...("L" + dominoes + "R")];
  let i = 0;
  for (let j = 1; j < a.length; j++) {
    if (a[j] == ".") continue;
    if (j - i > 1) {
      if (a[i] == a[j]) {
        for (let k = i + 1; k < j; k++) a[k] = a[i];
      } else if (a[i] == "R" && a[j] == "L") {
        let l = i + 1,
          r = j - 1;
        while (l < r) [a[l++], a[r--]] = ["R", "L"];
      }
    }
    i = j;
  }
  return a.slice(1, -1).join("");
};
```

## Repeated DNA Sequences

https://leetcode.com/problems/repeated-dna-sequences/description/

```js
/
 * @param {string} s
 * @return {string[]}
 */
const findRepeatedDnaSequences = (s) => {
  let a = {},
    b = new Set();
  for (let i = 0; i <= s.length - 10; i++) {
    const c = s.slice(i, i + 10);
    if (a[c]) b.add(c);
    else a[c] = true;
  }
  return [...b];
};
```

## Insert Delete Get Random O(1)

https://neetcode.io/problems/insert-delete-getrandom-o1/question

```js
class RandomizedSet {
  constructor() {
    this.vals = new Set();
  }

  /*
   * @param {number} val
   * @return {boolean}
   */
  insert(val) {
    const a = this.vals.has(val);
    this.vals.add(val);
    return a;
  }

  /*
   * @param {number} val
   * @return {boolean}
   */
  remove(val) {
    const a = this.vals.has(val);
    this.vals.delete(val);
  }

  /*
   * @return {number}
   */
  getRandom() {
    const a = [...this.vals];
    return a[(Math.random() * a.length) | 0];
  }
}

/*
 * Your RandomizedSet object will be instantiated and called as such:
 * var obj = new RandomizedSet()
 * var param_1 = obj.insert(val)
 * var param_2 = obj.remove(val)
 * var param_3 = obj.getRandom()
 */
```

## Check if a String Contains All binary Codes of Size K

https://leetcode.com/problems/check-if-a-string-contains-all-binary-codes-of-size-k/description/

```js
/
 * @param {string} s
 * @param {number} k
 * @return {boolean}
 */
const hasAllCodes = (s, k) => {
  let a = Array(2**k).fill(false);
  for (let i = 0; i <= s.length - k; i++)
    a[parseInt(s.slice(i, i + k), 2)] = true;
  return !a.includes(false);
};
```

## Non Decreasing Array

https://leetcode.com/problems/non-decreasing-array/description/

```js
/
 * @param {number[]} nums
 * @return {boolean}
 */
const checkPossibility = (nums) => {
  let a = false;
  for (let i = 1; i < nums.length; i++) {
    if (nums[i - 1] > nums[i]) {
      if (a) return false;
      a = true;
      if (i < 2 || nums[i - 2] <= nums[i]) nums[i - 1] = nums[i];
      else nums[i] = nums[i - 1];
    }
  }
  return true;
};
```

```js
/
 * @param {number[]} nums
 * @return {boolean}
 */
const checkPossibility = (nums) => {
  let a1 = -Infinity,
    a2 = nums[0];
  let b = false;
  for (let i of nums.slice(1)) {
    if (i < a2) {
      if (b) return false;
      b = true;
      if (i >= a1) a2 = i;
    } else [a1, a2] = [a2, i];
  }
  return true;
};
```

## Number of Ways to Split Array

https://leetcode.com/problems/number-of-ways-to-split-array/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const waysToSplitArray = (nums) => {
  const a = nums.reduce((a, x) => a + x, 0);
  let b = 0,
    c = 0;
  for (let i of nums.slice(0, -1)) {
    b += i;
    if (b >= a - b) c++;
  }
  return c;
};
```

## Shifting Letters II

https://leetcode.com/problems/shifting-letters-ii/description/

```js
/
 * @param {string} s
 * @param {number[][]} shifts
 * @return {string}
 */
const shiftingLetters = (s, shifts) => {
  let a = [];
  for (let i = 0; i < s.length; i++) a.push(s.charCodeAt(i) - 97);
  for (let [l, r, d] of shifts) {
    for (let i = l; i <= r; i++) {
      a[i] += d * 2 - 1;
      a[i] += a[i] < 0 ? 26 : 0;
    }
  }
  for (let i = 0; i < a.length; i++)
    a[i] = String.fromCharCode((a[i] % 26) + 97);
  return a.join("");
};
```

```js
/
 * @param {string} s
 * @param {number[][]} shifts
 * @return {string}
 */
const shiftingLetters = (s, shifts) => {
  let a = Array(s.length + 1).fill(0);
  for (let [l, r, d] of shifts) {
    const b = d ? 1 : -1;
    ((a[l] += b), (a[r + 1] -= b));
  }
  let b = 0,
    c = [];
  for (let i = 0; i < s.length; i++) {
    b += a[i];
    let d = s.charCodeAt(i) - 97;
    d = (d + b) % 26;
    d += d < 0 ? 26 : 0;
    c.push(String.fromCharCode(d + 97));
  }
  return c.join("");
};
```

## Number of Zero Filled Subarrays

https://leetcode.com/problems/number-of-zero-filled-subarrays/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const zeroFilledSubarray = (nums) => {
  let a = 0,
    b = 0;
  for (let i of nums) {
    b = i == 0 ? b + 1 : 0;
    a += b;
  }
  return a;
};
```

## Word Subsets

https://leetcode.com/problems/word-subsets/description/

```js
/
 * @param {string[]} words1
 * @param {string[]} words2
 * @return {string[]}
 */
const wordSubsets = (words1, words2) => {
  let a = [],
    b = [];
  for (let i = 0; i < words2.length; i++) {
    b[i] = {};
    for (let c of words2[i]) b[i][c] = (b[i][c] ?? 0) + 1;
  }
  for (let s of words1) {
    let e = false;
    let d = {};
    for (let c of s) d[c] = (d[c] ?? 0) + 1;
    for (let o of b) {
      for (let i in o) {
        if ((d[i] ?? 0) < o[i]) {
          e = true;
          break;
        }
      }
      if (e) break;
    }
    if (!e) a.push(s);
  }
  return a;
};
```

```js
/
 * @param {string[]} words1
 * @param {string[]} words2
 * @return {string[]}
 */
const wordSubsets = (words1, words2) => {
  let a = [],
    b = {};
  for (let s of words2) {
    let c = {};
    for (let i of s) c[i] = (c[i] ?? 0) + 1;
    for (let i in c) b[i] = Math.max(b[i] ?? 0, c[i]);
  }
  for (let s of words1) {
    let e = true;
    let c = {};
    for (let i of s) c[i] = (c[i] ?? 0) + 1;
    for (let i in b) {
      if ((c[i] ?? 0) < b[i]) {
        e = false;
        break;
      }
    }
    if (e) a.push(s);
  }
  return a;
};
```

```js
/
 * @param {string[]} words1
 * @param {string[]} words2
 * @return {string[]}
 */
const wordSubsets = (words1, words2) => {
  let a = [];
  let b = Array(26).fill(0);
  for (let s of words2) {
    let c = Array(26).fill(0);
    for (let i of s) c[i.charCodeAt(0) - 97]++;
    for (let i = 0; i < 26; i++) b[i] = Math.max(b[i], c[i]);
  }

  for (let s of words1) {
    let c = Array(26).fill(0);
    for (let i of s) c[i.charCodeAt(0) - 97]++;

    let e = true;
    for (let i = 0; i < 26; i++) {
      if (c[i] < b[i]) {
        e = false;
        break;
      }
    }
    if (e) a.push(s);
  }
  return a;
};
```

## Optimal Partition of String

https://leetcode.com/problems/optimal-partition-of-string/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const partitionString = (s) => {
  let a = 1,
    c = {};
  for (let i = 0; i < s.length; i++) {
    if (c[s[i]]) [a, c] = [a + 1, {}];
    c[s[i]] = true;
  }
  return a;
};
```

```js
/
 * @param {string} s
 * @return {number}
 */
const partitionString = (s) => {
  let a = 1;
  let b = Array(26).fill(0);
  for (const c of s) {
    const i = c.charCodeAt(0) - 97;
    if (b[i] == a) a++;
    b[i] = a;
  }
  return a;
};
```

## Design Underground System

https://leetcode.com/problems/design-underground-system/description/

```js
const UndergroundSystem = function () {
  this.checkin = new Map();
  this.routes = new Map();
};

/
 * @param {number} id
 * @param {string} stationName
 * @param {number} t
 * @return {void}
 */
UndergroundSystem.prototype.checkIn = function (id, stationName, t) {
  this.checkin.set(id, [stationName, t]);
};

/
 * @param {number} id
 * @param {string} stationName
 * @param {number} t
 * @return {void}
 */
UndergroundSystem.prototype.checkOut = function (id, stationName, t) {
  const [startStation, startTime] = this.checkin.get(id);

  const key = startStation + "-" + stationName;

  const time = t - startTime;

  if (!this.routes.has(key)) {
    this.routes.set(key, [0, 0]);
  }

  const [total, count] = this.routes.get(key);

  this.routes.set(key, [total + time, count + 1]);

  this.checkin.delete(id);
};

/
 * @param {string} startStation
 * @param {string} endStation
 * @return {number}
 */
UndergroundSystem.prototype.getAverageTime = function (
  startStation,
  endStation,
) {
  const [total, count] = this.routes.get(startStation + "-" + endStation);

  return total / count;
};

/
 * Your UndergroundSystem object will be instantiated and called as such:
 * var obj = new UndergroundSystem()
 * obj.checkIn(id,stationName,t)
 * obj.checkOut(id,stationName,t)
 * var param_3 = obj.getAverageTime(startStation,endStation)
 */
```

## Minimum Penalty for a Shop

https://leetcode.com/problems/minimum-penalty-for-a-shop/description/

```js
/
 * @param {string} customers
 * @return {number}
 */
const bestClosingTime = (customers) => {
  let a = -1,
    b = 0,
    c = 0;
  for (let i = 0; i < customers.length; i++) {
    c = customers[i] == "Y" ? c - 1 : c + 1;
    [a, b] = c < b ? [i, c] : [a, b];
  }
  return a + 1;
};
```

## Champagne Tower

https://leetcode.com/problems/champagne-tower/description/

```js
/
 * @param {number} poured
 * @param {number} query_row
 * @param {number} query_glass
 * @return {number}
 */
const champagneTower = (poured, query_row, query_glass) => {
  let dp = [];
  for (let i = 0; i <= query_row + 1; i++) dp[i] = Array(i + 1).fill(0);
  dp[0][0] = poured;
  for (let i = 0; i <= query_row; i++) {
    for (let j = 0; j <= i; j++) {
      const a = dp[i][j] - 1;
      if (a > 0) {
        dp[i + 1][j] += a / 2;
        dp[i + 1][j + 1] += a / 2;
      }
    }
  }
  return Math.min(1, dp[query_row][query_glass]);
};
```

## Sum of Absolute Differences in a Sorted Array

https://leetcode.com/problems/sum-of-absolute-differences-in-a-sorted-array/description/

```js
/
 * @param {number[]} nums
 * @return {number[]}
 */
const getSumAbsoluteDifferences = (nums) => {
  const n = nums.length;
  let a = [0];
  for (let i = 0; i < n; i++) a[i + 1] = a[i] + nums[i];
  let b = [];
  for (let i = 0; i < n; i++) {
    const l = nums[i] * i - a[i];
    const r = a[n] - a[i + 1] - nums[i] * (n - i - 1);
    b.push(l + r);
  }
  return b;
};
```

```js
/
 * @param {number[]} nums
 * @return {number[]}
 */
const getSumAbsoluteDifferences = (nums) => {
  const n = nums.length;
  const ans = Array(n);
  let total = 0;
  for (let i = 0; i < n; i++) total += nums[i];

  let leftSum = 0;
  for (let i = 0; i < n; i++) {
    const x = nums[i];
    const l = x * i - leftSum;
    const r = total - leftSum - x - x * (n - i - 1);
    ans[i] = l + r;
    leftSum += x;
  }
  return ans;
};
```

## Design a Food Rating System

https://leetcode.com/problems/design-a-food-rating-system/description/

```js
/
 * @param {string[]} foods
 * @param {string[]} cuisines
 * @param {number[]} ratings
 */
const FoodRatings = function (foods, cuisines, ratings) {
  ((this.cuisine = {}), (this.food = {}));
  for (let i = 0; i < foods.length; i++) {
    (this.cuisine[cuisines[i]] ??= []).push(foods[i]);
    this.food[foods[i]] = { rating: ratings[i], cuisine: cuisines[i] };
  }
};

/
 * @param {string} food
 * @param {number} newRating
 * @return {void}
 */
FoodRatings.prototype.changeRating = function (food, newRating) {
  this.food[food].rating = newRating;
};

/
 * @param {string} cuisine
 * @return {string}
 */
FoodRatings.prototype.highestRated = function (cuisine) {
  let a = "",
    b = -1;
  for (let i of this.cuisine[cuisine]) {
    const c = this.food[i].rating;
    if (c > b || (c == b && i < a)) [a, b] = [i, c];
  }
  return a;
};

/
 * Your FoodRatings object will be instantiated and called as such:
 * var obj = new FoodRatings(foods, cuisines, ratings)
 * obj.changeRating(food,newRating)
 * var param_2 = obj.highestRated(cuisine)
 */
```

```js
class MyHeap {
  constructor(fn1) {
    this.data = [];
    this.fn1 = fn1;
  }
  push(value) {
    const a = this.data;
    a.push(value);
    let i = a.length - 1;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.fn1(a[p], a[i])) break;
      [a[p], a[i]] = [a[i], a[p]];
      i = p;
    }
  }
  pop() {
    const a = this.data;
    if (a.length === 1) return a.pop();
    const top = a[0];
    a[0] = a.pop();
    let i = 0;
    while (true) {
      let l = i * 2 + 1;
      let r = i * 2 + 2;
      let best = i;
      if (l < a.length && !this.fn1(a[best], a[l])) {
        best = l;
      }
      if (r < a.length && !this.fn1(a[best], a[r])) {
        best = r;
      }
      if (best === i) break;
      [a[i], a[best]] = [a[best], a[i]];
      i = best;
    }
    return top;
  }
  top() {
    return this.data[0];
  }
}

/
 * @param {string[]} foods
 * @param {string[]} cuisines
 * @param {number[]} ratings
 */
const FoodRatings = function (foods, cuisines, ratings) {
  this.food = {};
  this.heap = {};
  for (let i = 0; i < foods.length; i++) {
    const food = foods[i];
    const cuisine = cuisines[i];
    const rating = ratings[i];
    this.food[food] = {
      cuisine,
      rating,
    };
    this.heap[cuisine] ??= new MyHeap((a, b) => {
      if (a.rating !== b.rating) {
        return a.rating > b.rating;
      }
      return a.food < b.food;
    });
    this.heap[cuisine].push({
      food,
      rating,
    });
  }
};

/
 * @param {string} food
 * @param {number} newRating
 * @return {void}
 */
FoodRatings.prototype.changeRating = function (food, newRating) {
  const cuisine = this.food[food].cuisine;
  this.food[food].rating = newRating;
  this.heap[cuisine].push({
    food,
    rating: newRating,
  });
};

/
 * @param {string} cuisine
 * @return {string}
 */
FoodRatings.prototype.highestRated = function (cuisine) {
  const heap = this.heap[cuisine];
  while (true) {
    const top = heap.top();
    if (this.food[top.food].rating === top.rating) {
      return top.food;
    }
    heap.pop();
  }
};
```

## Convert an Array Into a 2D Array With Conditions

https://leetcode.com/problems/convert-an-array-into-a-2d-array-with-conditions/description/

```js
/
 * @param {number[]} nums
 * @return {number[][]}
 */
const findMatrix = (nums) => {
  let a = {};
  for (let i of nums) a[i] = (a[i] ?? 0) + 1;
  let b = [],
    c = true;
  while (c) {
    c = false;
    let d = [];
    for (let i in a) {
      if (!a[i]) continue;
      a[i]--;
      d.push(+i);
      c = true;
    }
    if (c) b.push(d);
  }
  return b;
};
```

## Minimum Number of Operations to Make Array Empty

https://neetcode.io/problems/minimum-number-of-operations-to-make-array-empty/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  minOperations(nums) {
    let a = {};
    for (let i of nums) a[i] = (a[i] ?? 0) + 1;
    const b = Object.values(a);
    if (b.includes(1)) return -1;
    let c = 0;
    for (let i of b) c += i % 3 == 0 ? i / 3 : ((i / 3) | 0) + 1;
    return c;
  }
}
```

## Divide Array Into Arrays With Max Difference

https://leetcode.com/problems/divide-array-into-arrays-with-max-difference/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number[][]}
 */
const divideArray = (nums, k) => {
  nums.sort((x1, x2) => x1 - x2);
  let a = [],
    i = 0;
  for (let i = 0; i < nums.length; i += 3) {
    if (nums[i + 2] - nums[i] > k) return [];
    a.push([nums[i], nums[i + 1], nums[i + 2]]);
  }
  return a;
};
```

## Sequential Digits

https://leetcode.com/problems/sequential-digits/description/

```js
/
 * @param {number} low
 * @param {number} high
 * @return {number[]}
 */
const sequentialDigits = (low, high) => {
  const a = [12, 123, 1234, 12345, 123456, 1234567, 12345678];
  const b = [89, 789, 6789, 56789, 456789, 3456789, 23456789];
  const c = [11, 111, 1111, 11111, 111111, 1111111, 11111111];
  let d = [];
  for (let i = 0; i < a.length; i++) {
    for (let x = a[i]; x <= b[i]; x += c[i]) {
      if (x >= low && x <= high) d.push(x);
    }
  }
  if (low <= 123456789 && high >= 123456789) d.push(123456789);
  return d;
};
```

## Sort Characters by Frequency

https://leetcode.com/problems/sort-characters-by-frequency/description/

```js
/
 * @param {string} s
 * @return {string}
 */
const frequencySort = (s) => {
  let a = {};
  for (let i of s) a[i] = (a[i] ?? 0) + 1;
  let b = Object.entries(a);
  b.sort((x1, x2) => x2[1] - x1[1]);
  let c = "";
  for (let [k, v] of b) {
    for (let i = 0; i < v; i++) c += k;
  }
  return c;
};
```

## Sort the Jumbled Numbers

https://leetcode.com/problems/sort-the-jumbled-numbers/description/

```js
/
 * @param {number[]} mapping
 * @param {number[]} nums
 * @return {number[]}
 */
const sortJumbled = (mapping, nums) => {
  const fn = (n) => {
    if (n == 0) return mapping[0];
    let a = "";
    while (n > 0) [a, n] = [mapping[n % 10] + a, (n / 10) | 0];
    return +a;
  };
  return nums.sort((x1, x2) => fn(x1) - fn(x2));
};
```

```js
/
 * @param {number[]} mapping
 * @param {number[]} nums
 * @return {number[]}
 */
const sortJumbled = (mapping, nums) => {
  const fn = (n) => {
    if (n == 0) return mapping[0];
    let x = 0,
      p = 1;
    while (n) [x, p, n] = [x + mapping[n % 10] * p, p * 10, (n / 10) | 0];
    return x;
  };

  return nums
    .map((x) => [fn(x), x])
    .sort((x1, x2) => x1[0] - x2[0])
    .map((x) => x[1]);
};
```

## Find Polygon With the Largest Perimeter

https://leetcode.com/problems/find-polygon-with-the-largest-perimeter/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const largestPerimeter = (nums) => {
  nums.sort((x1, x2) => x1 - x2);
  let a = nums.reduce((a, x) => a + x, 0);
  let b = Infinity;
  while (a <= b && nums.length) {
    b = nums.pop();
    a -= b;
  }
  return a ? a + b : -1;
};
```

## Minimum Remove to make Valid Parentheses

https://neetcode.io/problems/minimum-remove-to-make-valid-parentheses/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {string}
   */
  minRemoveToMakeValid(s) {
    let a = [],
      b = [],
      c = [...s];
    for (let i = 0; i < c.length; i++) {
      if (c[i] == "(") a.push(i);
      else if (c[i] == ")") {
        if (a.length) a.pop();
        else b.push(i);
      }
    }
    for (let i of a) c[i] = "";
    for (let i of b) c[i] = "";
    return c.join("");
  }
}
```

## Contiguous Array

https://leetcode.com/problems/contiguous-array/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const findMaxLength = (nums) => {
  const n = nums.length;
  let a0 = Array(n + 1).fill(0);
  let a1 = Array(n + 1).fill(0);
  for (let i = 0; i < n; i++) {
    a0[i + 1] = a0[i] + (nums[i] == 0);
    a1[i + 1] = a1[i] + (nums[i] == 1);
  }
  for (let k = n; k >= 2; k--) {
    if (k & 1) continue;
    for (let i = 0; i + k <= n; i++) {
      if (a0[i + k] - a0[i] == a1[i + k] - a1[i]) return k;
    }
  }
  return 0;
};
```

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const findMaxLength = (nums) => {
  let a = new Map();
  a.set(0, -1);
  let b = 0,
    c = 0;
  for (let i = 0; i < nums.length; i++) {
    b += nums[i] ? 1 : -1;
    if (a.has(b)) c = Math.max(c, i - a.get(b));
    else a.set(b, i);
  }
  return c;
};
```

## Count Number of Bad Pairs

https://leetcode.com/problems/count-number-of-bad-pairs/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const countBadPairs = (nums) => {
  const n = nums.length;
  let a = {},
    b = 0;
  for (let i = 0; i < n; i++) a[nums[i] - i] = (a[nums[i] - i] ?? 0) + 1;
  for (let i in a) b += ((a[i] - 1) * a[i]) / 2;
  return ((n - 1) * n) / 2 - b;
};
```

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const countBadPairs = (nums) => {
  const n = nums.length;
  let a = {},
    b = 0;
  for (let i = 0; i < n; i++) {
    const c = nums[i] - i;
    b += a[c] ?? 0;
    a[c] = (a[c] ?? 0) + 1;
  }
  return ((n - 1) * n) / 2 - b;
};
```

## Find All Duplicates in an Array

https://leetcode.com/problems/find-all-duplicates-in-an-array/description/

```js
/
 * @param {number[]} nums
 * @return {number[]}
 */
const findDuplicates = (nums) => {
  let a = {},
    b = [];
  for (let i of nums) {
    if (a[i]) b.push(i);
    a[i] = true;
  }
  return b;
};
```

## Find the Length of the Longest Common Prefix

https://leetcode.com/problems/find-the-length-of-the-longest-common-prefix/description/

```js
/
 * @param {number[]} arr1
 * @param {number[]} arr2
 * @return {number}
 */
const longestCommonPrefix = (arr1, arr2) => {
  const a = new Set();
  for (let i of arr1) {
    const b = i + "";
    for (let j = 1; j <= b.length; j++) a.add(b.slice(0, j));
  }
  let c = 0;
  for (let i of arr2) {
    const b = i + "";
    for (let j = 1; j <= b.length; j++) {
      if (a.has(b.slice(0, j))) c = j > c ? j : c;
    }
  }
  return c;
};
```

## Count Unguarded Cells in the Grid

https://leetcode.com/problems/count-unguarded-cells-in-the-grid/description/

```js
/
 * @param {number} m
 * @param {number} n
 * @param {number[][]} guards
 * @param {number[][]} walls
 * @return {number}
 */
const countUnguarded = (m, n, guards, walls) => {
  let g = new Set(guards.map(String));
  let w = new Set(walls.map(String));
  let a = 0;
  for (let y0 = 0; y0 < m; y0++) {
    for (let x0 = 0; x0 < n; x0++) {
      let b = false;

      let x = x0,
        y = y0;
      if (g.has(y + "," + x) || w.has(y + "," + x)) continue;

      while (x > 0) {
        x--;
        if (g.has(y + "," + x)) {
          b = true;
          break;
        }
        if (w.has(y + "," + x)) break;
      }
      if (b) continue;

      x = x0;
      while (x < n - 1) {
        x++;
        if (g.has(y + "," + x)) {
          b = true;
          break;
        }
        if (w.has(y + "," + x)) break;
      }
      if (b) continue;

      x = x0;
      while (y > 0) {
        y--;
        if (g.has(y + "," + x)) {
          b = true;
          break;
        }
        if (w.has(y + "," + x)) break;
      }
      if (b) continue;

      y = y0;
      while (y < m - 1) {
        y++;
        if (g.has(y + "," + x)) {
          b = true;
          break;
        }
        if (w.has(y + "," + x)) break;
      }
      if (b) continue;

      a++;
    }
  }
  return a;
};
```

```js
/
 * @param {number} m
 * @param {number} n
 * @param {number[][]} guards
 * @param {number[][]} walls
 * @return {number}
 */
const countUnguarded = (m, n, guards, walls) => {
  let w = new Set(walls.map(String));
  let g = new Set();
  for (let [y0, x0] of guards) {
    let x = x0,
      y = y0;
    g.add(y + "," + x);
    while (x > 0) {
      x--;
      if (w.has(y + "," + x)) break;
      g.add(y + "," + x);
    }
    x = x0;
    while (x < n - 1) {
      x++;
      if (w.has(y + "," + x)) break;
      g.add(y + "," + x);
    }
    x = x0;
    while (y > 0) {
      y--;
      if (w.has(y + "," + x)) break;
      g.add(y + "," + x);
    }
    y = y0;
    while (y < m - 1) {
      y++;
      if (w.has(y + "," + x)) break;
      g.add(y + "," + x);
    }
  }
  let b = g.union(w);
  let a = 0;
  for (let y = 0; y < m; y++) {
    for (let x = 0; x < n; x++) {
      if (!b.has(y + "," + x)) a++;
    }
  }
  return a;
};
```

```js
/
 * @param {number} m
 * @param {number} n
 * @param {number[][]} guards
 * @param {number[][]} walls
 * @return {number}
 */
const countUnguarded = (m, n, guards, walls) => {
  let w = new Set(walls.map(String));
  let g = Array.from({ length: m }, () => Array(n).fill(4));
  for (let [y, x] of guards) g[y][x] = 2;
  for (let [y, x] of walls) g[y][x] = 1;

  for (let y = 0; y < m; y++) {
    let a = false;
    for (let x = 0; x < n; x++) {
      if (g[y][x] == 2) a = true;
      else if (g[y][x] == 1) a = false;
      else if (a) g[y][x] = 0;
    }
    a = false;
    for (let x = n - 1; x >= 0; x--) {
      if (g[y][x] == 2) a = true;
      else if (g[y][x] == 1) a = false;
      else if (a) g[y][x] = 0;
    }
  }
  for (let x = 0; x < n; x++) {
    let a = false;
    for (let y = 0; y < m; y++) {
      if (g[y][x] == 2) a = true;
      else if (g[y][x] == 1) a = false;
      else if (a) g[y][x] = 0;
    }
    a = false;
    for (let y = m - 1; y >= 0; y--) {
      if (g[y][x] == 2) a = true;
      else if (g[y][x] == 1) a = false;
      else if (a) g[y][x] = 0;
    }
  }
  return g.flat().reduce((a, x) => a + (x >> 2), 0);
};
```

---

---

---

# Stack

## Min Stack -150

https://neetcode.io/problems/minimum-stack/question

```js
class MinStack {
  constructor() {
    this.a = [];
  }

  /*
   * @param {number} val
   * @return {void}
   */
  push(val) {
    this.a.push(val);
  }

  /*
   * @return {void}
   */
  pop() {
    this.a.pop();
  }

  /*
   * @return {number}
   */
  top() {
    return this.a.at(-1);
  }

  /*
   * @return {number}
   */
  getMin() {
    let b = Infinity;
    for (let i of this.a) b = i < b ? i : b;
    return b;
  }
}
```

## Evaluate Reverse Polish Notation -150

https://neetcode.io/problems/evaluate-reverse-polish-notation/question

```js
class Solution {
  /*
   * @param {string[]} tokens
   * @return {number}
   */
  evalRPN(tokens) {
    let a = [];
    for (let i of tokens) {
      if (i == "+") a.push(a.pop() + a.pop());
      else if (i == "-") a.push(-a.pop() + a.pop());
      else if (i == "*") a.push(a.pop() * a.pop());
      else if (i == "/") {
        const b = a.pop(),
          c = a.pop();
        a.push((c / b) | 0);
      } else a.push(+i);
    }
    return a[0];
  }
}
```

## Removing Stars from a String

https://leetcode.com/problems/removing-stars-from-a-string/description/

```js
/
 * @param {string} s
 * @return {string}
 */
const removeStars = (s) => {
  let a = [];
  for (let i of s) {
    if (i == "*") a.pop();
    else a.push(i);
  }
  return a.join("");
};
```

## Validate Stack Ssequences

https://leetcode.com/problems/validate-stack-sequences/description/

```js
/
 * @param {number[]} pushed
 * @param {number[]} popped
 * @return {boolean}
 */
const validateStackSequences = (pushed, popped) => {
  let a = [],
    b = 0;
  for (let i of pushed) {
    a.push(i);
    while (a.length && a.at(-1) == popped[b]) {
      a.pop();
      b++;
    }
  }
  return !a.length;
};
```

## Asteroid Collision

https://neetcode.io/problems/asteroid-collision/question

```js
class Solution {
  /*
   * @param {number[]} asteroids
   * @return {number[]}
   */
  asteroidCollision(asteroids) {
    let a = [];
    for (let i of asteroids) {
      let b = true;
      while (b && a.length && a.at(-1) > 0 && i < 0) {
        const c = a.at(-1);
        if (c < -i) a.pop();
        else if (c == -i) {
          a.pop();
          b = false;
        } else b = false;
      }
      if (b) a.push(i);
    }
    return a;
  }
}
```

## Daily Temperatures -150

https://neetcode.io/problems/daily-temperatures/question

```js
class Solution {
  /*
   * @param {number[]} temperatures
   * @return {number[]}
   */
  dailyTemperatures(temperatures) {
    const n = temperatures.length;
    let a = Array(n).fill(0),
      b = [];
    for (let i = 0; i < n; i++) {
      while (b.length && temperatures[i] > temperatures[b.at(-1)]) {
        const c = b.pop();
        a[c] = i - c;
      }
      b.push(i);
    }
    return a;
  }
}
```

## Online Stock Span

https://neetcode.io/problems/online-stock-span/question

```js
class StockSpanner {
  constructor() {
    this.a = [];
  }

  /*
   * @param {number} price
   * @return {number}
   */
  next(price) {
    let b = 1;
    while (this.a.length - b >= 0 && this.a.at(-b) <= price) b++;
    this.a.push(price);
    return b;
  }
}

/
 * Your StockSpanner object will be instantiated and called as such:
 * var obj = new StockSpanner()
 * var param_1 = obj.next(price)
 */
```

## Car Fleet -150

https://neetcode.io/problems/car-fleet/question

```js
class Solution {
  /*
   * @param {number} target
   * @param {number[]} position
   * @param {number[]} speed
   * @return {number}
   */
  carFleet(target, position, speed) {
    let a = [];
    for (let i = 0; i < position.length; i++) {
      a.push([position[i], (target - position[i]) / speed[i]]);
    }
    a.sort((x1, x2) => x2[0] - x1[0]);
    let t0 = 0,
      b = 0;
    for (let [, t] of a) [t0, b] = t > t0 ? [t, b + 1] : [t0, b];
    return b;
  }
}
```

## Simplify Path

https://neetcode.io/problems/simplify-path/question

```js
class Solution {
  /*
   * @param {string} path
   * @return {string}
   */
  simplifyPath(path) {
    let a = [];
    for (let i of path.split("/")) {
      if (i == "" || i == ".") continue;
      if (i == "..") {
        if (a.length) a.pop();
      } else a.push(i);
    }
    return "/" + a.join("/");
  }
}
```

## Decode String

https://neetcode.io/problems/decode-string/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {string}
   */
  decodeString(s) {
    let a = [],
      b = [],
      c = "",
      k = 0;
    for (const i of s) {
      if (/\d/.test(i)) k = k * 10 + +i;
      else if (i == "[") {
        a.push(k);
        b.push(c);
        k = 0;
        c = "";
      } else if (i == "]") {
        const k0 = a.pop(),
          c0 = b.pop();
        c = c0 + c.repeat(k0);
      } else c += i;
    }
    return c;
  }
}
```

## Remove k Digits

https://leetcode.com/problems/remove-k-digits/description/

```js
/
 * @param {string} num
 * @param {number} k
 * @return {string}
 */
const removeKdigits = (num, k) => {
  if (num.length == k) return "0";
  let a = [];
  for (let i of num) {
    while (k > 0 && a.length && a.at(-1) > i) {
      a.pop();
      k--;
    }
    a.push(i);
  }
  if (k) a = a.slice(0, -k);
  return a.join("").replace(/^0+/, "") || "0";
};
```

## Remove All Adjacent Duplicates In String II

https://neetcode.io/problems/remove-all-adjacent-duplicates-in-string-ii/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {number} k
   * @return {string}
   */
  removeDuplicates(s, k) {
    let a = [];
    for (let i of s) {
      a.push(i);
      let b = true;
      for (let j = 1; j < k; j++) {
        if (i != a.at(-j - 1)) {
          b = false;
          break;
        }
      }
      if (!b) continue;
      a = a.slice(0, -k);
    }
    return a.join("");
  }
}
```

```js
class Solution {
  /*
   * @param {string} s
   * @param {number} k
   * @return {string}
   */
  removeDuplicates(s, k) {
    let a = [];
    for (let i of s) {
      if (a.length && a.at(-1)[0] == i) a.at(-1)[1]++;
      else a.push([i, 1]);
      if (a.at(-1)[1] == k) a.pop();
    }
    let b = "";
    for (let [i, c] of a) b += i.repeat(c);
    return b;
  }
}
```

## Reverse Substrings Between Each Pair of Parentheses

https://leetcode.com/problems/reverse-substrings-between-each-pair-of-parentheses/description/

```js
/
 * @param {string} s
 * @return {string}
 */
const reverseParentheses = (s) => {
  let a = [],
    c = "";
  for (let i of s) {
    if (i == "(") {
      a.push(c);
      c = "";
    } else if (i == ")") c = a.pop() + c.split("").reverse().join("");
    else c += i;
  }
  return c;
};
```

## Score of Parentheses

https://neetcode.io/problems/score-of-parentheses/question

```js
class Solution {
  /**
   * @param {string} s
   * @return {number}
   */
  scoreOfParentheses(s) {
    let a = 0,
      b = 0;
    for (let i = 0; i < s.length; i++) {
      if (s[i] == "(") b++;
      else {
        b--;
        if (s[i - 1] == "(") a += 2 ** b;
      }
    }
    return a;
  }
}
```

```js
/
 * @param {string} s
 * @return {string}
 */
const reverseParentheses = (s) => {
  const n = s.length;
  let a = Array(n);
  let b = [];
  for (let i = 0; i < n; i++) {
    if (s[i] == "(") b.push(i);
    else if (s[i] === ")") {
      const j = b.pop();
      a[i] = j;
      a[j] = i;
    }
  }
  let c = [],
    i = 0,
    d = 1;
  while (i < n) {
    if (s[i] == "(" || s[i] == ")") [i, d] = [a[i], -d];
    else c.push(s[i]);
    i += d;
  }
  return c.join("");
};
```

## Minimum Add to Make Parentheses Valid

https://leetcode.com/problems/minimum-add-to-make-parentheses-valid/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minAddToMakeValid = (s) => {
  let l = 0,
    r = 0;
  for (let i of s) {
    if (i == "(") l++;
    else if (i == ")") {
      if (l > 0) l--;
      else r++;
    }
  }
  return l + r;
};
```

## Maximum Width Ramp

https://leetcode.com/problems/maximum-width-ramp/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const maxWidthRamp = (nums) => {
  let n = nums.length;
  let a = [0];
  for (let i = 0; i < n; i++) {
    if (nums[i] < nums[a.at(-1)]) a.push(i);
  }
  let b = 0;
  for (let i = n - 1; i >= 0; i--) {
    while (a.length && nums[a.at(-1)] <= nums[i]) b = Math.max(i - a.pop(), b);
  }
  return b;
};
```

## Basic Calculator II

https://neetcode.io/problems/basic-calculator-ii/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  calculate(s) {
    s = s.replaceAll(" ", "");
    let a = [],
      b = 0;
    for (let i of s) {
      if (/\d/.test(i)) b = +i + b * 10;
      else {
        a.push(b);
        b = 0;
        a.push(i);
      }
    }
    a.push(b);
    b = [];
    for (let i = 0; i < a.length; i++) {
      if (a[i] == "*") {
        b.push(b.pop() * a[i + 1]);
        i++;
      } else if (a[i] == "/") {
        b.push((b.pop() / a[i + 1]) | 0);
        i++;
      } else b.push(a[i]);
    }
    let c = b[0];
    for (let i = 1; i < b.length; i += 2) {
      c += b[i] == "+" ? b[i + 1] : -b[i + 1];
    }
    return c;
  }
}
```

## 132 Pattern

https://leetcode.com/problems/132-pattern/description/

```js
/
 * @param {number[]} nums
 * @return {boolean}
 */
const find132pattern = (nums) => {
  let a = [],
    b = -Infinity;
  for (let i of nums.reverse()) {
    if (i < b) return true;
    while (a.length && i > a.at(-1)) b = a.pop();
    a.push(i);
  }
  return false;
};
```

## Flatten Nested List Iterator

https://leetcode.com/problems/flatten-nested-list-iterator/description/

```js
/
 * // This is the interface that allows for creating nested lists.
 * // You should not implement it, or speculate about its implementation
 * function NestedInteger() {
 *
 *     Return true if this NestedInteger holds a single integer, rather than a nested list.
 *     @return {boolean}
 *     this.isInteger = function() {
 *         ...
 *     };
 *
 *     Return the single integer that this NestedInteger holds, if it holds a single integer
 *     Return null if this NestedInteger holds a nested list
 *     @return {integer}
 *     this.getInteger = function() {
 *         ...
 *     };
 *
 *     Return the nested list that this NestedInteger holds, if it holds a nested list
 *     Return null if this NestedInteger holds a single integer
 *     @return {NestedInteger[]}
 *     this.getList = function() {
 *         ...
 *     };
 * };
 */
/
 * @constructor
 * @param {NestedInteger[]} nestedList
 */
const NestedIterator = function(nestedList) {
    this.arr = [];
    const dfs = list => {
        for (const x of list) {
            if (x.isInteger()) this.arr.push(x.getInteger();
            else dfs(x.getList();
        }
    };
    dfs(nestedList);
    this.idx = 0;
};

// const NestedIterator = function(nestedList) {
//     const str='['+JSON.stringify(nestedList).replace(/(\[|\])/g,'')+']';
//     this.arr=JSON.parse(str);
//     this.idx = 0;
// };

/
 * @this NestedIterator
 * @returns {boolean}
 */
NestedIterator.prototype.hasNext = function() {
    return this.idx < this.arr.length;
};

/
 * @this NestedIterator
 * @returns {integer}
 */
NestedIterator.prototype.next = function() {
    return this.arr[this.idx++];
};

/
 * Your NestedIterator will be called like this:
 * var i = new NestedIterator(nestedList), a = [];
 * while (i.hasNext()) a.push(i.next());
*/
```

## Sum of Subarray minimums

https://leetcode.com/problems/sum-of-subarray-minimums/description/

```js
/
 * @param {number[]} arr
 * @return {number}
 */
const sumSubarrayMins = (arr) => {
  const M = 1e9 + 7;
  let a = 0;
  for (let i = 0; i < arr.length; i++) {
    const b = arr[i];
    let l = i,
      r = i;
    while (l > 0 && arr[l - 1] > b) l--;
    while (r < arr.length - 1 && arr[r + 1] >= b) r++;
    a = (a + b * (i - l + 1) * (r - i + 1)) % M;
  }
  return a;
};
```

```js
/
 * @param {number[]} arr
 * @return {number}
 */
const sumSubarrayMins = (arr) => {
  const M = 1e9 + 7;
  const n = arr.length;
  let a = 0;
  let b = [];
  for (let i = 0; i <= n; i++) {
    while (b.length && (i == n || arr[b.at(-1)] >= arr[i])) {
      const m = b.pop();
      const l = b.length ? b.at(-1) : -1;
      const r = i;
      const c = (m - l) * (r - m);
      a = (a + arr[m] * c) % M;
    }
    b.push(i);
  }
  return a;
};
```

---

---

---

# Two Pointers

## Adding Spaces to a String

https://leetcode.com/problems/adding-spaces-to-a-string/description/

```js
/
 * @param {string} s
 * @param {number[]} spaces
 * @return {string}
 */
const addSpaces = (s, spaces) => {
  let a = "",
    i0 = 0;
  for (let i of spaces) {
    a += s.slice(i0, i) + " ";
    i0 = i;
  }
  return a + s.slice(i0);
};
```

## String Compression

https://neetcode.io/problems/string-compression/question

```js
class Solution {
  /*
   * @param {character[]} chars
   * @return {number}
   */
  compress(chars) {
    let i1 = 0,
      i2 = 0;
    while (i1 < chars.length) {
      const a = chars[i1];
      let b = 0;
      while (i1 < chars.length && chars[i1] == a) {
        i1++;
        b++;
      }
      chars[i2++] = a;
      if (b > 1) {
        for (let i of b + "") chars[i2++] = i;
      }
    }
    chars.length = i2;
    return i2;
  }
}
```

## Remove Duplicates From Sorted Array II

https://neetcode.io/problems/remove-duplicates-from-sorted-array-ii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  removeDuplicates(nums) {
    if (nums.length <= 2) return nums.length;
    let i0 = 2;
    for (let i = 2; i < nums.length; i++) {
      if (nums[i] != nums[i0 - 2]) nums[i0++] = nums[i];
    }
    return i0;
  }
}
```

## Partition Array According to Given Pivot

https://leetcode.com/problems/partition-array-according-to-given-pivot/description/

```js
/
 * @param {number[]} nums
 * @param {number} pivot
 * @return {number[]}
 */
const pivotArray = (nums, pivot) => {
  let a1 = [],
    a2 = [],
    a3 = [];
  for (let i of nums) {
    if (i < pivot) a1.push(i);
    else if (i > pivot) a3.push(i);
    else a2.push(i);
  }
  return [...a1, ...a2, ...a3];
};
```

## Two Integer Sum II -150

https://neetcode.io/problems/two-integer-sum-ii/question

```js
class Solution {
  /*
   * @param {number[]} numbers
   * @param {number} target
   * @return {number[]}
   */
  twoSum(numbers, target) {
    for (let i = 0; i < numbers.length; i++) {
      const k = numbers.indexOf(target - numbers[i]);
      if (k > -1 && k != i) return [i + 1, k + 1];
    }
  }
}
```

## 3Sum -75 -150

https://neetcode.io/problems/three-integer-sum/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number[][]}
   */
  threeSum(nums) {
    const n = nums.length;
    nums.sort((x1, x2) => x1 - x2);
    let a = [];
    for (let i = 0; i < n - 2; i++) {
      if (nums[i] > 0) break;
      let b = {};
      for (let ii = i + 1; ii < n; ii++) {
        const c = -nums[i] - nums[ii];
        if (c in b) {
          a.push([nums[i], nums[ii], c]);
          while (ii + 1 < n && nums[ii + 1] == nums[ii]) ii++;
        }
        b[nums[ii]] = true;
      }
      while (i < n && nums[i + 1] == nums[i]) i++;
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  threeSum(nums) {
    nums.sort((x1, x2) => x1 - x2);
    const a = [];
    for (let i = 0; i < nums.length - 2; i++) {
      if (i > 0 && nums[i] == nums[i - 1]) continue;
      let l = i + 1,
        r = nums.length - 1;
      while (l < r) {
        const b = nums[i] + nums[l] + nums[r];
        if (b < 0) l++;
        else if (b > 0) r--;
        else {
          a.push([nums[i], nums[l], nums[r]]);
          l++;
          r--;
          while (l < r && nums[l] == nums[l - 1]) l++;
          while (l < r && nums[r] == nums[r + 1]) r--;
        }
      }
    }
    return a;
  }
}
```

## 4Sum

https://neetcode.io/problems/4sum/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number[][]}
   */
  fourSum(nums, target) {
    nums.sort((x1, x2) => x1 - x2);
    const a = [],
      n = nums.length;
    for (let i = 0; i < n - 3; i++) {
      if (i > 0 && nums[i] == nums[i - 1]) continue;
      for (let j = i + 1; j < n - 2; j++) {
        if (j > i + 1 && nums[j] == nums[j - 1]) continue;
        let l = j + 1,
          r = n - 1;
        while (l < r) {
          const b = nums[i] + nums[j] + nums[l] + nums[r];
          if (b < target) l++;
          else if (b > target) r--;
          else {
            a.push([nums[i], nums[j], nums[l], nums[r]]);
            l++;
            r--;
            while (l < r && nums[l] == nums[l - 1]) l++;
            while (l < r && nums[r] == nums[r + 1]) r--;
          }
        }
      }
    }
    return a;
  }
}
```

## Rotate Array

https://neetcode.io/problems/rotate-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {void} Do not return anything, modify nums in-place instead.
   */
  rotate(nums, k) {
    const n = nums.length;
    k %= n;
    nums.unshift(...nums.splice(n - k, k));
  }
}
```

## Container with most Water -75 -150

https://neetcode.io/problems/max-water-container/question

```js
class Solution {
  /*
   * @param {number[]} heights
   * @return {number}
   */
  maxArea(heights) {
    let a = 0;
    let l = 0,
      r = heights.length - 1;
    while (l < r) {
      const h = Math.min(heights[l], heights[r]);
      a = Math.max(a, h * (r - l));
      [l, r] = heights[l] < heights[r] ? [l + 1, r] : [l, r - 1];
    }
    return a;
  }
}
```

## Number of Subsequences That Satisfy The Given Sum Condition

https://neetcode.io/problems/number-of-subsequences-that-satisfy-the-given-sum-condition/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number}
   */
  numSubseq(nums, target) {
    const M = 1e9 + 7;
    const n = nums.length;
    const pow2 = Array(n).fill(1);
    for (let i = 1; i < n; i++) pow2[i] = (pow2[i - 1] * 2) % M;

    nums.sort((x1, x2) => x1 - x2);
    let a = 0,
      l = 0,
      r = n - 1;
    while (l <= r) {
      if (nums[l] + nums[r] <= target) {
        a = (a + pow2[r - l]) % M;
        l++;
      } else r--;
    }
    return a;
  }
}
```

## Array with Elements not Equal to Average of Neighbors

https://leetcode.com/problems/array-with-elements-not-equal-to-average-of-neighbors/description/

```js
/
 * @param {number[]} nums
 * @return {number[]}
 */
const rearrangeArray = (nums) => {
  const n = nums.length;
  nums.sort((x1, x2) => x1 - x2);
  for (let i = 1; i < n - 1; i += 2)
    [nums[i], nums[i + 1]] = [nums[i + 1], nums[i]];
  return nums;
};
```

## Divide Players Into Teams of Equal Skill

https://leetcode.com/problems/divide-players-into-teams-of-equal-skill/description/

```js
/
 * @param {number[]} skill
 * @return {number}
 */
const dividePlayers = (skill) => {
  skill.sort((x1, x2) => x1 - x2);
  const a = skill[0] + skill.at(-1);
  let b = 0;
  for (let i = 0; i < skill.length / 2; i++) {
    const c = skill[i] + skill.at(-1 - i);
    if (c != a) return -1;
    b += skill[i] * skill.at(-1 - i);
  }
  return b;
};
```

## Boats to Save People

https://neetcode.io/problems/boats-to-save-people/question

```js
class Solution {
  /*
   * @param {number[]} people
   * @param {number} limit
   * @return {number}
   */
  numRescueBoats(people, limit) {
    people.sort((x1, x2) => x1 - x2);
    let a = 0,
      l = 0,
      r = people.length - 1;
    while (l <= r) {
      if (people[l] + people[r] <= limit) l++;
      r--;
      a++;
    }
    return a;
  }
}
```

## K-th Symbol in Grammar

https://leetcode.com/problems/k-th-symbol-in-grammar/description/

```js
/
 * @param {number} n
 * @param {number} k
 * @return {number}
 */
const kthGrammar = (n, k) => {
  let a = [false];
  for (let i = 0; i < n; i++) {
    for (let ii = 0; ii < 2  i; ii++) a.push(!a[ii]);
  }
  return a[k - 1] ? 1 : 0;
};
```

```js
/
 * @param {number} n
 * @param {number} k
 * @return {number}
 */
const kthGrammar = (n, k) => {
  k--;
  let a = 0;
  while (k) {
    a += k & 1;
    k >>= 1;
  }
  return a % 2;
};
```

## Minimum Time to Make Rope Colorful

https://leetcode.com/problems/minimum-time-to-make-rope-colorful/description/

```js
/
 * @param {string} colors
 * @param {number[]} neededTime
 * @return {number}
 */
const minCost = (colors, neededTime) => {
  let a = 0,
    b = neededTime[0],
    c = b,
    d = colors[0];
  for (let i = 1; i < colors.length; i++) {
    if (colors[i] != d) {
      a += b - c;
      b = neededTime[i];
      c = b;
      d = colors[i];
    } else {
      b += neededTime[i];
      c = Math.max(neededTime[i], c);
    }
  }
  return a + b - c;
};
```

## Rearrange Array Elements by Sign

https://neetcode.io/problems/rearrange-array-elements-by-sign/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  rearrangeArray(nums) {
    let a = [],
      i1 = 0,
      i2 = 1;
    for (let i of nums) {
      if (i > 0) [a[i1], i1] = [i, i1 + 2];
      else [a[i2], i2] = [i, i2 + 2];
    }
    return a;
  }
}
```

## Bag of Tokens

https://leetcode.com/problems/bag-of-tokens/description/

```js
/
 * @param {number[]} tokens
 * @param {number} power
 * @return {number}
 */
const bagOfTokensScore = (tokens, power) => {
  tokens.sort((x1, x2) => x1 - x2);
  let l = 0,
    r = tokens.length - 1,
    a0 = 0,
    a = 0;
  while (l <= r) {
    if (power >= tokens[l]) {
      a++;
      a0 = Math.max(a, a0);
      power -= tokens[l++];
    } else if (a > 0) {
      a--;
      power += tokens[r--];
    } else break;
  }
  return a0;
};
```

## Minimum Length of String After Deleting Similar Ends

https://leetcode.com/problems/minimum-length-of-string-after-deleting-similar-ends/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minimumLength = (s) => {
  let l = 0,
    r = s.length - 1;
  while (s[l] == s[r] && l < r) {
    const a = s[l];
    while (s[l] == a && l <= r) l++;
    while (s[r] == a && l < r) r--;
  }
  return r - l + 1;
};
```

## Sentence Similarity III

https://leetcode.com/problems/sentence-similarity-iii/description/

```js
/
 * @param {string} sentence1
 * @param {string} sentence2
 * @return {boolean}
 */
const areSentencesSimilar = (sentence1, sentence2) => {
  if (sentence1 == sentence2) return true;
  let s1 = sentence1.split(" "),
    s2 = sentence2.split(" ");
  if (s1.length < s2.length) [s1, s2] = [s2, s1];
  let a = 0;
  while (s1[a] == s2[a]) a++;
  let b = 1;
  while (s1.at(-b) == s2.at(-b)) b++;
  return a + b - 1 >= s2.length;
};
```

## Move Pieces to Obtain a String

https://neetcode.io/problems/move-pieces-to-obtain-a-string/question

```js
class Solution {
  /**
   * @param {string} start
   * @param {string} target
   * @return {boolean}
   */
  canChange(start, target) {
    const n = start.length;
    let i1 = 0,
      i2 = 0;
    while (i1 < n || i2 < n) {
      while (i1 < n && start[i1] == "_") i1++;
      while (i2 < n && target[i2] == "_") i2++;
      if (i1 == n || i2 == n) return i1 == n && i2 == n;
      if (start[i1] != target[i2]) return false;
      if (start[i1] == "L" && i1 < i2) return false;
      if (start[i1] == "R" && i1 > i2) return false;
      i1++;
      i2++;
    }
    return true;
  }
}
```

---

---

---

# Sliding Window

## Number of Sub Arrays of Size K and Avg Greater than or Equal to Threshold

https://neetcode.io/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/question

```js
class Solution {
  /*
   * @param {number[]} arr
   * @param {number} k
   * @param {number} threshold
   * @return {number}
   */
  numOfSubarrays(arr, k, threshold) {
    let a = arr.slice(0, k).reduce((a, x) => a + x, 0),
      b = 0;
    for (let i = 0; i <= arr.length - k; i++) {
      b += a >= threshold * k ? 1 : 0;
      a += -arr[i] + arr[i + k];
    }
    return b;
  }
}
```

## Grumpy Bookstore Owner

https://neetcode.io/problems/grumpy-bookstore-owner/question

```js
class Solution {
  /*
   * @param {number[]} customers
   * @param {number[]} grumpy
   * @param {number} minutes
   * @return {number}
   */
  maxSatisfied(customers, grumpy, minutes) {
    const m = minutes;
    let a0 = 0;
    for (let i = 0; i < m; i++) a0 += customers[i] * !grumpy[i];
    let b = customers.slice(0, m).reduce((a, x) => a + x, 0);
    let a = a0,
      c = b - a;
    for (let i = m; i < customers.length; i++) {
      a0 += customers[i] * !grumpy[i];
      a += -customers[i - m] * !grumpy[i - m] + customers[i] * !grumpy[i];
      b += -customers[i - m] + customers[i];
      c = b - a > c ? b - a : c;
    }
    return a0 + c;
  }
}
```

## Alternating Groups II

https://leetcode.com/problems/alternating-groups-ii/description/

```js
/
 * @param {number[]} colors
 * @param {number} k
 * @return {number}
 */
const numberOfAlternatingGroups = (colors, k) => {
  const n = colors.length;
  let a = 0,
    b = 1;
  for (let i = 1; i < n + k - 1; i++) {
    if (colors[i % n] != colors[(i - 1) % n]) b++;
    else b = 1;
    a += b >= k ? 1 : 0;
  }
  return a;
};
```

## Longest Substring Without Repeating Characters -75 -150

https://neetcode.io/problems/longest-substring-without-duplicates/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  lengthOfLongestSubstring(s) {
    let a = {},
      l = 0,
      b = 0;
    for (let i = 0; i < s.length; i++) {
      if (s[i] in a) l = Math.max(l, a[s[i]] + 1);
      a[s[i]] = i;
      b = Math.max(b, i - l + 1);
    }
    return b;
  }
}
```

## Longest Repeating Character Replacement -75 -150

https://neetcode.io/problems/longest-repeating-substring-with-replacement/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {number} k
   * @return {number}
   */
  characterReplacement(s, k) {
    let a = {},
      l = 0,
      b = 0,
      c = 0;
    for (let r = 0; r < s.length; r++) {
      a[s[r]] = (a[s[r]] || 0) + 1;
      b = Math.max(a[s[r]], b);
      while (r - l + 1 - b > k) {
        a[s[l]]--;
        l++;
      }
      c = Math.max(r - l + 1, c);
    }
    return c;
  }
}
```

## Permutation in String -150

https://neetcode.io/problems/permutation-string/question

```js
class Solution {
  /*
   * @param {string} s1
   * @param {string} s2
   * @return {boolean}
   */
  checkInclusion(s1, s2) {
    const n = s1.length;
    const a = [...s1].sort().join("");
    for (let i = 0; i <= s2.length - n; i++) {
      if ([...s2.slice(i, i + n)].sort().join("") == a) return true;
    }
    return false;
  }
}
```

```js
class Solution {
  /*
   * @param {string} s1
   * @param {string} s2
   * @return {boolean}
   */
  checkInclusion(s1, s2) {
    const n = s1.length;
    const a1 = Array(26).fill(0),
      a2 = Array(26).fill(0);
    for (const i of s1) a1[i.charCodeAt(0) - 97]++;
    for (let i = 0; i < s2.length; i++) {
      a2[s2.charCodeAt(i) - 97]++;
      if (i >= n) a2[s2.charCodeAt(i - n) - 97]--;
      if (a1.join() == a2.join()) return true;
    }
    return false;
  }
}
```

## Frequency of The Most Frequent Element

https://neetcode.io/problems/frequency-of-the-most-frequent-element/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  maxFrequency(nums, k) {
    nums.sort((x1, x2) => x1 - x2);
    let a = 0,
      b = 1,
      l = 0;
    for (let r = 1; r < nums.length; r++) {
      a += (nums[r] - nums[r - 1]) * (r - l);
      while (a > k) a -= nums[r] - nums[l++];
      b = Math.max(r - l + 1, b);
    }
    return b;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  maxFrequency(nums, k) {
    nums.sort((x1, x2) => x1 - x2);
    let a = 0,
      b = 0,
      l = 0;
    for (let r = 0; r < nums.length; r++) {
      a += nums[r];
      while (nums[r] * (r - l + 1) - a > k) a -= nums[l++];
      b = Math.max(r - l + 1, b);
    }
    return b;
  }
}
```

## Fruits into Basket

https://neetcode.io/problems/fruit-into-baskets/question

```js
class Solution {
  /*
   * @param {number[]} fruits
   * @return {number}
   */
  totalFruit(fruits) {
    let a = {},
      b = 0,
      c = 0,
      l = 0;
    for (let r = 0; r < fruits.length; r++) {
      c += a[fruits[r]] ? 0 : 1;
      a[fruits[r]] = (a[fruits[r]] ?? 0) + 1;
      while (c > 2) {
        a[fruits[l]]--;
        if (a[fruits[l]] == 0) {
          delete a[fruits[l]];
          c--;
        }
        l++;
      }
      b = Math.max(r - l + 1, b);
    }
    return b;
  }
}
```

## Maximum Number of Vowels in a Substring of Given Length

https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/description/

```js
/
 * @param {string} s
 * @param {number} k
 * @return {number}
 */
const maxVowels = (s, k) => {
  const re = /[aeiou]/;
  let a = 0;
  for (let i = 0; i < k; i++) a += re.test(s[i]) ? 1 : 0;
  let a0 = a;
  for (let i = k; i < s.length; i++) {
    a += -(re.test(s[i - k]) ? 1 : 0) + (re.test(s[i]) ? 1 : 0);
    a0 = a > a0 ? a : a0;
  }
  return a0;
};
```

## Minimum Number of Flips to Make the Binary String Alternating

https://leetcode.com/problems/minimum-number-of-flips-to-make-the-binary-string-alternating/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minFlips = (s) => {
  const n = s.length,
    ss = s + s;
  let a1 = 0,
    a2 = 0,
    a = n;
  for (let i = 0; i < ss.length; i++) {
    const c1 = i % 2,
      c2 = 1 - c1;
    if (+ss[i] != c1) a1++;
    if (+ss[i] != c2) a2++;
    if (i >= n) {
      const d1 = (i - n) % 2,
        d2 = 1 - d1;
      if (+ss[i - n] != d1) a1--;
      if (+ss[i - n] != d2) a2--;
    }
    if (i >= n - 1) a = Math.min(a, a1, a2);
  }
  return a;
};
```

```js
/
 * @param {string} s
 * @return {number}
 */
const minFlips = (s) => {
  const n = s.length,
    ss = s + s;
  let a0 = n,
    a = 0;
  for (let i = 0; i < ss.length; i++) {
    if (+ss[i] != i % 2) a++;
    if (i >= n && +ss[i - n] != (i - n) % 2) a--;
    if (i >= n - 1) a0 = Math.min(a0, a, n - a);
  }
  return a0;
};
```

## Minimum Size Subarray Sum

https://neetcode.io/problems/minimum-size-subarray-sum/question

```js
class Solution {
  /*
   * @param {number} target
   * @param {number[]} nums
   * @return {number}
   */
  minSubArrayLen(target, nums) {
    let a = Infinity,
      b = 0,
      i0 = 0;
    for (let i = 0; i < nums.length; i++) {
      b += nums[i];
      while (b >= target) {
        a = Math.min(i - i0 + 1, a);
        b -= nums[i0++];
      }
    }
    return a != Infinity ? a : 0;
  }
}
```

## Find K Closest Elements

https://neetcode.io/problems/find-k-closest-elements/question

```js
class Solution {
  /*
   * @param {number[]} arr
   * @param {number} k
   * @param {number} x
   * @return {number[]}
   */
  findClosestElements(arr, k, x) {
    return arr
      .sort((x1, x2) => Math.abs(x1 - x) - Math.abs(x2 - x))
      .slice(0, k)
      .sort((x1, x2) => x1 - x2);
  }
}
```

## Minimum Operations to Reduce x to Zero

https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/description/

```js
/
 * @param {number[]} nums
 * @param {number} x
 * @return {number}
 */
const minOperations = (nums, x) => {
  const n = nums.length;
  let al = [0],
    ar = [0],
    a = Infinity;
  for (let i of nums) al.push(al.at(-1) + i);
  for (let i of nums.reverse()) ar.push(ar.at(-1) + i);
  for (let i = 0; i <= n; i++) {
    const b = ar.indexOf(x - al[i]);
    if (b >= 0 && b <= n - i) a = Math.min(i + b, a);
  }
  return a != Infinity ? a : -1;
};
```

```js
/
 * @param {number[]} nums
 * @param {number} x
 * @return {number}
 */
const minOperations = (nums, x) => {
  const n = nums.length,
    a = nums.reduce((a, x) => a + x, 0) - x;
  if (a < 0) return -1;
  else if (!a) return n;
  let b = 0,
    l = 0,
    c = -1;
  for (let r = 0; r < n; r++) {
    b += nums[r];
    while (b > a) b -= nums[l++];
    if (b == a) c = Math.max(r - l + 1, c);
  }
  return c == -1 ? -1 : n - c;
};
```

## Get Equal Substrings Within Budget

https://leetcode.com/problems/get-equal-substrings-within-budget/description/

```js
/
 * @param {string} s
 * @param {string} t
 * @param {number} maxCost
 * @return {number}
 */
const equalSubstring = (s, t, maxCost) => {
  let a = 0,
    b = 0,
    i0 = 0;
  for (let i = 0; i < s.length; i++) {
    a += Math.abs(s[i].charCodeAt(0) - t[i].charCodeAt(0));
    while (a > maxCost) {
      a -= Math.abs(s[i0].charCodeAt(0) - t[i0].charCodeAt(0));
      i0++;
    }
    b = Math.max(i - i0 + 1, b);
  }
  return b;
};
```

## Number of Substrings Containing All Three Characters

https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const numberOfSubstrings = (s) => {
  let n = { a: 0, b: 0, c: 0 },
    a = 0,
    l = 0;
  for (let r = 0; r < s.length; r++) {
    n[s[r]]++;
    while (n.a && n.b && n.c) {
      a += s.length - r;
      n[s[l++]]--;
    }
  }
  return a;
};
```

## Binary Subarrays with Sum

https://neetcode.io/problems/binary-subarrays-with-sum/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} goal
   * @return {number}
   */
  numSubarraysWithSum(nums, goal) {
    let c = new Map([[0, 1]]),
      a = 0,
      b = 0;
    for (let i of nums) {
      a += i;
      b += c.get(a - goal) || 0;
      c.set(a, (c.get(a) || 0) + 1);
    }
    return b;
  }
}
```

## Count Number of Nice Subarrays

https://leetcode.com/problems/count-number-of-nice-subarrays/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const numberOfSubarrays = (nums, k) => {
  let c = new Map([[0, 1]]),
    a = 0,
    b = 0;
  for (let i of nums) {
    a += i & 1;
    b += c.get(a - k) || 0;
    c.set(a, (c.get(a) || 0) + 1);
  }
  return b;
};
```

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const numberOfSubarrays = (nums, k) => {
  let a = [-1];
  for (let i = 0; i < nums.length; i++) {
    if (nums[i] & 1) a.push(i);
  }
  a.push(nums.length);
  let b = 0;
  for (let i = 1; i + k - 1 < a.length - 1; i++) {
    b += (a[i] - a[i - 1]) * (a[i + k] - a[i + k - 1]);
  }
  return b;
};
```

## Subarray Product Less Than K

https://neetcode.io/problems/subarray-product-less-than-k/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  numSubarrayProductLessThanK(nums, k) {
    let a = 0,
      b,
      l = 0,
      r = 0;
    while (l < nums.length) {
      ((b = nums[l]), (r = l));
      while (b < k) {
        a++;
        r++;
        b *= nums[r];
      }
      l++;
    }
    return a;
  }
}
```

## Max Consecutive Ones III

https://neetcode.io/problems/max-consecutive-ones-iii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  longestOnes(nums, k) {
    let a = 0,
      b = 0,
      l = 0;
    for (let r = 0; r < nums.length; r++) {
      if (nums[r] == 0) b++;
      while (b > k) b -= nums[l++] == 0 ? 1 : 0;
      a = Math.max(r - l + 1, a);
    }
    return a;
  }
}
```

## Find the Power of K-Size Subarrays I

https://leetcode.com/problems/find-the-power-of-k-size-subarrays-i/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number[]}
 */
const resultsArray = (nums, k) => {
  if (k == 1) return nums;
  let a = [],
    b = 1;
  for (let i = 1; i < nums.length; i++) {
    if (nums[i] == nums[i - 1] + 1) b++;
    else b = 1;
    if (i >= k - 1) a.push(b >= k ? nums[i] : -1);
  }
  return a;
};
```

## Maximum Sum of Distinct Subarrays With Length K

https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const maximumSubarraySum = (nums, k) => {
  let a = {},
    b = 0,
    c = 0,
    d = 0;
  for (let i of nums.slice(0, k)) {
    if (!(i in a)) d++;
    a[i] = (a[i] ?? 0) + 1;
    b += i;
  }
  if (d == k) c = b;
  for (let i = k; i < nums.length; i++) {
    const e0 = nums[i - k],
      e1 = nums[i];
    b += -e0 + e1;
    if (!(e1 in a)) d++;
    a[e1] = (a[e1] ?? 0) + 1;
    a[e0]--;
    if (a[e0] == 0) {
      delete a[e0];
      d--;
    }
    if (d == k) c = b > c ? b : c;
  }
  return c;
};
```

## Length of Longest Subarray With at Most K Frequency

https://leetcode.com/problems/length-of-longest-subarray-with-at-most-k-frequency/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const maxSubarrayLength = (nums, k) => {
  let a = {},
    b = 1,
    l = 0,
    r = 0;
  while (r < nums.length) {
    const c = nums[r];
    a[c] = (a[c] ?? 0) + 1;
    while (a[c] > k) a[nums[l++]]--;
    b = Math.max(r - l + 1, b);
    r++;
  }
  return b;
};
```

## Count Subarrays Where Max Element Appears at Least K Times

https://leetcode.com/problems/count-subarrays-where-max-element-appears-at-least-k-times/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const countSubarrays = (nums, k) => {
  const n = nums.length,
    a = Math.max(...nums);
  let b = 0,
    c = 0,
    l = 0;
  for (let r = 0; r < n; r++) {
    b += nums[r] == a ? 1 : 0;
    while (b >= k) {
      c += n - r;
      b -= nums[l++] == a ? 1 : 0;
    }
  }
  return c;
};
```

## Maximum Beauty of an Array After Applying Operation

https://leetcode.com/problems/maximum-beauty-of-an-array-after-applying-operation/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const maximumBeauty = (nums, k) => {
  let a = {};
  for (let i of nums) {
    for (let ii = i - k; ii <= i + k; ii++) a[ii] = (a[ii] ?? 0) + 1;
  }
  return Math.max(...Object.values(a));
};
```

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const maximumBeauty = (nums, k) => {
  nums.sort((x1, x2) => x1 - x2);
  let a = 0,
    l = 0;
  for (let r = 0; r < nums.length; r++) {
    while (nums[r] - nums[l] > 2 * k) l++;
    a = Math.max(r - l + 1, a);
  }
  return a;
};
```

## Take K of Each Character From Left and Right

https://leetcode.com/problems/take-k-of-each-character-from-left-and-right/description/

```js
/
 * @param {string} s
 * @param {number} k
 * @return {number}
 */
const takeCharacters = (s, k) => {
  const n = s.length;
  let a = { a: 0, b: 0, c: 0 },
    b = { a: 0, b: 0, c: 0 },
    c = 0,
    l = 0,
    r = 0;
  for (let i of s) a[i]++;
  if (a.a < k || a.b < k || a.c < k) return -1;
  for (let r = 0; r < n; r++) {
    const d = s[r];
    b[d]++;
    while (b[d] > a[d] - k) b[s[l++]]--;
    c = Math.max(r - l + 1, c);
  }
  return n - c;
};
```

## Count of Substrings Containing Every Vowel and K Consonants II

https://leetcode.com/problems/count-of-substrings-containing-every-vowel-and-k-consonants-ii/description/

```js
/
 * @param {string} word
 * @param {number} k
 * @return {number}
 */
const countOfSubstrings = (word, k) => {
  const fn = (k) => {
    if (k < 0) return 0;
    let a = { a: -1, e: -1, i: -1, o: -1, u: -1 },
      b = 0,
      c = 0,
      l = 0;
    for (let r = 0; r < word.length; r++) {
      const d = word[r];
      if ("aeiou".includes(d)) a[d] = r;
      else b++;
      while (b > k) {
        if (!"aeiou".includes(word[l])) b--;
        l++;
      }
      const e = Math.min(a.a, a.e, a.i, a.o, a.u);
      if (e >= l) c += e - l + 1;
    }
    return c;
  };
  return fn(k) - fn(k - 1);
};
```

## Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit

https://neetcode.io/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} limit
   * @return {number}
   */
  longestSubarray(nums, limit) {
    let mi = [],
      ma = [],
      a = 0,
      l = 0;
    for (let r = 0; r < nums.length; r++) {
      const b = nums[r];
      while (mi.length && mi.at(-1) > b) mi.pop();
      mi.push(b);
      while (ma.length && ma.at(-1) < b) ma.pop();
      ma.push(b);
      while (ma[0] - mi[0] > limit) {
        if (nums[l] == mi[0]) mi.shift();
        if (nums[l] == ma[0]) ma.shift();
        l++;
      }
      a = Math.max(r - l + 1, a);
    }
    return a;
  }
}
```

---

---

---

# Binary Search

## Single Element in a Sorted Array

https://neetcode.io/problems/single-element-in-a-sorted-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  singleNonDuplicate(nums) {
    let l = 0,
      r = nums.length - 1;
    while (l < r) {
      let m = ((l + r) >> 1) & ~1;
      [l, r] = nums[m] == nums[m + 1] ? [m + 2, r] : [l, m];
    }
    return nums[l];
  }
}
```

## Find Peak Element

https://neetcode.io/problems/find-peak-element/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  findPeakElement(nums) {
    let l = 0,
      r = nums.length - 1;
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = nums[m] < nums[m + 1] ? [m + 1, r] : [l, m];
    }
    return l;
  }
}
```

## Successful Pairs of Spells and Potions

https://leetcode.com/problems/successful-pairs-of-spells-and-potions/description/

```js
/
 * @param {number[]} spells
 * @param {number[]} potions
 * @param {number} success
 * @return {number[]}
 */
const successfulPairs = (spells, potions, success) => {
  potions.sort((x1, x2) => x1 - x2);
  let a = [];
  for (let i of spells) {
    let l = 0,
      r = potions.length;
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = potions[m] < success / i ? [m + 1, r] : [l, m];
    }
    a.push(potions.length - l);
  }
  return a;
};
```

## Search a 2D Matrix -150

https://neetcode.io/problems/search-2d-matrix/question

```js
class Solution {
  /*
   * @param {number[][]} matrix
   * @param {number} target
   * @return {boolean}
   */
  searchMatrix(matrix, target) {
    const nums = matrix.flat();
    let l = 0,
      r = nums.length - 1;
    while (l <= r) {
      const m = (l + r) >> 1;
      if (nums[m] == target) return true;
      [l, r] = nums[m] < target ? [m + 1, r] : [l, m - 1];
    }
    return false;
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} matrix
   * @param {number} target
   * @return {boolean}
   */
  searchMatrix(matrix, target) {
    const m = matrix.length,
      n = matrix[0].length;
    let l = 0,
      r = m * n - 1;
    while (l < r) {
      const m = (l + r) >> 1;
      const value = matrix[(m / n) | 0][m % n];
      [l, r] = value < target ? [m + 1, r] : [l, m];
    }
    return matrix[(l / n) | 0][l % n] == target;
  }
}
```

## Koko Eating Bananas -150

https://neetcode.io/problems/eating-bananas/question

```js
class Solution {
  /*
   * @param {number[]} piles
   * @param {number} h
   * @return {number}
   */
  minEatingSpeed(piles, h) {
    let l = 1,
      r = Math.max(...piles);
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] =
        piles.reduce((a, x) => a + Math.ceil(x / m), 0) > h
          ? [m + 1, r]
          : [l, m];
    }
    return l;
  }
}
```

## Capacity to Ship Packages Within D Days

https://neetcode.io/problems/capacity-to-ship-packages-within-d-days/question

```js
class Solution {
  /*
   * @param {number[]} weights
   * @param {number} days
   * @return {number}
   */
  shipWithinDays(weights, days) {
    let l = Math.max(...weights);
    let r = weights.reduce((a, x) => a + x, 0);
    while (l < r) {
      const m = (l + r) >> 1;
      let a = 0,
        b = 1;
      for (let i of weights) {
        a += i;
        [a, b] = a > m ? [i, b + 1] : [a, b];
      }
      [l, r] = b > days ? [m + 1, r] : [l, m];
    }
    return l;
  }
}
```

## Maximum Candies Allocated to K Children

https://leetcode.com/problems/maximum-candies-allocated-to-k-children/description/

```js
/
 * @param {number[]} candies
 * @param {number} k
 * @return {number}
 */
const maximumCandies = (candies, k) => {
  if (candies.reduce((a, x) => a + x, 0) < k) return 0;
  let l = 1,
    r = Math.max(...candies);
  while (l < r) {
    const m = (l + r + 1) >> 1;
    [l, r] =
      candies.reduce((a, x) => a + ((x / m) | 0), 0) >= k ? [m, r] : [l, m - 1];
  }
  return l;
};
```

## House Robber IV

https://leetcode.com/problems/house-robber-iv/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const minCapability = (nums, k) => {
  let l = Math.min(...nums),
    r = Math.max(...nums);
  const check = (cap) => {
    let cnt = 0;
    for (let i = 0; i < nums.length; ) {
      [cnt, i] = nums[i] <= cap ? [cnt + 1, i + 2] : [cnt, i + 1];
    }
    return cnt >= k;
  };

  while (l < r) {
    const m = (l + r) >> 1;
    [l, r] = check(m) ? [l, m] : [m + 1, r];
  }
  return l;
};
```

## Minimize the Maximum Difference of Pairs

https://neetcode.io/problems/minimize-the-maximum-difference-of-pairs/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} p
   * @return {number}
   */
  minimizeMax(nums, p) {
    nums.sort((x1, x2) => x1 - x2);
    let l = 0,
      r = nums.at(-1) - nums[0];

    const check = (m) => {
      let cnt = 0;
      for (let i = 1; i < nums.length; i++) {
        if (nums[i] - nums[i - 1] <= m) [cnt, i] = [cnt + 1, i + 1];
      }
      return cnt >= p;
    };

    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = check(m) ? [l, m] : [m + 1, r];
    }
    return l;
  }
}
```

## Minimized Maximum of Products Distributed to Any Store

https://leetcode.com/problems/minimized-maximum-of-products-distributed-to-any-store/description/

```js
/
 * @param {number} n
 * @param {number[]} quantities
 * @return {number}
 */
const minimizedMaximum = (n, quantities) => {
  let l = 1,
    r = Math.max(...quantities);
  while (l < r) {
    const m = (l + r) >> 1;
    [l, r] =
      quantities.reduce((a, x) => a + (((x + m - 1) / m) | 0), 0) <= n
        ? [l, m]
        : [m + 1, r];
  }
  return l;
};
```

## Minimum Limit of Balls in a Bag

https://leetcode.com/problems/minimum-limit-of-balls-in-a-bag/description/

```js
/
 * @param {number[]} nums
 * @param {number} maxOperations
 * @return {number}
 */
const minimumSize = (nums, maxOperations) => {
  let l = 1,
    r = Math.max(...nums);
  while (l < r) {
    const m = (l + r) >> 1;
    let a = 0;
    for (let i of nums) a += ((i - 1) / m) | 0;
    [l, r] = a > maxOperations ? [m + 1, r] : [l, m];
  }
  return l;
};
```

## Minimum Time to Repair Cars

https://leetcode.com/problems/minimum-time-to-repair-cars/description/

```js
/
 * @param {number[]} ranks
 * @param {number} cars
 * @return {number}
 */
const repairCars = (ranks, cars) => {
  let l = 0,
    r = Math.min(...ranks) * cars**2;
  while (l < r) {
    const m = Math.floor((l + r) / 2);
    let a = 0;
    for (const i of ranks) a += ((m / i)  0.5) | 0;
    [l, r] = a < cars ? [m + 1, r] : [l, m];
  }
  return l;
};
```

## Find Minimum in Rotated Sorted Array -75 -150

https://neetcode.io/problems/find-minimum-in-rotated-sorted-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  findMin(nums) {
    let l = 0,
      r = nums.length - 1;
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = nums[m] > nums[r] ? [m + 1, r] : [l, m];
    }
    return nums[l];
  }
}
```

## Search in Rotated Sorted Array -75 -150

https://neetcode.io/problems/find-target-in-rotated-sorted-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number}
   */
  search(nums, target) {
    let l = 0,
      r = nums.length - 1;
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = nums[m] > nums[r] ? [m + 1, r] : [l, m];
    }
    [l, r] =
      l > 0 && nums[0] <= target && nums[l - 1] >= target
        ? [0, l - 1]
        : [l, nums.length - 1];
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = nums[m] < target ? [m + 1, r] : [l, m];
    }
    return nums[l] == target ? l : -1;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number}
   */
  search(nums, target) {
    let l = 0,
      r = nums.length - 1;
    while (l < r) {
      const m = (l + r) >> 1;
      if (nums[m] == target) return m;
      if (nums[l] <= nums[m])
        [l, r] =
          nums[l] <= target && target < nums[m] ? [l, m - 1] : [m + 1, r];
      else
        [l, r] =
          nums[m] < target && target <= nums[r] ? [m + 1, r] : [l, m - 1];
    }
    return nums[l] == target ? l : -1;
  }
}
```

## Search in Rotated Sorted Array II

https://neetcode.io/problems/search-in-rotated-sorted-array-ii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {boolean}
   */
  search(nums, target) {
    let l = 0,
      r = nums.length - 1;
    while (l <= r) {
      const m = (l + r) >> 1;
      if (nums[m] == target) return true;
      if (nums[l] == nums[m] && nums[m] == nums[r]) [l, r] = [l + 1, r - 1];
      else if (nums[l] <= nums[m]) {
        [l, r] =
          nums[l] <= target && target < nums[m] ? [l, m - 1] : [m + 1, r];
      } else
        [l, r] =
          nums[m] < target && target <= nums[r] ? [m + 1, r] : [l, m - 1];
    }
    return false;
  }
}
```

## Time Based Key-Value Store -150

https://neetcode.io/problems/time-based-key-value-store/question

```js
class TimeMap {
  constructor() {
    this.keyStore = new Map();
  }

  /*
   * @param {string} key
   * @param {string} value
   * @param {number} timestamp
   * @return {void}
   */
  set(key, value, timestamp) {
    if (!this.keyStore.has(key)) this.keyStore.set(key, []);
    this.keyStore.get(key).push([timestamp, value]);
  }

  /*
   * @param {string} key
   * @param {number} timestamp
   * @return {string}
   */
  get(key, timestamp) {
    if (!this.keyStore.has(key)) return "";
    const arr = this.keyStore.get(key) || [];
    let a = "",
      l = 0,
      r = arr.length - 1;
    while (l <= r) {
      const m = (l + r) >> 1;
      if (arr[m][0] <= timestamp) {
        a = arr[m][1];
        l = m + 1;
      } else r = m - 1;
    }
    return a;
  }
}
```

## Find First And Last Position of Element In Sorted Array

https://neetcode.io/problems/find-first-and-last-position-of-element-in-sorted-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number[]}
   */
  searchRange(nums, target) {
    let l1 = 0,
      r = nums.length;
    while (l1 < r) {
      const m = (l1 + r) >> 1;
      [l1, r] = nums[m] < target ? [m + 1, r] : [l1, m];
    }
    let l2 = l1;
    r = nums.length;
    while (l2 < r) {
      const m = (l2 + r) >> 1;
      [l2, r] = nums[m] <= target ? [m + 1, r] : [l2, m];
    }
    return l1 <= l2 - 1 ? [l1, l2 - 1] : [-1, -1];
  }
}
```

## Maximum Number of Removable Characters

https://leetcode.com/problems/maximum-number-of-removable-characters/description/

```js
/
 * @param {string} s
 * @param {string} p
 * @param {number[]} removable
 * @return {number}
 */
const maximumRemovals = (s, p, removable) => {
  const a = Array(s.length).fill(Infinity);
  for (let i = 0; i < removable.length; i++) a[removable[i]] = i;
  const check = (k) => {
    let j = 0;
    for (let i = 0; i < s.length && j < p.length; i++) {
      if (a[i] < k) continue;
      if (s[i] == p[j]) j++;
    }
    return j == p.length;
  };

  let l = 0,
    r = removable.length + 1;
  while (l < r) {
    const m = (l + r) >> 1;
    [l, r] = check(m) ? [m + 1, r] : [l, m];
  }
  return l - 1;
};
```

## Most Beautiful Item for Each Query

https://leetcode.com/problems/most-beautiful-item-for-each-query/description/

```js
/
 * @param {number[][]} items
 * @param {number[]} queries
 * @return {number[]}
 */
const maximumBeauty = (items, queries) => {
  items.sort((x1, x2) => x1[0] - x2[0]);
  for (let i = 1; i < items.length; i++)
    items[i][1] = Math.max(items[i][1], items[i - 1][1]);
  let a = [];
  for (let i of queries) {
    let l = 0,
      r = items.length;
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = items[m][0] <= i ? [m + 1, r] : [l, m];
    }
    a.push(l ? items[l - 1][1] : 0);
  }
  return a;
};
```

```js
/
 * @param {number[][]} items
 * @param {number[]} queries
 * @return {number[]}
 */
const maximumBeauty = (items, queries) => {
  items.sort((x1, x2) => x1[0] - x2[0]);
  const qs = queries.map((q, i) => [q, i]);
  qs.sort((x1, x2) => x1[0] - x2[0]);
  let a = Array(queries.length);
  let i = 0,
    b = 0;
  for (let [q, id] of qs) {
    while (i < items.length && items[i][0] <= q) b = Math.max(items[i++][1], b);
    a[id] = b;
  }
  return a;
};
```

## Random Pick with Weight

https://neetcode.io/problems/random-pick-with-weight/question

```js
class Solution {
  /*
   * @param {number[]} w
   */
  constructor(w) {
    this.p = [];
    let s = 0;
    for (const i of w) {
      s += i;
      this.p.push(s);
    }
    this.total = s;
  }
  /*
   * @return {number}
   */
  pickIndex() {
    const target = 1 + Math.floor(Math.random() * this.total);
    let l = 0,
      r = this.p.length - 1;
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = this.p[m] < target ? [m + 1, r] : [l, m];
    }
    return l;
  }
}

/*
 * Your Solution object will be instantiated and called as such:
 * var obj = new Solution(w)
 * var param_1 = obj.pickIndex()
 */
```

## Search Suggestions System

https://leetcode.com/problems/search-suggestions-system/description/

```js
/
 * @param {string[]} products
 * @param {string} searchWord
 * @return {string[][]}
 */
const suggestedProducts = (products, searchWord) => {
  const n = searchWord.length,
    m = products.length;
  products.sort();
  let a = Array.from({ length: n }, () => Array());

  for (let i = 0; i < n; i++) {
    let b = searchWord.slice(0, i + 1),
      l = 0,
      r = m - 1;
    while (l < r) {
      let m = (l + r) >> 1;
      [l, r] = products[m] < b ? [m + 1, r] : [l, m];
    }
    let c = l;
    while (c < m && a[i].length < 3) {
      if (products[c].slice(0, i + 1) == b) a[i].push(products[c]);
      c++;
    }
  }
  return a;
};
```

## Count the Number of Fair Pairs

https://leetcode.com/problems/count-the-number-of-fair-pairs/description/

```js
/
 * @param {number[]} nums
 * @param {number} lower
 * @param {number} upper
 * @return {number}
 */
const countFairPairs = (nums, lower, upper) => {
  const fn = (nums, target, start) => {
    let l = start,
      r = nums.length;
    while (l < r) {
      const m = (l + r) >> 1;
      [l, r] = nums[m] < target ? [m + 1, r] : [l, m];
    }
    return l;
  };

  nums.sort((x1, x2) => x1 - x2);
  let a = 0;
  for (let i = 0; i < nums.length; i++) {
    a +=
      fn(nums, upper + 1 - nums[i], i + 1) - fn(nums, lower - nums[i], i + 1);
  }
  return a;
};
```

```js
/
 * @param {number[]} nums
 * @param {number} lower
 * @param {number} upper
 * @return {number}
 */
const countFairPairs = (nums, lower, upper) => {
  nums.sort((x1, x2) => x1 - x2);

  const fn = (x) => {
    let a = 0,
      l = 0,
      r = nums.length - 1;
    while (l < r)
      [l, r, a] = nums[l] + nums[r] < x ? [l + 1, r, a + r - l] : [l, r - 1, a];
    return a;
  };

  return fn(upper + 1) - fn(lower);
};
```

---

---

---

# Linked List

## Merge In Between Linked Lists

https://leetcode.com/problems/merge-in-between-linked-lists/description/

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} list1
 * @param {number} a
 * @param {number} b
 * @param {ListNode} list2
 * @return {ListNode}
 */
const mergeInBetween = (list1, a, b, list2) => {
  let n1 = list1;
  for (let i = 0; i < a - 1; i++) n1 = n1.next;
  let n2 = n1;
  for (let i = a - 1; i <= b; i++) n2 = n2.next;
  n1.next = list2;
  let n3 = list2;
  while (n3.next) n3 = n3.next;
  n3.next = n2;
  return list1;
};
```

## Merge Nodes in Between Zeros

https://leetcode.com/problems/merge-nodes-in-between-zeros/description/

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} head
 * @return {ListNode}
 */
const mergeNodes = (head) => {
  const a0 = new ListNode();
  let a = a0,
    b = 0,
    c = head.next;
  while (c) {
    if (c.val == 0) {
      a.next = new ListNode(b);
      a = a.next;
      b = 0;
    } else b += c.val;
    c = c.next;
  }
  return a0.next;
};
```

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} head
 * @return {ListNode}
 */
const mergeNodes = head=> {
    let a=head, b=head.next, c=0;
    while (b) {
        if (b.val== 0) {
            a=a.next=b;
            b.val=c;
            c=0;
        else c+=b.val;
        b=b.next;
    }
    a.next = null;
    return head.next;
}
```

## Find the Minimum and Maximum Number of Nodes Between Critical Points

https://leetcode.com/problems/find-the-minimum-and-maximum-number-of-nodes-between-critical-points/description/

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} head
 * @return {number[]}
 */
const nodesBetweenCriticalPoints = (head) => {
  let a0,
    a1,
    b = head,
    i = 0,
    c = Infinity;
  while (b.next.next) {
    const x1 = b.val,
      x2 = b.next.val,
      x3 = b.next.next.val;
    if ((x2 > x1 && x2 > x3) || (x2 < x1 && x2 < x3)) {
      if (a0 == undefined) a0 = a1 = i;
      else {
        c = Math.min(i - a1, c);
        a1 = i;
      }
    }
    b = b.next;
    i++;
  }
  return a0 == a1 ? [-1, -1] : [c, a1 - a0];
};
```

## Remove Nodes From Linked List

https://leetcode.com/problems/remove-nodes-from-linked-list/description/

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} head
 * @return {ListNode}
 */
const removeNodes = (head) => {
  let a = null;
  while (head) [head.next, a, head] = [a, head, head.next];
  let b = a.val,
    c = a;
  while (c && c.next) {
    if (c.next.val < b) c.next = c.next.next;
    else [b, c] = [c.next.val, c.next];
  }
  let d = null;
  while (a) [a.next, d, a] = [d, a, a.next];
  return d;
};
```

## Reorder Linked List -75 -150

https://neetcode.io/problems/reorder-linked-list/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /*
   * @param {ListNode} head
   * @return {void}
   */
  reorderList(head) {
    let n1 = head,
      n2 = head;
    while (n2 && n2.next) [n1, n2] = [n1.next, n2.next.next];
    let a2 = n1.next;
    n1.next = null;

    let a = null;
    while (a2) [a2.next, a, a2] = [a, a2, a2.next];
    a2 = a;

    let a1 = head;
    while (a2) {
      const b1 = a1.next,
        b2 = a2.next;
      [a1.next, a2.next] = [a2, b1];
      [a1, a2] = [b1, b2];
    }
  }
}
```

## Maximum Twin Sum of a Linked List

https://neetcode.io/problems/maximum-twin-sum-of-a-linked-list/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} head
   * @return {number}
   */
  pairSum(head) {
    let n1 = head,
      n2 = head;
    while (n2 && n2.next) [n1, n2] = [n1.next, n2.next.next];
    let a = null;
    while (n1) [n1.next, a, n1] = [a, n1, n1.next];
    let b = 0;
    while (a) {
      b = Math.max(head.val + a.val, b);
      [head, a] = [head.next, a.next];
    }
    return b;
  }
}
```

## Remove Nth Node From End of List -75 -150

https://neetcode.io/problems/remove-node-from-end-of-linked-list/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /*
   * @param {ListNode} head
   * @param {number} n
   * @return {ListNode}
   */
  removeNthFromEnd(head, n) {
    let n0 = new ListNode(0, head);
    let n1 = n0,
      n2 = n0;
    for (let i = 0; i <= n; i++) n2 = n2.next;
    while (n2) [n1, n2] = [n1.next, n2.next];
    n1.next = n1.next.next;
    return n0.next;
  }
}
```

```js
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /**
   * @param {ListNode} head
   * @param {number} n
   * @return {ListNode}
   */
  removeNthFromEnd(head, n) {
    let n1 = head,
      n2 = head;
    for (let i = 0; i < n; i++) n2 = n2.next;
    if (!n2) return head.next;
    while (n2.next) [n1, n2] = [n1.next, n2.next];
    n1.next = n1.next.next;
    return head;
  }
}
```

## Delete Nodes From Linked List Present in Array

https://leetcode.com/problems/delete-nodes-from-linked-list-present-in-array/description/

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {number[]} nums
 * @param {ListNode} head
 * @return {ListNode}
 */
const modifiedList = (nums, head) => {
  let a0 = new ListNode(),
    a = a0;
  const b = new Set(nums);
  while (head) {
    if (!b.has(head.val)) {
      a.next = head;
      a = a.next;
    }
    head = head.next;
  }
  a.next = null;
  return a0.next;
};
```

## Swapping Nodes in a Linked List

https://leetcode.com/problems/swapping-nodes-in-a-linked-list/description/

```js
/*
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/*
 * @param {ListNode} head
 * @param {number} k
 * @return {ListNode}
 */
const swapNodes = (head, k) => {
  let n1 = (n2 = head);
  for (let i = 1; i < k; i++) n1 = n1.next;
  let n3 = n1;
  while (n3.next) [n2, n3] = [n2.next, n3.next];
  [n1.val, n2.val] = [n2.val, n1.val];
  return head;
};
```

## Copy Linked List with Random Pointer -150

https://neetcode.io/problems/copy-linked-list-with-random-pointer/question

```js
// class Node {
//   constructor(val, next = null, random = null) {
//       this.val = val;
//       this.next = next;
//       this.random = random;
//   }
// }

class Solution {
  /*
   * @param {Node} head
   * @return {Node}
   */
  copyRandomList(head) {
    if (!head) return null;
    let a = head;
    while (a) {
      a.next = new Node(a.val, a.next);
      a = a.next.next;
    }
    a = head;
    while (a) {
      if (a.random) a.next.random = a.random.next;
      a = a.next.next;
    }
    const b = new Node();
    let c = b;
    a = head;
    while (a) {
      c = c.next = a.next;
      a = a.next = a.next.next;
    }
    return b.next;
  }
}
```

```js
// class Node {
//   constructor(val, next = null, random = null) {
//       this.val = val;
//       this.next = next;
//       this.random = random;
//   }
// }

class Solution {
  /*
   * @param {Node} head
   * @return {Node}
   */
  copyRandomList(head) {
    let a0 = new Map();
    a0.set(null, null);
    let n = head;
    while (n) {
      a0.set(n, new Node(n.val));
      n = n.next;
    }
    n = head;
    while (n) {
      const a = a0.get(n);
      [a.next, a.random, n] = [a0.get(n.next), a0.get(n.random), n.next];
    }
    return a0.get(head);
  }
}
```

## Design Linked List

https://neetcode.io/problems/design-linked-list/question

```js
class ListNode {
  constructor(val = 0) {
    this.val = val;
    this.prev = null;
    this.next = null;
  }
}

class MyLinkedList {
  constructor() {
    this.head = new ListNode(); // dummy head
    this.tail = new ListNode(); // dummy tail
    this.head.next = this.tail;
    this.tail.prev = this.head;
    this.size = 0;
  }

  getNode(index) {
    if (index < 0 || index >= this.size) return null;

    let cur;
    if (index < this.size / 2) {
      cur = this.head.next;
      while (index--) cur = cur.next;
    } else {
      cur = this.tail.prev;
      for (let i = this.size - 1; i > index; i--) cur = cur.prev;
    }
    return cur;
  }

  get(index) {
    const node = this.getNode(index);
    return node ? node.val : -1;
  }

  addAtHead(val) {
    this.addAfter(this.head, new ListNode(val));
  }

  addAtTail(val) {
    this.addAfter(this.tail.prev, new ListNode(val));
  }

  addAtIndex(index, val) {
    if (index < 0 || index > this.size) return;

    const next = index === this.size ? this.tail : this.getNode(index);

    const prev = next.prev;
    const node = new ListNode(val);

    prev.next = node;
    node.prev = prev;
    node.next = next;
    next.prev = node;

    this.size++;
  }

  deleteAtIndex(index) {
    const node = this.getNode(index);
    if (!node) return;

    node.prev.next = node.next;
    node.next.prev = node.prev;

    this.size--;
  }

  addAfter(prev, node) {
    const next = prev.next;

    prev.next = node;
    node.prev = prev;
    node.next = next;
    next.prev = node;

    this.size++;
  }
}
```

```js
class ListNode {
  constructor(val = 0, next = null) {
    this.val = val;
    this.next = next;
  }
}

class MyLinkedList {
  constructor() {
    this.head = new ListNode(); // dummy
    this.size = 0;
  }

  /*
   * @param {number} index
   * @return {ListNode|null}
   */
  getPrev(index) {
    if (index < 0 || index > this.size) return null;

    let cur = this.head;
    while (index--) cur = cur.next;

    return cur;
  }

  /*
   * @param {number} index
   * @return {number}
   */
  get(index) {
    if (index < 0 || index >= this.size) return -1;

    return this.getPrev(index).next.val;
  }

  /*
   * @param {number} val
   * @return {void}
   */
  addAtHead(val) {
    this.addAtIndex(0, val);
  }

  /*
   * @param {number} val
   * @return {void}
   */
  addAtTail(val) {
    this.addAtIndex(this.size, val);
  }

  /*
   * @param {number} index
   * @param {number} val
   * @return {void}
   */
  addAtIndex(index, val) {
    const prev = this.getPrev(index);
    if (!prev) return;

    prev.next = new ListNode(val, prev.next);
    this.size++;
  }

  /*
   * @param {number} index
   * @return {void}
   */
  deleteAtIndex(index) {
    if (index < 0 || index >= this.size) return;

    const prev = this.getPrev(index);
    prev.next = prev.next.next;
    this.size--;
  }
}
```

## Design Browser History

https://neetcode.io/problems/design-browser-history/question

```js
class Node {
  constructor(url) {
    this.url = url;
    this.prev = null;
    this.next = null;
  }
}

class BrowserHistory {
  /*
   * @constructor
   * @param {string} homepage
   */
  constructor(homepage) {
    this.cur = new Node(homepage);
  }

  /*
   * @param {string} url
   * @return {void}
   */
  visit(url) {
    const node = new Node(url);

    this.cur.next = node;
    node.prev = this.cur;
    this.cur = node;
  }

  /*
   * @param {number} steps
   * @return {string}
   */
  back(steps) {
    while (steps-- && this.cur.prev) this.cur = this.cur.prev;

    return this.cur.url;
  }

  /*
   * @param {number} steps
   * @return {string}
   */
  forward(steps) {
    while (steps-- && this.cur.next) this.cur = this.cur.next;

    return this.cur.url;
  }
}
```

## Add Two Numbers -150

https://neetcode.io/problems/add-two-numbers/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /*
   * @param {ListNode} l1
   * @param {ListNode} l2
   * @return {ListNode}
   */
  addTwoNumbers(l1, l2) {
    let a0 = l1,
      a = null,
      b = 0;
    while (l1 || l2) {
      if (!l1) [a.next, l1, l2] = [l2, l2, null];
      const c = l1.val + (l2 ? l2.val : 0) + b;
      l1.val = c % 10;
      b = (c / 10) | 0;
      a = l1;
      l1 = l1.next;
      if (l2) l2 = l2.next;
    }
    if (b) a.next = new ListNode(1);
    return a0;
  }
}
```

## Add Two Numbers II

https://neetcode.io/problems/add-two-numbers-ii/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /*
   * @param {ListNode} l1
   * @param {ListNode} l2
   * @return {ListNode}
   */
  addTwoNumbers(l1, l2) {
    let a1 = 0n,
      a2 = 0n;
    while (l1) [a1, l1] = [a1 * 10n + BigInt(l1.val), l1.next];
    while (l2) [a2, l2] = [a2 * 10n + BigInt(l2.val), l2.next];
    let a = a1 + a2;
    if (a == 0n) return new ListNode(0);
    let b = new ListNode(),
      c = b;
    const d = a.toString();
    for (let i of d) b = b.next = new ListNode(Number(i));
    return c.next;
  }
}
```

## Find the Duplicate Number -150

https://neetcode.io/problems/find-duplicate-integer/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  findDuplicate(nums) {
    const a = new Set();
    for (let i of nums) {
      if (a.has(i)) return i;
      a.add(i);
    }
  }
}
```

```js
class Solution {
  findDuplicate(nums) {
    let a1 = nums[0],
      a2 = nums[nums[0]];
    while (a1 != a2) [a1, a2] = [nums[a1], nums[nums[a2]]];
    a1 = 0;
    while (a1 != a2) [a1, a2] = [nums[a1], nums[a2]];
    return a1;
  }
}
```

## Swap Nodes in Pairs

https://leetcode.com/problems/swap-nodes-in-pairs/description/

```js
/*
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/*
 * @param {ListNode} head
 * @return {ListNode}
 */
const swapPairs = (head) => {
  if (!head || !head.next) return head;
  let n1 = head,
    n2 = head.next;
  while (n2) {
    [n1.val, n2.val] = [n2.val, n1.val];
    n1 = n1.next.next;
    if (!n1) break;
    n2 = n2.next.next;
  }
  return head;
};
```

```js
/*
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/*
 * @param {ListNode} head
 * @return {ListNode}
 */
const swapPairs = (head) => {
  let a0 = new ListNode(0, head),
    a = a0;
  while (a.next && a.next.next) {
    const a1 = a.next,
      a2 = a.next.next;
    [a1.next, a2.next, a.next] = [a2.next, a1, a2];
    a = a1;
  }
  return a0.next;
};
```

## Sort List

https://leetcode.com/problems/sort-list/description/

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} head
 * @return {ListNode}
 */
const sortList = (head) => {
  if (!head || !head.next) return head;
  let n1 = head,
    n2 = head.next;
  while (n2 && n2.next) [n1, n2] = [n1.next, n2.next.next];
  const a = n1.next;
  n1.next = null;
  return merge(sortList(head), sortList(a));
};

const merge = (a, b) => {
  const c = new ListNode();
  let d = c;
  while (a && b) {
    [d.next, a, b] = a.val < b.val ? [a, a.next, b] : [b, a, b.next];
    d = d.next;
  }
  d.next = a || b;
  return c.next;
};
```

## Partition List

https://leetcode.com/problems/partition-list/description/

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} head
 * @param {number} x
 * @return {ListNode}
 */
const partition = (head, x) => {
  let n1 = new ListNode(),
    n10 = n1;
  let n2 = new ListNode(),
    n20 = n2;
  let a = head;
  while (a) {
    const a0 = a.next;
    a.next = null;
    if (a.val < x) n1 = n1.next = a;
    else n2 = n2.next = a;
    a = a0;
  }
  n1.next = n20.next;
  return n10.next;
};
```

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} head
 * @param {number} x
 * @return {ListNode}
 */
const partition = (head, x) => {
  let a0 = new ListNode(0, head),
    a = a0,
    c = head;
  let b0 = new ListNode(),
    b = b0;
  while (c) {
    if (c.val < x) [a, c] = [c, c.next];
    else {
      a.next = c.next;
      b = b.next = c;
      c = a.next;
      b.next = null;
    }
  }
  a.next = b0.next;
  return a0.next;
};
```

## Rotate List

https://neetcode.io/problems/rotate-list/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} head
   * @param {number} k
   * @return {ListNode}
   */
  rotateRight(head, k) {
    if (!head || !head.next) return head;
    let a = head,
      b = 1;
    while (a.next) [a, b] = [a.next, b + 1];
    k = b - (k % b); // right rotation
    //k%=b; // left rotation
    if (k == 0) return head;
    a.next = head;
    a = head;
    while (--k) a = a.next;
    const c = a.next;
    a.next = null;
    return c;
  }
}
```

## Reverse Linked List II

https://neetcode.io/problems/reverse-linked-list-ii/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} head
   * @param {number} left
   * @param {number} right
   * @return {ListNode}
   */
  reverseBetween(head, left, right) {
    if (!head || left == right) return head;
    const a0 = new ListNode(0, head);
    let a = a0;
    for (let i = 1; i < left; i++) a = a.next;
    let b = a.next;
    for (let i = left; i < right; i++) {
      const c = b.next;
      [b.next, c.next, a.next] = [c.next, a.next, c];
    }
    return a0.next;
  }
}
```

## Design Circular Queue

https://neetcode.io/problems/design-circular-queue/question

```js
class MyCircularQueue {
  /*
   * @param {number} k
   */
  constructor(k) {
    this.arr = Array(k);
    this.k = k;
    this.f = 0;
    this.r = -1;
    this.n = 0;
  }

  /*
   * @param {number} value
   * @return {boolean}
   */
  enQueue(value) {
    if (this.n == this.k) return false;
    this.r = (this.r + 1) % this.k;
    this.arr[this.r] = value;
    this.n++;
    return true;
  }

  /*
   * @return {boolean}
   */
  deQueue() {
    if (!this.n) return false;
    this.f = (this.f + 1) % this.k;
    this.n--;
    return true;
  }

  /
   * @return {number}
   */
  Front() {
    if (!this.n) return -1;
    return this.arr[this.f];
  }

  /*
   * @return {number}
   */
  Rear() {
    if (!this.n) return -1;
    return this.arr[this.r];
  }

  /*
   * @return {boolean}
   */
  isEmpty() {
    return !this.n;
  }

  /*
   * @return {boolean}
   */
  isFull() {
    return this.n == this.k;
  }
}

/*
 * Your MyCircularQueue object will be instantiated and called as such:
 * var obj = new MyCircularQueue(k)
 * var param_1 = obj.enQueue(value)
 * var param_2 = obj.deQueue()
 * var param_3 = obj.Front()
 * var param_4 = obj.Rear()
 * var param_5 = obj.isEmpty()
 * var param_6 = obj.isFull()
 */
```

## Insertion Sort List

https://neetcode.io/problems/insertion-sort-list/question

```js
/*
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /*
   * @param {ListNode} head
   * @return {ListNode}
   */
  insertionSortList(head) {
    if (!head || !head.next) return head;
    const a0 = new ListNode();
    let a = head;
    while (a) {
      const b = a.next;
      let c = a0;
      while (c.next && c.next.val < a.val) c = c.next;
      a.next = c.next;
      c.next = a;
      a = b;
    }
    return a0.next;
  }
}
```

## Split Linked List in Parts

https://leetcode.com/problems/split-linked-list-in-parts/description/

```js
/*
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * @param {ListNode} head
 * @param {number} k
 * @return {ListNode[]}
 */
const splitListToParts = (head, k) => {
  let a = head,
    b = [],
    n = 0;
  while (a) [a, n] = [a.next, n + 1];
  ((a = head), (k1 = k));
  for (let i = 0; i < k; i++) {
    const c = Math.ceil(n / k1--);
    n = n - c;
    const a0 = a;
    for (let i = 1; i < c; i++) a = a.next;
    if (c) {
      const d = a.next;
      a.next = null;
      a = d;
    }
    b.push(a0);
  }
  return b;
};
```

## LRU Cache -150

https://neetcode.io/problems/lru-cache/question

```js
class Node {
  constructor(key, val) {
    this.key = key;
    this.val = val;
    this.prev = null;
    this.next = null;
  }
}

class LRUCache {
  /*
   * @param {number} capacity
   */
  constructor(capacity) {
    this.capacity = capacity;
    this.cache = new Map();
    this.left = new Node(0, 0); // LRU dummy
    this.right = new Node(0, 0); // MRU dummy
    this.left.next = this.right;
    this.right.prev = this.left;
  }
  remove(node) {
    node.prev.next = node.next;
    node.next.prev = node.prev;
  }

  insert(node) {
    node.prev = this.right.prev;
    node.next = this.right;
    this.right.prev.next = node;
    this.right.prev = node;
  }

  /
   * @param {number} key
   * @return {number}
   */
  get(key) {
    if (!this.cache.has(key)) return -1;
    const node = this.cache.get(key);
    this.remove(node);
    this.insert(node);
    return node.val;
  }

  /*
   * @param {number} key
   * @param {number} value
   * @return {void}
   */
  put(key, value) {
    if (this.cache.has(key)) {
      const node = this.cache.get(key);
      this.remove(node);
      node.val = value;
      this.insert(node);
      return;
    }

    const node = new Node(key, value);
    this.cache.set(key, node);
    this.insert(node);

    if (this.cache.size > this.capacity) {
      const lru = this.left.next;
      this.remove(lru);
      this.cache.delete(lru.key);
    }
  }
}
```

```js
class LRUCache {
  /*
   * @param {number} capacity
   */
  constructor(capacity) {
    this.capacity = capacity;
    this.map = new Map();
  }

  /*
   * @param {number} key
   * @return {number}
   */
  get(key) {
    if (!this.map.has(key)) return -1;
    const value = this.map.get(key);
    this.map.delete(key);
    this.map.set(key, value);
    return value;
  }

  /*
   * @param {number} key
   * @param {number} value
   * @return {void}
   */
  put(key, value) {
    if (this.map.has(key)) this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.capacity) {
      const oldest = this.map.keys().next().value;
      this.map.delete(oldest);
    }
  }
}
```

---

---

---

# Trees

## Create Binary Tree From Descriptions

https://leetcode.com/problems/create-binary-tree-from-descriptions/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {number[][]} descriptions
 * @return {TreeNode}
 */
const createBinaryTree = (descriptions) => {
  let a = {},
    b = new Set();
  for (let [p, c, isL] of descriptions) {
    a[p] ??= new TreeNode(p);
    a[c] ??= new TreeNode(c);
    if (isL) a[p].left = a[c];
    else a[p].right = a[c];
    b.add(c);
  }
  for (let [p] of descriptions) if (!b.has(p)) return a[p];
};
```

## Populating Next Right Pointers In Each Node

https://neetcode.io/problems/populating-next-right-pointers-in-each-node/question

```js
/*
 * Definition for a binary tree node.
 * class Node {
 *     constructor(val = 0, left = null, right = null, next = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /*
   * @param {Node} root
   * @return {Node}
   */
  connect(root) {
    if (!root) return null;
    let q = [root];
    while (q.length) {
      const a = q.length;
      for (let i = 0; i < a; i++) {
        const n = q.shift();
        if (i < a - 1) n.next = q[0];
        if (n.left) q.push(n.left);
        if (n.right) q.push(n.right);
      }
    }
    return root;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class Node {
 *     constructor(val = 0, left = null, right = null, next = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *         this.next = next;
 *     }
 * }
 */

class Solution {
  /*
   * @param {Node} root
   * @return {Node}
   */
  connect(root) {
    if (!root) return null;
    let n = root;
    while (n.left) {
      let a = n;
      while (a) {
        a.left.next = a.right;
        if (a.next) a.right.next = a.next.left;
        a = a.next;
      }
      n = n.left;
    }
    return root;
  }
}
```

## Constructing String from Binary Tree

https://leetcode.com/problems/construct-string-from-binary-tree/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {string}
 */
const tree2str = (root) => {
  const dfs = (n) => {
    if (!n) return "";
    if (!n.left && !n.right) return n.val + "";
    if (!n.left) return n.val + "()(" + dfs(n.right) + ")";
    if (!n.right) return n.val + "(" + dfs(n.left) + ")";
    return n.val + "(" + dfs(n.left) + ")(" + dfs(n.right) + ")";
  };
  return dfs(root);
};
```

## Lowest Common Ancestor of a Binary Tree

https://neetcode.io/problems/lowest-common-ancestor-of-a-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * function TreeNode(val) {
 *     this.val = val;
 *     this.left = this.right = null;
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {TreeNode} p
   * @param {TreeNode} q
   * @return {TreeNode}
   */
  lowestCommonAncestor(root, p, q) {
    const dfs = (n, a, b) => {
      if (!n) return null;
      b.push(n);
      if (n === a) return [...b];
      const l = dfs(n.left, a, b);
      if (l) return l;
      const r = dfs(n.right, a, b);
      if (r) return r;
      b.pop();
      return null;
    };
    const b1 = dfs(root, p, []);
    const b2 = dfs(root, q, []);
    let c = root;
    for (let i = 0; i < Math.min(b1.length, b2.length); i++) {
      if (b1[i] !== b2[i]) break;
      c = b1[i];
    }
    return c;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * function TreeNode(val) {
 *     this.val = val;
 *     this.left = this.right = null;
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {TreeNode} p
   * @param {TreeNode} q
   * @return {TreeNode}
   */
  lowestCommonAncestor(root, p, q) {
    if (!root || root === p || root === q) return root;
    const l = this.lowestCommonAncestor(root.left, p, q);
    const r = this.lowestCommonAncestor(root.right, p, q);
    if (l && r) return root;
    return l || r;
  }
}
```

## Lowest Common Ancestor of a Binary Tree III

https://neetcode.io/problems/lowest-common-ancestor-of-a-binary-tree-iii/question

```js
/*
 * // Definition for a Node.
 * function Node(val) {
 *    this.val = val;
 *    this.left = null;
 *    this.right = null;
 *    this.parent = null;
 * }
 */
class Solution {
  /*
   * @param {Node} p
   * @param {Node} q
   * @return {Node}
   */
  lowestCommonAncestor(p, q) {
    let a = p,
      b = q;
    while (a !== b) {
      a = a ? a.parent : q;
      b = b ? b.parent : p;
    }
    return a;
  }
}
```

```js
/*
 * // Definition for a Node.
 * function Node(val) {
 *    this.val = val;
 *    this.left = null;
 *    this.right = null;
 *    this.parent = null;
 * }
 */
class Solution {
  /*
   * @param {Node} p
   * @param {Node} q
   * @return {Node}
   */
  lowestCommonAncestor(p, q) {
    let a = new Set();
    while (p) {
      a.add(p);
      p = p.parent;
    }
    while (q) {
      if (a.has(q)) return q;
      q = q.parent;
    }
  }
}
```

## Lowest Common Ancestor in Binary Search Tree -75 -150

https://neetcode.io/problems/lowest-common-ancestor-in-binary-search-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @param {TreeNode} p
   * @param {TreeNode} q
   * @return {TreeNode}
   */
  lowestCommonAncestor(root, p, q) {
    while (root) {
      if (p.val < root.val && q.val < root.val) root = root.left;
      else if (p.val > root.val && q.val > root.val) root = root.right;
      else return root;
    }
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @param {TreeNode} p
   * @param {TreeNode} q
   * @return {TreeNode}
   */
  lowestCommonAncestor(root, p, q) {
    if (p.val < root.val && q.val < root.val)
      return this.lowestCommonAncestor(root.left, p, q);
    if (p.val > root.val && q.val > root.val)
      return this.lowestCommonAncestor(root.right, p, q);
    return root;
  }
}
```

## Insert into a Binary Search Tree

https://neetcode.io/problems/insert-into-a-binary-search-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {number} val
   * @return {TreeNode}
   */
  insertIntoBST(root, val) {
    if (!root) return new TreeNode(val);
    let n = root;
    while (n) {
      if (val < n.val) {
        if (!n.left) {
          n.left = new TreeNode(val);
          break;
        }
        n = n.left;
      } else {
        if (!n.right) {
          n.right = new TreeNode(val);
          break;
        }
        n = n.right;
      }
    }
    return root;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {number} val
   * @return {TreeNode}
   */
  insertIntoBST(root, val) {
    if (!root) return new TreeNode(val);
    if (val < root.val) root.left = this.insertIntoBST(root.left, val);
    else root.right = this.insertIntoBST(root.right, val);
    return root;
  }
}
```

## Delete Node in a BST

https://neetcode.io/problems/delete-node-in-a-bst/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {number} key
   * @return {TreeNode}
   */
  deleteNode(root, key) {
    if (!root) return root;
    if (key < root.val) root.left = this.deleteNode(root.left, key);
    else if (key > root.val) root.right = this.deleteNode(root.right, key);
    else {
      if (!root.left) return root.right;
      else if (!root.right) return root.left;
      let n = root.right;
      while (n.left) n = n.left;
      root.val = n.val;
      root.right = this.deleteNode(root.right, root.val);
    }
    return root;
  }
}
```

## Binary Tree Level Order Traversal -75 -150

https://neetcode.io/problems/level-order-traversal-of-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[][]}
   */
  levelOrder(root) {
    if (!root) return [];
    let a = [],
      q = [root];
    while (q.length) {
      let b = [],
        q1 = [];
      for (let i of q) {
        b.push(i.val);
        if (i.left) q1.push(i.left);
        if (i.right) q1.push(i.right);
      }
      q = q1;
      a.push(b);
    }
    return a;
  }
}
```

## Binary Tree Right Side View -150

https://neetcode.io/problems/binary-tree-right-side-view/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[]}
   */
  rightSideView(root) {
    if (!root) return [];
    let a = [],
      q = [root];
    while (q.length) {
      a.push(q.at(-1).val);
      let q1 = [];
      for (let i of q) {
        if (i.left) q1.push(i.left);
        if (i.right) q1.push(i.right);
      }
      q = q1;
    }
    return a;
  }
}
```

## Reverse Odd Levels of Binary Tree

https://leetcode.com/problems/reverse-odd-levels-of-binary-tree/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {TreeNode}
 */
const reverseOddLevels = (root) => {
  let a = [root],
    b = 0;
  while (a.length) {
    if (b & 1) {
      const c = a.length - 1;
      for (let i = 0; i < a.length / 2; i++)
        [a[i].val, a[c - i].val] = [a[c - i].val, a[i].val];
    }
    if (!a[0].left) break;
    let a1 = [];
    for (let i of a) {
      a1.push(i.left);
      a1.push(i.right);
      // if(i.left) a1.push(i.left);
      // if(i.right) a1.push(i.right);
    }
    a = a1;
    b++;
  }
  return root;
};
```

## Minimum Number of Operations to Sort a Binary Tree by Level

https://leetcode.com/problems/minimum-number-of-operations-to-sort-a-binary-tree-by-level/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {number}
 */
const minimumOperations = (root) => {
  let a = 0,
    b = [root];
  while (b.length) {
    a += minSwap(b.map((x) => x.val));
    let b1 = [];
    for (const i of b) {
      if (i.left) b1.push(i.left);
      if (i.right) b1.push(i.right);
    }
    b = b1;
  }
  return a;
};

const minSwap = (arr) => {
  const sorted = [...arr].sort((x1, x2) => x1 - x2);
  const pos = new Map();
  for (let i = 0; i < arr.length; i++) pos.set(arr[i], i);
  let a = 0;
  for (let i = 0; i < arr.length; i++) {
    while (arr[i] !== sorted[i]) {
      a++;
      const j = pos.get(sorted[i]);
      pos.set(arr[i], j);
      pos.set(arr[j], i);
      [arr[i], arr[j]] = [arr[j], arr[i]];
    }
  }
  return a;
};
```

## Kth Largest Sum in a Binary Tree

https://leetcode.com/problems/kth-largest-sum-in-a-binary-tree/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @param {number} k
 * @return {number}
 */
const kthLargestLevelSum = (root, k) => {
  let a = [root],
    b = 0,
    c = [];
  while (b < a.length) {
    let d = 0;
    const e = a.length - b;
    for (let i = 0; i < e; i++) {
      let n = a[b++];
      d += n.val;
      if (n.left) a.push(n.left);
      if (n.right) a.push(n.right);
    }
    c.push(d);
  }
  if (c.length < k) return -1;
  c.sort((x1, x2) => x2 - x1);
  return c[k - 1];
};
```

## Cousins in Binary Tree II

https://leetcode.com/problems/cousins-in-binary-tree-ii/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {TreeNode}
 */
const replaceValueInTree = (root) => {
  let a = [],
    q = [root];
  while (q.length) {
    let b = 0,
      d = q.length;
    for (let i = 0; i < d; i++) {
      const n = q.shift();
      b += n.val;
      if (n.left) q.push(n.left);
      if (n.right) q.push(n.right);
    }
    a.push(b);
  }
  ((q = [root]), (b = 0), (root.val = 0));
  while (q.length) {
    const d = q.length;
    for (let i = 0; i < d; i++) {
      const n = q.shift();
      let c = 0;
      if (n.left) c += n.left.val;
      if (n.right) c += n.right.val;
      if (n.left) {
        n.left.val = a[b + 1] - c;
        q.push(n.left);
      }
      if (n.right) {
        n.right.val = a[b + 1] - c;
        q.push(n.right);
      }
    }
    b++;
  }
  return root;
};
```

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */

/
 * @param {TreeNode} root
 * @return {TreeNode}
 */
const replaceValueInTree = (root) => {
  let a = [],
    q = [root],
    i = 0;
  while (i < q.length) {
    const d = q.length - i;
    let b = 0;
    for (let ii = 0; ii < d; ii++) {
      const n = q[i++];
      b += n.val;
      if (n.left) q.push(n.left);
      if (n.right) q.push(n.right);
    }
    a.push(b);
  }
  ((q = [root]), (i = 0));
  let b = 0;
  root.val = 0;
  while (i < q.length) {
    const d = q.length - i;
    for (let ii = 0; ii < d; ii++) {
      const n = q[i++];
      let c = 0;
      if (n.left) c += n.left.val;
      if (n.right) c += n.right.val;
      if (n.left) {
        n.left.val = a[b + 1] - c;
        q.push(n.left);
      }
      if (n.right) {
        n.right.val = a[b + 1] - c;
        q.push(n.right);
      }
    }
    b++;
  }
  return root;
};
```

## Linked List in Binary Tree

https://leetcode.com/problems/linked-list-in-binary-tree/description/

```js
/
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {ListNode} head
 * @param {TreeNode} root
 * @return {boolean}
 */
const isSubPath = (head, root) => {
  const fn = (list, node) => {
    if (!list) return true;
    if (!node) return false;
    if (list.val !== node.val) return false;
    return fn(list.next, node.left) || fn(list.next, node.right);
  };

  if (!root) return false;
  return (
    fn(head, root) || isSubPath(head, root.left) || isSubPath(head, root.right)
  );
};
```

## Minimum Time to Collect All Apples in a Tree

https://neetcode.io/problems/minimum-time-to-collect-all-apples-in-a-tree/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} edges
   * @param {boolean[]} hasApple
   * @return {number}
   */
  minTime(n, edges, hasApple) {
    let a = Array(n)
      .fill()
      .map((x) => Array());
    for (let [p, c] of edges) {
      a[p].push(c);
      a[c].push(p);
    }
    const dfs = (cur, par) => {
      let b = 0;
      for (let i of a[cur]) {
        if (i == par) continue;
        let c = dfs(i, cur);
        if (c || hasApple[i]) b += 2 + c;
      }
      return b;
    };
    return dfs(0, -1);
  }
}
```

## Binary Tree Zigzag Level Order Traversal

https://neetcode.io/problems/binary-tree-zigzag-level-order-traversal/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[][]}
   */
  zigzagLevelOrder(root) {
    if (!root) return [];
    let a = [],
      q = [root],
      i = 0;
    while (i < q.length) {
      let b = [],
        c = q.length - i;
      for (let ii = 0; ii < c; ii++) {
        const n = q[i++];
        b.push(n.val);
        if (n.left) q.push(n.left);
        if (n.right) q.push(n.right);
      }
      if (a.length & 1) b.reverse();
      a.push(b);
    }
    return a;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number[][]}
   */
  zigzagLevelOrder(root) {
    if (!root) return [];
    let a = [],
      q = [root];
    while (q.length) {
      let b = [],
        c = q.length;
      for (let i = 0; i < c; i++) {
        const n = q.shift();
        b.push(n.val);
        if (n.left) q.push(n.left);
        if (n.right) q.push(n.right);
      }
      if (a.length & 1) b.reverse();
      a.push(b);
    }
    return a;
  }
}
```

## Construct Quad Tree

https://neetcode.io/problems/construct-quad-tree/question

```js
/*
 * // Definition for a QuadTree node.
 * class Node {
 *     constructor(val,isLeaf,topLeft,topRight,bottomLeft,bottomRight) {
 *         this.val = val;
 *         this.isLeaf = isLeaf;
 *         this.topLeft = topLeft;
 *         this.topRight = topRight;
 *         this.bottomLeft = bottomLeft;
 *         this.bottomRight = bottomRight;
 *     }
 * }
 */

class Solution {
  /*
   * @param {number[][]} grid
   * @return {Node}
   */
  construct(grid) {
    const dfs = (n, r, c) => {
      let a = true;
      for (let i = 0; i < n && a; i++) {
        for (let j = 0; j < n; j++) {
          if (grid[r][c] != grid[r + i][c + j]) {
            a = false;
            break;
          }
        }
      }
      if (a) return new Node(grid[r][c] == 1, true);
      n /= 2;
      return new Node(
        true,
        false,
        dfs(n, r, c),
        dfs(n, r, c + n),
        dfs(n, r + n, c),
        dfs(n, r + n, c + n),
      );
    };
    return dfs(grid.length, 0, 0);
  }
}
```

## Find Duplicate Subtrees

https://leetcode.com/problems/find-duplicate-subtrees/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {TreeNode[]}
 */
const findDuplicateSubtrees = (root) => {
  let a = {},
    b = [];
  const dfs = (n) => {
    if (!n) return "null";
    let c = n.val + "," + dfs(n.left) + "," + dfs(n.right);
    a[c] = (a[c] ?? 0) + 1;
    if (a[c] == 2) b.push(n);
    return c;
  };
  dfs(root);
  return b;
};
```

## Check Completeness of a Binary Tree

https://neetcode.io/problems/check-completeness-of-a-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {boolean}
   */
  isCompleteTree(root) {
    let q = [root],
      i = 0;
    while (i < q.length) {
      const n = q[i++];
      if (n) {
        q.push(n.left);
        q.push(n.right);
      } else {
        while (i < q.length) {
          if (q[i++]) return false;
        }
      }
    }
    return true;
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {boolean}
   */
  isCompleteTree(root) {
    let q = [root];
    while (q.length) {
      const n = q.shift();
      if (n) {
        q.push(n.left);
        q.push(n.right);
      } else {
        while (q.length) {
          if (q.shift()) return false;
        }
      }
    }
    return true;
  }
}
```

## Construct Binary Tree from Inorder and Postorder Traversal -75

https://neetcode.io/problems/construct-binary-tree-from-inorder-and-postorder-traversal/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {number[]} inorder
   * @param {number[]} postorder
   * @return {TreeNode}
   */
  buildTree(inorder, postorder) {
    let a = new Map();
    for (let i = 0; i < inorder.length; i++) a.set(inorder[i], i);
    let b = postorder.length - 1;
    function dfs(l, r) {
      if (l > r) return null;
      let root = new TreeNode(postorder[b--]);
      let m = a.get(root.val);
      root.right = dfs(m + 1, r);
      root.left = dfs(l, m - 1);
      return root;
    }
    return dfs(0, inorder.length - 1);
  }
}
```

## Maximum Width of Binary Tress

https://leetcode.com/problems/maximum-width-of-binary-tree/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {number}
 */
const widthOfBinaryTree = (root) => {
  let a = 0,
    q = [[root, 0]],
    b = 0;
  while (b < q.length) {
    const size = q.length - b;
    const offset = q[b][1];
    let l = 0,
      r = 0;
    for (let i = 0; i < size; i++) {
      let [n, idx] = q[b++];
      idx -= offset;
      if (i == 0) l = idx;
      if (i == size - 1) r = idx;
      if (n.left) q.push([n.left, idx * 2]);
      if (n.right) q.push([n.right, idx * 2 + 1]);
    }
    a = Math.max(a, r - l + 1);
  }
  return a;
};
```

## Time Needed to Inform all Employees

https://leetcode.com/problems/time-needed-to-inform-all-employees/description/

```js
/
 * @param {number} n
 * @param {number} headID
 * @param {number[]} manager
 * @param {number[]} informTime
 * @return {number}
 */
const numOfMinutes = function (n, headID, manager, informTime) {
  let a = Array(n)
    .fill()
    .map((x) => Array());
  for (let i = 0; i < n; i++) {
    if (manager[i] != -1) a[manager[i]].push(i);
  }
  let b = 0,
    q = [[headID, 0]];
  while (q.length) {
    const [i, t] = q.shift();
    b = Math.max(t, b);
    for (let c of a[i]) q.push([c, t + informTime[i]]);
  }
  return b;
};
```

## Count Good Nodes in Binary Tree -150

https://neetcode.io/problems/count-good-nodes-in-binary-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {number}
   */
  goodNodes(root) {
    const dfs = (n, a) => {
      if (!n) return 0;
      let b = n.val < a ? 0 : 1;
      a = Math.max(n.val, a);
      b += dfs(n.left, a);
      b += dfs(n.right, a);
      return b;
    };
    return dfs(root, root.val);
  }
}
```

## Validate Binary Search Tree -75 -150

https://neetcode.io/problems/valid-binary-search-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @return {boolean}
   */
  isValidBST(root) {
    const dfs = (n, l, r) => {
      if (!n) return true;
      if (n.val <= l || n.val >= r) return false;
      return dfs(n.left, l, n.val) && dfs(n.right, n.val, r);
    };
    return dfs(root, -Infinity, Infinity);
  }
}
```

## Kth Smallest Integer in BST -75 -150

https://neetcode.io/problems/kth-smallest-integer-in-bst/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {TreeNode} root
   * @param {number} k
   * @return {number}
   */
  kthSmallest(root, k) {
    let a = 0,
      b = [],
      c = root;
    while (c || b.length) {
      while (c) {
        b.push(c);
        c = c.left;
      }
      c = b.pop();
      a += 1;
      if (a == k) return c.val;
      c = c.right;
    }
  }
}
```

## Recover Binary Search Tree

https://neetcode.io/problems/recover-binary-search-tree/question

```js
/*
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {void} Do not return anything, modify root in-place instead.
   */
  recoverTree(root) {
    const a = [];
    let n = root,
      n0 = null,
      n1 = null,
      n2 = null;
    while (a.length || n) {
      while (n) {
        a.push(n);
        n = n.left;
      }
      n = a.pop();
      if (n0 && n0.val > n.val) {
        if (!n1) n1 = n0;
        n2 = n;
      }
      n0 = n;
      n = n.right;
    }
    [n1.val, n2.val] = [n2.val, n1.val];
  }
}
```

```js
/*
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {void} Do not return anything, modify root in-place instead.
   */
  recoverTree(root) {
    let n0 = null,
      n1 = null,
      n2 = null;
    const dfs = (n) => {
      if (!n) return;
      dfs(n.left);
      if (n0 && n0.val > n.val) {
        if (!n1) n1 = n0;
        n2 = n;
      }
      n0 = n;
      dfs(n.right);
    };
    dfs(root);
    [n1.val, n2.val] = [n2.val, n1.val];
  }
}
```

## Construct Binary Tree from Preorder and Inorder Traversal -150

https://neetcode.io/problems/binary-tree-from-preorder-and-inorder-traversal/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
  /*
   * @param {number[]} preorder
   * @param {number[]} inorder
   * @return {TreeNode}
   */
  buildTree(preorder, inorder) {
    let a = new Map();
    for (let i = 0; i < inorder.length; i++) a.set(inorder[i], i);
    const dfs = (preL, preR, inL, inR) => {
      if (preL > preR) return null;
      const v = preorder[preL],
        n = new TreeNode(v),
        m = a.get(v),
        l = m - inL;
      n.left = dfs(preL + 1, preL + l, inL, m - 1);
      n.right = dfs(preL + l + 1, preR, m + 1, inR);
      return n;
    };
    return dfs(0, preorder.length - 1, 0, inorder.length - 1);
  }
}
```

## Construct Binary Tree from Preorder and Postorder Traversal

https://leetcode.com/problems/construct-binary-tree-from-preorder-and-postorder-traversal/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {number[]} preorder
 * @param {number[]} postorder
 * @return {TreeNode}
 */
const constructFromPrePost = (preorder, postorder) => {
  const a = new Map();
  for (let i = 0; i < postorder.length; i++) a.set(postorder[i], i);
  const dfs = (preL, preR, postL, postR) => {
    if (preL > preR) return null;
    const n = new TreeNode(preorder[preL]);
    if (preL === preR) return n;
    const idx = a.get(preorder[preL + 1]);
    const l = idx - postL + 1;
    n.left = dfs(preL + 1, preL + l, postL, idx);
    n.right = dfs(preL + l + 1, preR, idx + 1, postR - 1);
    return n;
  };
  return dfs(0, preorder.length - 1, 0, postorder.length - 1);
};
```

## Unique Binary Search Trees

https://leetcode.com/problems/unique-binary-search-trees/description/

```js
/
 * @param {number} n
 * @return {number}
 */
const numTrees = (n) => {
  let dp = Array(n + 1).fill(1);
  for (let i = 2; i <= n; i++) {
    let a = 0;
    for (let j = 1; j < i + 1; j++) a += dp[j - 1] * dp[i - j];
    dp[i] = a;
  }
  return dp[n];
};
```

## Unique Binary Search Trees II

https://leetcode.com/problems/unique-binary-search-trees-ii/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {number} n
 * @return {TreeNode[]}
 */
const generateTrees = (n) => {
  const fn = (l, r) => {
    if (l > r) return [null];
    let a = [];
    for (let i = l; i <= r; i++) {
      for (let ln of fn(l, i - 1)) {
        for (let rn of fn(i + 1, r)) a.push(new TreeNode(i, ln, rn));
      }
    }
    return a;
  };
  return fn(1, n);
};
```

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {number} n
 * @return {TreeNode[]}
 */
const generateTrees = (n) => {
  let b = new Map();
  const fn = (l, r) => {
    if (l > r) return [null];
    const key = `${l},${r}`;
    if (b.has(key)) return b.get(key);
    let a = [];
    for (let i = l; i <= r; i++) {
      for (let ln of fn(l, i - 1)) {
        for (const rn of fn(i + 1, r)) a.push(new TreeNode(i, ln, rn));
      }
    }
    b.set(key, a);
    return a;
  };

  return fn(1, n);
};
```

## Number of Good Leaf Nodes Pairs

https://leetcode.com/problems/number-of-good-leaf-nodes-pairs/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @param {number} distance
 * @return {number}
 */
const countPairs = (root, distance) => {
  let a = 0;
  const dfs = (n) => {
    if (!n) return [];
    if (!n.left && !n.right) return [1];
    const left = dfs(n.left);
    const right = dfs(n.right);
    for (const l of left) {
      for (const r of right) a += l + r <= distance ? 1 : 0;
    }
    let b = [];
    for (const d of left) {
      if (d + 1 <= distance) b.push(d + 1);
    }
    for (const d of right) {
      if (d + 1 <= distance) b.push(d + 1);
    }
    return b;
  };
  dfs(root);
  return a;
};
```

## Sum Root to Leaf Numbers

https://neetcode.io/problems/sum-root-to-leaf-numbers/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number}
   */
  sumNumbers(root) {
    const dfs = (n, a) => {
      if (!n) return 0;
      a = a * 10 + n.val;
      if (!n.left && !n.right) return a;
      return dfs(n.left, a) + dfs(n.right, a);
    };
    return dfs(root, 0);
  }
}
```

## House Robber III

https://neetcode.io/problems/house-robber-iii/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {number}
   */
  rob(root) {
    const dfs = (n) => {
      if (!n) return [0, 0];
      const l = dfs(n.left);
      const r = dfs(n.right);
      return [n.val + l[1] + r[1], Math.max(...l) + Math.max(...r)];
    };
    return Math.max(...dfs(root));
  }
}
```

## Flip Equivalent Binary Trees

https://leetcode.com/problems/flip-equivalent-binary-trees/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root1
 * @param {TreeNode} root2
 * @return {boolean}
 */
const flipEquiv = (root1, root2) => {
  if (!root1 || !root2) return !root1 && !root2;
  if (root1.val != root2.val) return false;
  return (
    (flipEquiv(root1.left, root2.left) &&
      flipEquiv(root1.right, root2.right)) ||
    (flipEquiv(root1.left, root2.right) && flipEquiv(root1.right, root2.left))
  );
};
```

## Operations on Tree

https://leetcode.com/problems/operations-on-tree/description/

```js
/
 * @param {number[]} parent
 */
const LockingTree = function (parent) {
  this.parent = parent;
  this.children = Array(parent.length)
    .fill()
    .map((x) => Array());
  this.locked = Array(parent.length).fill(0);
  for (let i = 1; i < parent.length; i++) this.children[parent[i]].push(i);
};

/
 * @param {number} num
 * @param {number} user
 * @return {boolean}
 */
LockingTree.prototype.lock = function (num, user) {
  if (this.locked[num]) return false;
  this.locked[num] = user;
  return true;
};

/
 * @param {number} num
 * @param {number} user
 * @return {boolean}
 */
LockingTree.prototype.unlock = function (num, user) {
  if (this.locked[num] != user) return false;
  this.locked[num] = 0;
  return true;
};

/
 * @param {number} num
 * @param {number} user
 * @return {boolean}
 */
LockingTree.prototype.upgrade = function (num, user) {
  if (this.locked[num]) return false;
  let p = this.parent[num];
  while (p !== -1) {
    if (this.locked[p]) return false;
    p = this.parent[p];
  }
  let found = false;
  const dfs = (node) => {
    if (this.locked[node]) {
      this.locked[node] = 0;
      found = true;
    }
    for (const child of this.children[node]) dfs(child);
  };

  dfs(num);
  if (!found) return false;
  this.locked[num] = user;
  return true;
};

/
 * Your LockingTree object will be instantiated and called as such:
 * var obj = new LockingTree(parent)
 * var param_1 = obj.lock(num,user)
 * var param_2 = obj.unlock(num,user)
 * var param_3 = obj.upgrade(num,user)
 */
```

## All Possible Full Binary Trees

https://leetcode.com/problems/all-possible-full-binary-trees/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {number} n
 * @return {TreeNode[]}
 */
const allPossibleFBT = (n) => {
  if (n == 1) return [new TreeNode(0)];
  if (!n & 1) return [];
  let a = [];
  for (let l = 1; l < n; l += 2) {
    const r = n - 1 - l;
    const leftTrees = allPossibleFBT(l);
    const rightTrees = allPossibleFBT(r);
    for (const left of leftTrees) {
      for (const right of rightTrees) a.push(new TreeNode(0, left, right));
    }
  }
  return a;
};
```

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {number} n
 * @return {TreeNode[]}
 */
const allPossibleFBT = (n) => {
  let dp = { 0: [], 1: [new TreeNode()] };
  const fn = (n) => {
    if (dp[n] != undefined) return dp[n];
    if (!n & 1) return [];
    let a = [];
    for (let l = 1; l < n; l += 2) {
      const r = n - 1 - l;
      for (let ln of fn(l)) {
        for (let rn of fn(r)) a.push(new TreeNode(0, ln, rn));
      }
    }
    dp[n] = a;
    return a;
  };
  return fn(n);
};
```

## Find Bottom Left Tree Value

https://leetcode.com/problems/find-bottom-left-tree-value/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {number}
 */
const findBottomLeftValue = (root) => {
  let q = [root],
    n;
  while (q.length) {
    n = q.shift();
    if (n.right) q.push(n.right);
    if (n.left) q.push(n.left);
  }
  return n.val;
};
```

## Trim a Binary Search Tree

https://leetcode.com/problems/trim-a-binary-search-tree/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @param {number} low
 * @param {number} high
 * @return {TreeNode}
 */
const trimBST = (root, low, high) => {
  if (!root) return null;
  if (root.val > high) return trimBST(root.left, low, high);
  if (root.val < low) return trimBST(root.right, low, high);
  root.left = trimBST(root.left, low, high);
  root.right = trimBST(root.right, low, high);
  return root;
};
```

## Binary Search Tree Iterator

https://neetcode.io/problems/binary-search-tree-iterator/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class BSTIterator {
  /*
   * @constructor
   * @param {TreeNode} root
   */
  constructor(root) {
    this.a = [];
    while (root) {
      this.a.push(root);
      root = root.left;
    }
  }

  /*
   * @return {number}
   */
  next() {
    const b = this.a.pop();
    let c = b.right;
    while (c) {
      this.a.push(c);
      c = c.left;
    }
    return b.val;
  }

  /*
   * @return {boolean}
   */
  hasNext() {
    return this.a.length != 0;
  }
}

/*
 * Your BSTIterator object will be instantiated and called as such:
 * var obj = new BSTIterator(root)
 * var param_1 = obj.next()
 * var param_2 = obj.hasNext()
 */
```

## Validate Binary Tree Nodes

https://leetcode.com/problems/validate-binary-tree-nodes/description/

```js
/
 * @param {number} n
 * @param {number[]} leftChild
 * @param {number[]} rightChild
 * @return {boolean}
 */
const validateBinaryTreeNodes = (n, leftChild, rightChild) => {
  let a = new Set([...leftChild, ...rightChild]);
  a.delete(-1);
  if (a.size == n) return false;
  let b = -1;
  for (let i = 0; i < n; i++) {
    if (!a.has(i)) {
      b = i;
      break;
    }
  }
  let c = new Set();
  const dfs = (i) => {
    if (i == -1) return true;
    if (c.has(i)) return false;
    c.add(i);
    return dfs(leftChild[i]) && dfs(rightChild[i]);
  };
  return dfs(b) && c.size == n;
};
```

```js
/
 * @param {number} n
 * @param {number[]} leftChild
 * @param {number[]} rightChild
 * @return {boolean}
 */
const validateBinaryTreeNodes = (n, leftChild, rightChild) => {
  const ind = Array(n).fill(0);
  for (let i of leftChild) {
    if (i != -1 && ++ind[i] > 1) return false;
  }
  for (let i of rightChild) {
    if (i != -1 && ++ind[i] > 1) return false;
  }
  let a = -1;
  for (let i = 0; i < n; i++) {
    if (ind[i] == 0) {
      if (a !== -1) return false;
      a = i;
    }
  }
  if (a == -1) return false;
  const b = new Set([a]);
  const q = [a];

  while (q.length) {
    const n = q.shift();
    for (let c of [leftChild[n], rightChild[n]]) {
      if (c == -1) continue;
      if (b.has(c)) return false;
      b.add(c);
      q.push(c);
    }
  }
  return b.size == n;
};
```

## Find Largest Value in Each Tree Row

https://leetcode.com/problems/find-largest-value-in-each-tree-row/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {number[]}
 */
const largestValues = (root) => {
  if (!root) return [];
  let a = [],
    q = [root];
  while (q.length) {
    let q1 = [];
    let b = -Infinity;
    while (q.length) {
      const n = q.pop();
      b = Math.max(n.val, b);
      if (n.left) q1.push(n.left);
      if (n.right) q1.push(n.right);
    }
    a.push(b);
    q = q1;
  }
  return a;
};
```

## Pseudo-Palindromic Paths in a Binary Tree

https://leetcode.com/problems/pseudo-palindromic-paths-in-a-binary-tree/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {number}
 */
const pseudoPalindromicPaths = (root) => {
  let a = 0,
    b = Array(10).fill(0);
  const dfs = (n) => {
    if (!n) return;
    b[n.val]++;
    if (!n.left && !n.right) {
      let c = 0;
      for (let i = 1; i <= 9; i++) c += b[i] & 1 ? 1 : 0;
      if (c <= 1) a++;
    } else {
      dfs(n.left);
      dfs(n.right);
    }
    b[n.val]--;
  };
  dfs(root);
  return a;
};
```

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {number}
 */
const pseudoPalindromicPaths = (root) => {
  let a = 0;
  const dfs = (n, b) => {
    if (!n) return;
    b ^= 1 << n.val;
    if (!n.left && !n.right) {
      if ((b & (b - 1)) == 0) a++;
      return;
    }
    dfs(n.left, b);
    dfs(n.right, b);
  };

  dfs(root, 0);
  return a;
};
```

## Even Odd Tree

https://leetcode.com/problems/even-odd-tree/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {boolean}
 */
const isEvenOddTree = (root) => {
  let a = true,
    q = [root];
  while (q.length) {
    let b = a ? -Infinity : Infinity;
    let q1 = [];
    while (q.length) {
      const n = q.shift();
      if (a && ((n.val & 1) == 0 || n.val <= b)) return false;
      else if (!a && ((n.val & 1) == 1 || n.val >= b)) return false;
      if (n.left) q1.push(n.left);
      if (n.right) q1.push(n.right);
      b = n.val;
    }
    q = q1;
    a = !a;
  }
  return true;
};
```

## Smallest String Starting From Leaf

https://leetcode.com/problems/smallest-string-starting-from-leaf/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {string}
 */
const smallestFromLeaf = (root) => {
  const dfs = (n, a) => {
    if (!n) return null;
    a = String.fromCharCode(97 + n.val) + a;
    if (!n.left && !n.right) return a;
    const left = dfs(n.left, a);
    const right = dfs(n.right, a);
    if (!left) return right;
    if (!right) return left;
    return left < right ? left : right;
  };
  return dfs(root, "");
};
```

## Delete Leaves With a Given Value

https://neetcode.io/problems/delete-leaves-with-a-given-value/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @param {number} target
   * @return {TreeNode}
   */
  removeLeafNodes(root, target) {
    if (!root) return null;
    root.left = this.removeLeafNodes(root.left, target);
    root.right = this.removeLeafNodes(root.right, target);
    if (!root.left && !root.right && root.val == target) return null;
    return root;
  }
}
```

## Delete Nodes And Return Forest

https://leetcode.com/problems/delete-nodes-and-return-forest/editorial/

```js
/*
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/*
 * @param {TreeNode} root
 * @param {number[]} to_delete
 * @return {TreeNode[]}
 */
const delNodes = (root, to_delete) => {
  let a = [];
  const dfs = (n) => {
    if (!n) return null;
    n.left = dfs(n.left);
    n.right = dfs(n.right);
    if (to_delete.includes(n.val)) {
      if (n.left) a.push(n.left);
      if (n.right) a.push(n.right);
      return null;
    }
    return n;
  };
  root = dfs(root);
  if (root) a.push(root);
  return a;
};
```

## Distribute Coins in Binary Tree

https://leetcode.com/problems/distribute-coins-in-binary-tree/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @return {number}
 */
const distributeCoins = (root) => {
  let a = 0;
  const dfs = (n) => {
    if (!n) return 0;
    const b = n.val - 1 + dfs(n.left) + dfs(n.right);
    a += Math.abs(b);
    return b;
  };
  dfs(root);
  return a;
};
```

## Convert Bst to Greater Tree

https://neetcode.io/problems/convert-bst-to-greater-tree/question

```js
/*
 * Definition for a binary tree node.
 * class TreeNode {
 *     constructor(val = 0, left = null, right = null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
  /*
   * @param {TreeNode} root
   * @return {TreeNode}
   */
  convertBST(root) {
    let a = 0;
    const dfs = (n) => {
      if (!n) return;
      dfs(n.right);
      [n.val, a] = [n.val + a, a + n.val];
      dfs(n.left);
    };
    dfs(root);
    return root;
  }
}
```

## Step-By-Step Directions From a Binary Tree Node to Another

https://leetcode.com/problems/step-by-step-directions-from-a-binary-tree-node-to-another/description/

```js
/
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/
 * @param {TreeNode} root
 * @param {number} startValue
 * @param {number} destValue
 * @return {string}
 */
const getDirections = (root, startValue, destValue) => {
  const dfs = (n, a, b) => {
    if (!n) return "";
    if (n.val == b) return a;
    a.push("L");
    let c = dfs(n.left, a, b);
    if (c) return c;
    a.pop();
    a.push("R");
    c = dfs(n.right, a, b);
    if (c) return c;
    a.pop();
    return "";
  };
  const a1 = dfs(root, [], startValue);
  const a2 = dfs(root, [], destValue);
  i = 0;
  while (i < Math.min(a1.length, a2.length)) {
    if (a1[i] != a2[i]) break;
    i += 1;
  }
  return "U".repeat(a1.length - i) + a2.slice(i).join("");
};
```

---

---

---

# Tries

## Implement Trie (Prefix Tree) -75 -150

https://neetcode.io/problems/implement-prefix-tree/question

```js
class PrefixTree {
  constructor() {
    this.str = [];
  }

  /*
   * @param {string} word
   * @return {void}
   */
  insert(word) {
    word += "@";
    let a = "";
    for (let i = 0; i < word.length; i++) {
      a += word[i];
      if (!this.str.includes(a)) this.str.push(a);
    }
  }

  /*
   * @param {string} word
   * @return {boolean}
   */
  search(word) {
    return this.str.includes(word + "@");
  }

  /*
   * @param {string} prefix
   * @return {boolean}
   */
  startsWith(prefix) {
    return this.str.includes(prefix);
  }
}
```

```js
class TrieNode {
  constructor() {
    this.child = {};
    this.end = false;
  }
}

class PrefixTree {
  constructor() {
    this.root = new TrieNode();
  }

  /*
   * @param {string} word
   * @return {void}
   */
  insert(word) {
    let n = this.root;
    for (let c of word) {
      if (!(c in n.child)) n.child[c] = new TrieNode();
      n = n.child[c];
    }
    n.end = true;
  }

  /*
   * @param {string} word
   * @return {boolean}
   */
  search(word) {
    let n = this.root;
    for (let c of word) {
      if (!(c in n.child)) return false;
      n = n.child[c];
    }
    return n.end;
  }

  /*
   * @param {string} prefix
   * @return {boolean}
   */
  startsWith(prefix) {
    let n = this.root;
    for (let c of prefix) {
      if (!(c in n.child)) return false;
      n = n.child[c];
    }
    return true;
  }
}
```

## Design Add and Search Word Data Structure -75 -150

https://neetcode.io/problems/design-word-search-data-structure/question

```js
class TrieNode {
  constructor() {
    this.child = {};
    this.end = false;
  }
}

class WordDictionary {
  constructor() {
    this.root = new TrieNode();
  }

  /*
   * @param {string} word
   * @return {void}
   */
  addWord(word) {
    let n = this.root;
    for (let c of word) {
      if (!(c in n.child)) n.child[c] = new TrieNode();
      n = n.child[c];
    }
    n.end = true;
  }

  /*
   * @param {string} word
   * @return {boolean}
   */
  search(word) {
    const dfs = (k, root) => {
      let n = root;
      for (let i = k; i < word.length; i++) {
        const c = word[i];
        if (c != ".") {
          if (!(c in n.child)) return false;
          n = n.child[c];
        } else {
          for (let ci of Object.values(n.child)) {
            if (dfs(i + 1, ci)) return true;
          }
          return false;
        }
      }
      return n.end;
    };
    return dfs(0, this.root);
  }
}
```

## Remove Sub-Folders from the Filesystem

https://neetcode.io/problems/remove-sub-folders-from-the-filesystem/question

```js
class Solution {
  /*
   * @param {string[]} folder
   * @return {string[]}
   */
  removeSubfolders(folder) {
    folder.sort();
    let a = [folder[0]];
    for (let s of folder.slice(1)) {
      const b = a.at(-1);
      if (s.slice(0, b.length) != b || s[b.length] != "/") a.push(s);
    }
    return a;
  }
}
```

```js
class TrieNode {
  constructor() {
    this.child = {};
    this.end = false;
  }
}

class Trie {
  constructor() {
    this.root = new TrieNode();
  }
  add(s) {
    let n = this.root;
    for (let c of s) {
      if (!(c in n.child)) n.child[c] = new TrieNode();
      n = n.child[c];
    }
    n.end = true;
  }
  search(s) {
    let n = this.root;
    for (let i = 0; i < s.length; i++) {
      const c = s[i];
      if (!(c in n.child)) return false;
      n = n.child[c];
      if (n.end && i < s.length - 1 && s[i + 1] == "/") return true;
    }
    return false;
  }
}

class Solution {
  /*
   * @param {string[]} folder
   * @return {string[]}
   */
  removeSubfolders(folder) {
    folder.sort();
    let a = new Trie(),
      b = [];
    for (let s of folder) {
      if (!a.search(s)) {
        b.push(s);
        a.add(s);
      }
    }
    return b;
  }
}
```

## Extra Characters in a String

https://neetcode.io/problems/extra-characters-in-a-string/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {string[]} dictionary
   * @return {number}
   */
  minExtraChar(s, dictionary) {
    let dp = Array(s.length + 1).fill(-1);
    dp[s.length] = 0;
    const dfs = (i) => {
      if (dp[i] != -1) return dp[i];
      let a = 1 + dfs(i + 1);
      for (let ii = i; ii < s.length; ii++) {
        if (dictionary.includes(s.slice(i, ii + 1))) {
          a = Math.min(a, dfs(ii + 1));
        }
      }
      dp[i] = a;
      return a;
    };
    return dfs(0);
  }
}
```

---

---

---

# Heap/Priority Queue

## K Closest Points to Origin -150

https://neetcode.io/problems/k-closest-points-to-origin/question

```js
class Solution {
  /*
   * @param {number[][]} points
   * @param {number} k
   * @return {number[][]}
   */
  kClosest(points, k) {
    for (let i = 0; i < points.length; i++) {
      points[i].push(points[i][0] ** 2 + points[i][1] ** 2);
    }
    points.sort((x1, x2) => x1[2] - x2[2]);
    let a = [];
    for (let i = 0; i < k; i++) a.push([points[i][0], points[i][1]]);
    return a;
  }
}
```

## Kth Largest Element in an Array -150

https://neetcode.io/problems/kth-largest-element-in-an-array/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  findKthLargest(nums, k) {
    return nums.sort((x1, x2) => x2 - x1)[k - 1];
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  findKthLargest(nums, k) {
    const a = [];
    for (let x of nums) {
      let i = a.length;
      while (i) {
        const p = (i - 1) >> 1;
        if (a[p] <= x) break;
        a[i] = a[p];
        i = p;
      }
      a[i] = x;
      if (a.length > k) {
        const x = a.pop();
        let i = 0;
        while (true) {
          let c = i * 2 + 1;
          if (c >= a.length) break;
          if (a[c + 1] < a[c]) c++;
          if (a[c] >= x) break;
          a[i] = a[c];
          i = c;
        }
        a[i] = x;
      }
    }
    return a[0];
  }
}
```

## Task Scheduler -150

https://neetcode.io/problems/task-scheduling/question

```js
class Solution {
  /*
   * @param {character[]} tasks
   * @param {number} n
   * @return {number}
   */
  leastInterval(tasks, n) {
    let a = {};
    for (let i of tasks) a[i] = (a[i] ?? 0) + 1;
    let b = Object.values(a).sort((x1, x2) => x2 - x1);
    const c = b[0] - 1;
    let d = c * n,
      i = 1;
    while (d > 0 && i < b.length) d -= Math.min(c, b[i++]);
    return d + tasks.length;
  }
}
```

## Design Twitter -150

https://neetcode.io/problems/design-twitter-feed/question

```js
class Twitter {
  constructor() {
    this.twt = [];
    this.flw = [];
  }

  /*
   * @param {number} userId
   * @param {number} tweetId
   * @return {void}
   */
  postTweet(userId, tweetId) {
    this.twt.push([userId, tweetId]);
  }

  /*
   * @param {number} userId
   * @return {number[]}
   */
  getNewsFeed(userId) {
    const a = [],
      b = this.flw[userId];
    for (let i = this.twt.length - 1; i >= 0 && a.length < 10; i--) {
      const [uid, tid] = this.twt[i];
      if (uid == userId || b?.has(uid)) a.push(tid);
    }
    return a;
  }

  /*
   * @param {number} followerId
   * @param {number} followeeId
   * @return {void}
   */
  follow(followerId, followeeId) {
    (this.flw[followerId] ??= new Set()).add(followeeId);
  }

  /*
   * @param {number} followerId
   * @param {number} followeeId
   * @return {void}
   */
  unfollow(followerId, followeeId) {
    this.flw[followerId]?.delete(followeeId);
  }
}
```

## Least Number of Unique Integers after K Removals

https://leetcode.com/problems/least-number-of-unique-integers-after-k-removals/description/

```js
/*
 * @param {number[]} arr
 * @param {number} k
 * @return {number}
 */
const findLeastNumOfUniqueInts = (arr, k) => {
  let a = {};
  for (let i of arr) a[i] = (a[i] ?? 0) + 1;
  let b = Object.values(a).sort((x1, x2) => x2 - x1);
  while (k > 0) {
    if (--b[b.length - 1] == 0) b.pop();
    k--;
  }
  return b.length;
};
```

## Furthest Building You can Reach

https://leetcode.com/problems/furthest-building-you-can-reach/description/

```js
/*
 * @param {number[]} heights
 * @param {number} bricks
 * @param {number} ladders
 * @return {number}
 */
const furthestBuilding = (heights, bricks, ladders) => {
  let a = [],
    b = heights[0],
    i = 1;
  while (i < heights.length) {
    const c = heights[i] - b;
    if (c > 0) {
      a.push(c);
      bricks -= c;
      if (bricks < 0) {
        if (ladders == 0) return i - 1;
        ladders--;
        const ii = a.indexOf(Math.max(...a));
        bricks += a[ii];
        a[ii] = 0;
      }
    }
    b = heights[i];
    i++;
  }
  return i - 1;
};
```

```js
/*
 * @param {number[]} heights
 * @param {number} bricks
 * @param {number} ladders
 * @return {number}
 */
const furthestBuilding = (heights, bricks, ladders) => {
  let heap = [];

  const set = (x) => {
    let i = heap.length;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (heap[p] <= x) break;
      heap[i] = heap[p];
      i = p;
    }
    heap[i] = x;
  };

  const get = () => {
    const x = heap.pop(),
      n = heap.length;
    if (!n) return x;
    const a = heap[0];
    let i = 0;
    while (true) {
      let c = i * 2 + 1;
      if (c >= n) break;
      if (c + 1 < n && heap[c + 1] < heap[c]) c++;
      if (heap[c] >= x) break;
      heap[i] = heap[c];
      i = c;
    }
    heap[i] = x;
    return a;
  };

  for (let i = 1; i < heights.length; i++) {
    const d = heights[i] - heights[i - 1];
    if (d <= 0) continue;
    set(d);
    if (heap.length > ladders) {
      bricks -= get();
      if (bricks < 0) return i - 1;
    }
  }
  return heights.length - 1;
};
```

## Maximun Subsequence Score

https://leetcode.com/problems/maximum-subsequence-score/description/

```js
/*
 * @param {number[]} nums1
 * @param {number[]} nums2
 * @param {number} k
 * @return {number}
 */
const maxScore = (nums1, nums2, k) => {
  const n = nums1.length;
  let a = [];
  for (let i = 0; i < n; i++) a.push([nums1[i], nums2[i]]);
  a.sort((x1, x2) => x2[0] - x1[0]);
  let d0 = -Infinity,
    e = -1;
  for (let i = 0; i < n; i++) {
    const b = a[i][1];
    if (b == e) continue;
    e = b;
    let c = 0,
      d = 0;
    for (let ii = 0; ii < n && c < k; ii++) {
      if (a[ii][1] >= b) {
        c++;
        d += a[ii][0];
      }
    }
    if (c == k) d0 = Math.max(d * b, d0);
  }
  return d0;
};
```

```js
/
 * @param {number[]} nums1
 * @param {number[]} nums2
 * @param {number} k
 * @return {number}
 */
const maxScore = (nums1, nums2, k) => {
  const heap = [];

  const set = (x) => {
    let i = heap.length;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (heap[p] <= x) break;
      heap[i] = heap[p];
      i = p;
    }
    heap[i] = x;
  };

  const get = () => {
    const x = heap.pop(),
      n = heap.length;
    if (!n) return x;
    const a = heap[0];
    let i = 0;
    while (true) {
      let c = i * 2 + 1;
      if (c >= n) break;
      if (c + 1 < n && heap[c + 1] < heap[c]) c++;
      if (heap[c] >= x) break;
      heap[i] = heap[c];
      i = c;
    }
    heap[i] = x;
    return a;
  };

  const n = nums1.length;
  let a = [];
  for (let i = 0; i < n; i++) a.push([nums1[i], nums2[i]]);
  a.sort((x, y) => y[1] - x[1]);
  let b = 0,
    c = 0;
  for (let i = 0; i < n; i++) {
    const [x, y] = a[i];
    set(x);
    b += x;
    if (heap.length > k) b -= get();
    if (heap.length == k) c = Math.max(b * y, c);
  }
  return c;
};
```

## Single Threaded CPU

https://neetcode.io/problems/single-threaded-cpu/question

```js
class Solution {
  /*
   * @param {number[][]} tasks
   * @return {number[]}
   */
  getOrder(tasks) {
    const n = tasks.length;
    let a = [];
    for (let i = 0; i < n; i++) a.push([i, tasks[i][0], tasks[i][1]]);
    a.sort((x1, x2) => x2[1] - x1[1]);
    let b = [],
      t = a.at(-1)[1],
      q = [],
      qid = [];
    while (b.length < n) {
      while (a.length && a.at(-1)[1] <= t) {
        const c = a.pop();
        qid.push(c[0]);
        q.push(c[2]);
      }
      const c = Math.min(...q);
      if (c == Infinity) {
        t = a.at(-1)[1];
        continue;
      }
      const i = q.indexOf(c);
      b.push(qid[i]);
      t += q[i];
      q[i] = Infinity;
    }
    return b;
  }
}
```

## Seat Reservation Manager

https://leetcode.com/problems/seat-reservation-manager/description/

```js
/
 * @param {number} n
 */
const SeatManager = function (n) {
  this.a = [];
  for (let i = 1; i <= n; i++) this.a.push(i);
};

/
 * @return {number}
 */
SeatManager.prototype.reserve = function () {
  const i = this.a.indexOf(Math.min(...this.a));
  this.a[i] = Infinity;
  return i + 1;
};

/
 * @param {number} seatNumber
 * @return {void}
 */
SeatManager.prototype.unreserve = function (seatNumber) {
  this.a[seatNumber - 1] = seatNumber;
};

/
 * Your SeatManager object will be instantiated and called as such:
 * var obj = new SeatManager(n)
 * var param_1 = obj.reserve()
 * obj.unreserve(seatNumber)
 */
```

```js
/
 * @param {number} n
 */
const SeatManager = function (n) {
  this.heap = [];
  for (let i = 1; i <= n; i++) {
    this.set(i);
  }
};

/
 * MinHeap push
 */
SeatManager.prototype.set = function (x) {
  const heap = this.heap;
  let i = heap.length;
  while (i > 0) {
    const p = (i - 1) >> 1;
    if (heap[p] <= x) break;
    heap[i] = heap[p];
    i = p;
  }
  heap[i] = x;
};

/
 * MinHeap pop
 */
SeatManager.prototype.get = function () {
  const heap = this.heap,
    x = heap.pop(),
    n = heap.length;
  if (!n) return x;
  const a = heap[0];
  let i = 0;
  while (true) {
    let c = i * 2 + 1;
    if (c >= n) break;
    if (heap[c + 1] < heap[c]) c++;
    if (heap[c] >= x) break;
    heap[i] = heap[c];
    i = c;
  }
  heap[i] = x;
  return a;
};

/
 * @return {number}
 */
SeatManager.prototype.reserve = function () {
  return this.get();
};

/
 * @param {number} seatNumber
 * @return {void}
 */
SeatManager.prototype.unreserve = function (seatNumber) {
  this.set(seatNumber);
};
```

## Process Tasks Using Servers

https://leetcode.com/problems/process-tasks-using-servers/description/

```js
/
 * @param {number[]} servers
 * @param {number[]} tasks
 * @return {number[]}
 */
const assignTasks = (servers, tasks) => {
  const n = servers.length;
  let a = [],
    b = [];
  for (let i = 0; i < n; i++) a[i] = [i, servers[i]];
  a.sort((x1, x2) => x1[1] - x2[1]);
  let a0 = [],
    a1 = Array(n).fill(0);
  for (let i = 0; i < n; i++) a0[i] = a[i][0];
  let c = 0,
    d = 0;
  while (d < tasks.length) {
    c = Math.max(c, d);
    let e = false;
    for (let i = 0; i < n; i++) {
      if (a1[i] <= c) {
        b.push(a0[i]);
        a1[i] = c + tasks[d];
        d++;
        e = true;
        break;
      }
    }
    if (!e) c = Math.min(...a1);
  }
  return b;
};
```

```js
/
 * @param {number[]} servers
 * @param {number[]} tasks
 * @return {number[]}
 */
const assignTasks = (servers, tasks) => {
  const n = servers.length;
  let free = [],
    busy = [],
    ans = [];

  const freeLess = (a, b) => a[0] < b[0] || (a[0] == b[0] && a[1] < b[1]);
  const busyLess = (a, b) =>
    a[0] < b[0] ||
    (a[0] == b[0] && (a[1] < b[1] || (a[1] == b[1] && a[2] < b[2])));

  const set = (heap, x, less) => {
    let i = heap.length;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (!less(x, heap[p])) break;
      heap[i] = heap[p];
      i = p;
    }
    heap[i] = x;
  };

  const get = (heap, less) => {
    const x = heap.pop(),
      n = heap.length;
    if (!n) return x;
    const a = heap[0];
    let i = 0;
    while (true) {
      let c = i * 2 + 1;
      if (c >= n) break;
      if (c + 1 < n && less(heap[c + 1], heap[c])) c++;
      if (!less(heap[c], x)) break;
      heap[i] = heap[c];
      i = c;
    }
    heap[i] = x;
    return a;
  };
  for (let i = 0; i < n; i++) set(free, [servers[i], i], freeLess);
  let time = 0;
  for (let i = 0; i < tasks.length; i++) {
    time = Math.max(time, i);
    while (busy.length && busy[0][0] <= time) {
      const [end, weight, index] = get(busy, busyLess);
      set(free, [weight, index], freeLess);
    }
    if (!free.length) {
      time = busy[0][0];
      while (busy.length && busy[0][0] <= time) {
        const [end, weight, index] = get(busy, busyLess);
        set(free, [weight, index], freeLess);
      }
    }
    const [weight, index] = get(free, freeLess);
    ans.push(index);
    set(busy, [time + tasks[i], weight, index], busyLess);
  }
  return ans;
};
```

## Find the Kth Largest Integer in the Array

https://leetcode.com/problems/find-the-kth-largest-integer-in-the-array/description/

```js
/
 * @param {string[]} nums
 * @param {number} k
 * @return {string}
 */
const kthLargestNumber = (nums, k) => {
  nums.sort((x1, x2) => (BigInt(x2) > BigInt(x1) ? 1 : -1));
  return nums[k - 1];
};
```

## Reorganize String

https://neetcode.io/problems/reorganize-string/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {string}
   */
  reorganizeString(s) {
    let a = {},
      b = [];
    for (let i of s) a[i] = (a[i] ?? 0) + 1;
    for (let i in a) b.push([a[i], i]);
    b.sort((x1, x2) => x2[0] - x1[0]);
    s = "";
    for (let [n, c] of b) s += c.repeat(n);
    a = [];
    let i = 0;
    for (let ii = 0; ii < s.length; ii += 2) a[ii] = s[i++];
    for (let ii = 1; ii < s.length; ii += 2) {
      if (a[ii - 1] == s[i]) return "";
      a[ii] = s[i++];
    }
    return a.join("");
  }
}
```

## Longest Happy String

https://neetcode.io/problems/longest-happy-string/question

```js
class Solution {
  /*
   * @param {number} a
   * @param {number} b
   * @param {number} c
   * @return {string}
   */
  longestDiverseString(a, b, c) {
    let d = [
        ["a", a],
        ["b", b],
        ["c", c],
      ],
      e = "";
    while (true) {
      d.sort((x1, x2) => x2[1] - x1[1]);
      let [d0, d1] = d[0];
      if (!d1) break;
      const n = e.length;
      if (n >= 2 && e[n - 2] == d0 && e[n - 1] == d0) {
        if (!d[1][1]) break;
        e += d[1][0];
        d[1][1]--;
      } else {
        e += d0;
        d[0][1]--;
      }
    }
    return e;
  }
}
```

## Car Pooling

https://neetcode.io/problems/car-pooling/question

```js
class Solution {
  /*
   * @param {number[][]} trips
   * @param {number} capacity
   * @return {boolean}
   */
  carPooling(trips, capacity) {
    let a = Array(1001).fill(0);
    for (let [i0, i1, i2] of trips) {
      a[i1] += i0;
      a[i2] -= i0;
    }
    for (let i = 1; i < a.length; i++) a[i] = a[i - 1] + a[i];
    return Math.max(...a) <= capacity;
  }
}
```

## Range Sum of Sorted Subarray Sums

https://leetcode.com/problems/range-sum-of-sorted-subarray-sums/description/

```js
/
 * @param {number[]} nums
 * @param {number} n
 * @param {number} left
 * @param {number} right
 * @return {number}
 */
const rangeSum = (nums, n, left, right) => {
  let a = [];
  for (let i = 0; i < n; i++) {
    let b = 0;
    for (let ii = i; ii < n; ii++) {
      b += nums[ii];
      a.push(b);
    }
  }
  a.sort((x1, x2) => x1 - x2);
  return a.slice(left - 1, right).reduce((a, x) => (a + x) % (1e9 + 7));
};
```

---

---

---

# Backtracking

## Subsets -150

https://neetcode.io/problems/subsets/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  subsets(nums) {
    let a = [[]];
    for (let i of nums) {
      const b = a.length;
      for (let ii = 0; ii < b; ii++) {
        a.push([...a[ii], i]);
      }
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  subsets(nums) {
    const n = nums.length;
    let a = Array(2  n)
      .fill()
      .map((x) => []);
    for (let i = 0; i < 2  n; i++) {
      const b = i.toString(2).padStart(n, 0);
      for (let ii = 0; ii < n; ii++) {
        if (+b[ii]) a[i].push(nums[ii]);
      }
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  subsets(nums) {
    let a = [],
      b = [];
    const n = nums.length;
    const dfs = (i) => {
      if (i == n) {
        a.push([...b]);
        return;
      }
      b.push(nums[i]);
      dfs(i + 1);
      b.pop(); //backtracking
      dfs(i + 1);
    };
    dfs(0);
    return a;
  }
}
```

## Combination Sum -75 -150

https://neetcode.io/problems/combination-target-sum/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @returns {number[][]}
   */
  combinationSum(nums, target) {
    let a = [[]],
      e = [];
    for (let i of nums) {
      const b = a.length;
      for (let ii = 0; ii < b; ii++) {
        let c = [...a[ii]];
        let d = a[ii].reduce((a, x) => a + x, 0);
        while (d + i <= target) {
          c.push(i);
          d += i;
          if (d == target) e.push([...c]);
          else a.push([...c]);
        }
      }
    }
    return e;
  }
}
```

```js
class Solution {
  /**
   * @param {number[]} nums
   * @param {number} target
   * @returns {number[][]}
   */
  combinationSum(nums, target) {
    const n = nums.length;
    nums.sort((x1, x2) => x1 - x2);
    let a = [],
      b = [];

    const dfs = (i, c) => {
      if (i >= n || c > target) return;
      if (c == target) {
        a.push([...b]);
        return;
      }
      b.push(nums[i]);
      dfs(i, c + nums[i]);
      b.pop();
      dfs(i + 1, c);
    };

    dfs(0, 0);
    return a;
  }
}
```

## Combination Sum II -150

https://neetcode.io/problems/combination-target-sum-ii/question

```js
class Solution {
  /*
   * @param {number[]} candidates
   * @param {number} target
   * @return {number[][]}
   */
  combinationSum2(candidates, target) {
    let a = [],
      b = [];
    const n = candidates.length;
    candidates.sort();
    const dfs = (i, c) => {
      if (c == target) {
        a.push([...b]);
        return;
      }
      if (i >= n || c > target) return;
      b.push(candidates[i]);
      dfs(i + 1, c + candidates[i]);
      b.pop();
      while (candidates[i] == candidates[i + 1]) i++;
      dfs(i + 1, c);
    };
    dfs(0, 0);
    return a;
  }
}
```

## Combinations

https://neetcode.io/problems/combinations/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number} k
   * @return {number[][]}
   */
  combine(n, k) {
    let a = [],
      b = [];
    const dfs = (i) => {
      if (b.length == k) {
        a.push([...b]);
        return;
      }
      for (let ii = i; ii <= n; ii++) {
        b.push(ii);
        dfs(ii + 1, b);
        b.pop();
      }
    };
    dfs(1);
    return a;
  }
}
```

## Permutations -150

https://neetcode.io/problems/permutations/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  permute(nums) {
    let a = [[nums[0]]];
    for (let i of nums.slice(1)) {
      let b = [];
      for (let ai of a) {
        for (let ii = 0; ii <= ai.length; ii++) {
          b.push([...ai.slice(0, ii), i, ...ai.slice(ii)]);
        }
      }
      a = b;
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  permute(nums) {
    const n = nums.length;
    let a = [],
      b = [];
    const dfs = () => {
      if (b.length == n) {
        a.push([...b]);
        return;
      }
      for (let i of nums) {
        if (b.includes(i)) continue;
        b.push(i);
        dfs();
        b.pop();
      }
    };
    dfs();
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  permute(nums) {
    let a = [];
    const dfs = (i) => {
      if (i == nums.length) {
        a.push([...nums]);
        return;
      }
      for (let j = i; j < nums.length; j++) {
        [nums[i], nums[j]] = [nums[j], nums[i]];
        dfs(i + 1);
        [nums[i], nums[j]] = [nums[j], nums[i]];
      }
    };
    dfs(0);
    return a;
  }
}
```

## Subsets II -150

https://neetcode.io/problems/subsets-ii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  subsetsWithDup(nums) {
    let a = [],
      b = [];
    const n = nums.length;
    nums.sort();
    const dfs = (i) => {
      if (i == n) {
        a.push([...b]);
        return;
      }
      b.push(nums[i]);
      dfs(i + 1);
      b.pop();
      while (nums[i] == nums[i + 1]) i++;
      dfs(i + 1);
    };
    dfs(0);
    return a;
  }
}
```

## Permutations II

https://neetcode.io/problems/permutations-ii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[][]}
   */
  permuteUnique(nums) {
    let a = [],
      b = [],
      c = {};
    const n = nums.length;
    for (let i of nums) c[i] = (c[i] ?? 0) + 1;
    const dfs = () => {
      if (b.length == n) {
        a.push([...b]);
        return;
      }
      for (let i in c) {
        if (!c[i]) continue;
        b.push(+i);
        c[i] -= 1;
        dfs();
        c[i] += 1;
        b.pop();
      }
    };
    dfs();
    return a;
  }
}
```

## Generate Parentheses -150

https://neetcode.io/problems/generate-parentheses/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {string[]}
   */
  generateParenthesis(n) {
    let a = [];
    const dfs = (b, l, r) => {
      if (l == 0 && r == 0) {
        a.push(b + ")");
        return;
      }
      if (l > 0) dfs(b + "(", l - 1, r);
      if (r >= l) dfs(b + ")", l, r - 1);
    };
    dfs("(", n - 1, n - 1);
    return a;
  }
}
```

## Letter Tile Possibilities

https://leetcode.com/problems/letter-tile-possibilities/description/

```js
/
 * @param {string} tiles
 * @return {number}
 */
const numTilePossibilities = (tiles) => {
  let a = new Set(),
    b = {};
  for (let i of tiles) b[i] = (b[i] ?? 0) + 1;
  const dfs = (c) => {
    for (let i in b) {
      if (b[i] == 0) continue;
      a.add(c + i);
      b[i]--;
      dfs(c + i);
      b[i]++;
    }
  };
  dfs("");
  return a.size;
};
```

```js
/
 * @param {string} tiles
 * @return {number}
 */
const numTilePossibilities = (tiles) => {
  let b = {};
  for (let i of tiles) b[i] = (b[i] ?? 0) + 1;
  const dfs = (c) => {
    let a = 0;
    for (let i in b) {
      if (b[i] == 0) continue;
      b[i]--;
      a += dfs() + 1;
      b[i]++;
    }
    return a;
  };
  return dfs();
};
```

## Word Search -75 -150

https://neetcode.io/problems/search-for-word/question

```js
class Solution {
  /*
   * @param {character[][]} board
   * @param {string} word
   * @return {boolean}
   */
  exist(board, word) {
    const r = board.length - 1,
      c = board[0].length - 1,
      l = word.length;
    let a = [];
    const dfs = (y, x, i) => {
      if (i == l) return true;
      if (
        y < 0 ||
        x < 0 ||
        y > r ||
        x > c ||
        word[i] != board[y][x] ||
        a.includes(y + "," + x)
      )
        return false;
      a.push(y + "," + x);
      const b =
        dfs(y + 1, x, i + 1) ||
        dfs(y - 1, x, i + 1) ||
        dfs(y, x + 1, i + 1) ||
        dfs(y, x - 1, i + 1);
      a.pop();
      return b;
    };
    for (let y = 0; y <= r; y++) {
      for (let x = 0; x <= c; x++) {
        if (dfs(y, x, 0)) return true;
      }
    }
    return false;
  }
}
```

## Palindrome Partitioning -150

https://neetcode.io/problems/palindrome-partitioning/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {string[][]}
   */
  partition(s) {
    const n = s.length;
    let a = [],
      b = [];
    const dfs = (i) => {
      if (i == n) {
        a.push([...b]);
        return;
      }
      for (let ii = i; ii < n; ii++) {
        if (!this.fn(s, i, ii)) continue;
        b.push(s.slice(i, ii + 1));
        dfs(ii + 1);
        b.pop();
      }
    };
    dfs(0);
    return a;
  }
  fn(s, l, r) {
    while (l < r) {
      if (s[l] != s[r]) return false;
      (l++, r--);
    }
    return true;
  }
}
```

## Restore IP Addresses

https://neetcode.io/problems/restore-ip-addresses/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {string[]}
   */
  restoreIpAddresses(s) {
    const n = s.length;
    if (n > 12) return [];
    let a = [];
    const dfs = (i, b, c) => {
      if (b > 4) return;
      if (b == 4 && i == n) {
        a.push(c.slice(0, -1));
        return;
      }
      for (let ii = i; ii < Math.min(i + 3, n); ii++) {
        if (s.slice(i, ii + 1) - 0 < 256 && (i == ii || s[i] != "0"))
          dfs(ii + 1, b + 1, c + s.slice(i, ii + 1) + ".");
      }
    };
    dfs(0, 0, "");
    return a;
  }
}
```

## Letter Combinations of a Phone Number -150

https://neetcode.io/problems/combinations-of-a-phone-number/question

```js
class Solution {
  /*
   * @param {string} digits
   * @return {string[]}
   */
  letterCombinations(digits) {
    if (!digits) return [];
    let a = [];
    const b = {
      2: "abc",
      3: "def",
      4: "ghi",
      5: "jkl",
      6: "mno",
      7: "pqrs",
      8: "tuv",
      9: "wxyz",
    };
    const dfs = (i, c) => {
      if (c.length == digits.length) {
        a.push(c);
        return;
      }
      for (let d of b[digits[i]]) dfs(i + 1, c + d);
    };
    dfs(0, "");
    return a;
  }
}
```

## The k-th Lexicographical String of All Happy Strings of Length n

https://leetcode.com/problems/the-k-th-lexicographical-string-of-all-happy-strings-of-length-n/description/

```js
/
 * @param {number} n
 * @param {number} k
 * @return {string}
 */
const getHappyString = (n, k) => {
  let a = "",
    b = "abc",
    l = 1,
    r = 3 * 2  (n - 1);
  for (let i = 0; i < n; i++) {
    let c = l;
    const d = ((r - l + 1) / b.length) | 0;
    for (let i of b) {
      if (k < c + d) {
        a += i;
        ((l = c), (r = c + d - 1));
        b = "abc".replace(i, "");
        break;
      }
      c += d;
    }
  }
  return a;
};
```

## Matchsticks to Square

https://neetcode.io/problems/matchsticks-to-square/question

```js
class Solution {
  /*
   * @param {number[]} matchsticks
   * @return {boolean}
   */
  makesquare(matchsticks) {
    const a = matchsticks.reduce((a, x) => a + x, 0);
    if (!a % 4) return false;
    const n = matchsticks.length;
    let b = Array(4).fill(0);
    matchsticks.sort((x1, x2) => x2 - x1);
    const dfs = (i) => {
      if (i == n) return true;
      for (let ii = 0; ii < 4; ii++) {
        if (b[ii] + matchsticks[i] <= a / 4) {
          b[ii] += matchsticks[i];
          if (dfs(i + 1)) return true;
          b[ii] -= matchsticks[i];
        }
      }
      return false;
    };
    return dfs(0);
  }
}
```

## Splitting a String into Descending Consecutive Values

https://leetcode.com/problems/splitting-a-string-into-descending-consecutive-values/description/

```js
/
 * @param {string} s
 * @return {boolean}
 */
const splitString = (s) => {
  const n = s.length;
  const dfs = (i, v) => {
    if (i == n) return true;
    for (let ii = i; ii < n; ii++) {
      const a = s.slice(i, ii + 1) - 0;
      if (a + 1 == v && dfs(ii + 1, a)) return true;
    }
    return false;
  };
  for (let ii = 0; ii < n - 1; ii++) {
    const a = s.slice(0, ii + 1) - 0;
    if (dfs(ii + 1, a)) return true;
  }
  return false;
};
```

## Construct Smallest Number From DI String

https://leetcode.com/problems/construct-smallest-number-from-di-string/description/

```js
/
 * @param {string} pattern
 * @return {string}
 */
const smallestNumber = (pattern) => {
  const n = pattern.length;
  let a = "",
    b = [];
  for (let i = 0; i < n + 1; i++) {
    b.push(i + 1);
    while (b.length && (i == n || pattern[i] == "I")) a += b.pop();
  }
  return a;
};
```

## Find Unique Binary String

https://leetcode.com/problems/find-unique-binary-string/description/

```js
/
 * @param {string[]} nums
 * @return {string}
 */
const findDifferentBinaryString = (nums) => {
  const n = nums[0].length;
  for (let i = 0; i < 2  n; i++) {
    const a = i.toString(2).padStart(n, "0");
    if (!nums.includes(a)) return a;
  }
};
```

## Split a String Into the Max Number of Unique Substrings

https://leetcode.com/problems/split-a-string-into-the-max-number-of-unique-substrings/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const maxUniqueSplit = (s) => {
  const n = s.length;
  const dfs = (i, a) => {
    if (i == n) return 0;
    let b = 0;
    for (let ii = i; ii < n; ii++) {
      const c = s.slice(i, ii + 1);
      if (a.includes(c)) continue;
      a.push(c);
      b = Math.max(dfs(ii + 1, a) + 1, b);
      a.pop();
    }
    return b;
  };
  return dfs(0, []);
};
```

## Maximun Length of a Concatenated String with Unique Characters

https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/description/

```js
/
 * @param {string[]} arr
 * @return {number}
 */
const maxLength = (arr) => {
  let a = [];
  for (let s of arr) {
    let mask = 0;
    for (let c of s) {
      const bit = 1 << (c.charCodeAt(0) - 97);
      if (mask & bit) {
        mask = 0;
        break;
      }
      mask |= bit;
    }
    if (mask) a.push([mask, s.length]);
  }
  let b = 0;
  const dfs = (i, mask, l) => {
    b = Math.max(l, b);
    for (let ii = i; ii < a.length; ii++) {
      const [m, n] = a[ii];
      if (!(mask & m)) dfs(ii + 1, mask | m, l + n);
    }
  };
  dfs(0, 0, 0);
  return b;
};
```

## Partition to K Equal Sum Subsets

https://neetcode.io/problems/partition-to-k-equal-sum-subsets/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {boolean}
   */
  canPartitionKSubsets(nums, k) {
    const a = nums.reduce((a, x) => a + x, 0);
    if (a % k) return false;
    const n = nums.length,
      c = a / k;
    nums.sort((x1, x2) => x2 - x1);
    if (nums[0] > c) return false;
    let b = Array(k).fill(0);
    const dfs = (i) => {
      if (i == n) return true;
      for (let ii = 0; ii < k; ii++) {
        if (b[ii] + nums[i] <= c) {
          b[ii] += nums[i];
          if (dfs(i + 1)) return true;
          b[ii] -= nums[i];
        }
        if (b[ii] == 0) break;
      }
      return false;
    };
    return dfs(0);
  }
}
```

## The Number of Beautiful Subsets

https://leetcode.com/problems/the-number-of-beautiful-subsets/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const beautifulSubsets = (nums, k) => {
  nums.sort((x1, x2) => x1 - x2);
  let a = 0,
    b = new Set();
  const dfs = (i) => {
    if (i == nums.length) {
      a++;
      return;
    }
    dfs(i + 1);
    const c = nums[i];
    if (!b.has(c - k)) {
      b.add(c);
      dfs(i + 1);
      b.delete(c);
    }
  };
  dfs(0);
  return a - 1;
};
```

## Different Ways to Add Parentheses

https://leetcode.com/problems/different-ways-to-add-parentheses/description/

```js
/
 * @param {string} expression
 * @return {number[]}
 */
const diffWaysToCompute = (expression) => {
  const dfs = (s) => {
    let a = [];
    for (let i = 0; i < s.length; i++) {
      const b = s[i];
      if (b != "+" && b != "-" && b != "*") continue;
      const l = dfs(s.slice(0, i)),
        r = dfs(s.slice(i + 1));
      for (let li of l) {
        for (let ri of r) {
          //a.push(eval(li+b+ri));
          if (b == "+") a.push(li + ri);
          if (b == "-") a.push(li - ri);
          if (b == "*") a.push(li * ri);
        }
      }
    }

    if (a.length == 0) a.push(Number(s));
    return a;
  };
  return dfs(expression);
};
```

## Construct the Lexicographically Largest Valid Sequence

https://leetcode.com/problems/construct-the-lexicographically-largest-valid-sequence/description/

```js
/
 * @param {number} n
 * @return {number[]}
 */
const constructDistancedSequence = (n) => {
  let a = Array(2 * n - 1).fill(0),
    b = Array(n + 1).fill(false);
  const dfs = (i) => {
    if (i == a.length) return true;
    if (a[i]) return dfs(i + 1);
    for (let ii = n; ii >= 1; ii--) {
      if (b[ii]) continue;
      if (ii == 1) {
        ((a[i] = 1), (b[1] = true));
        if (dfs(i + 1)) return true;
        ((a[i] = 0), (b[1] = false));
      } else {
        const j = i + ii;
        if (j >= a.length || a[j]) continue;
        ((a[i] = ii), (a[j] = ii), (b[ii] = true));
        if (dfs(i + 1)) return true;
        ((a[i] = 0), (a[j] = 0), (b[ii] = false));
      }
    }
    return false;
  };

  dfs(0);
  return a;
};
```

## Count Number of Maximum Bitwise-OR Subsets

https://leetcode.com/problems/count-number-of-maximum-bitwise-or-subsets/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const countMaxOrSubsets = (nums) => {
  let a = 0,
    b = 0;
  for (let i of nums) b |= i;
  const dfs = (i, mask) => {
    if (i == nums.length) {
      if (mask == b) a++;
      return;
    }
    dfs(i + 1, mask);
    dfs(i + 1, mask | nums[i]);
  };
  dfs(0, 0);
  return a;
};
```

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const countMaxOrSubsets = (nums) => {
  const n = nums.length;
  let a = 0,
    b = 0;
  for (let i of nums) b |= i;
  const dfs = (i, mask) => {
    if (mask == b) {
      a += 2  (n - i);
      return;
    }
    if (i == n) return;
    dfs(i + 1, mask);
    dfs(i + 1, mask | nums[i]);
  };
  dfs(0, 0);
  return a;
};
```

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const countMaxOrSubsets = (nums) => {
  const n = nums.length;
  let a = 0,
    b = 0;
  for (let i of nums) b |= i;
  let c = Array(n + 1).fill(0);
  for (let i = n - 1; i >= 0; i--) c[i] = c[i + 1] | nums[i];
  const dfs = (i, mask) => {
    if (mask == b) {
      a += 2  (n - i);
      return;
    }
    if (i == n) return;
    if ((mask | c[i]) != b) return;
    dfs(i + 1, mask);
    dfs(i + 1, mask | nums[i]);
  };
  dfs(0, 0);
  return a;
};
```

---

---

---

# Intervals

## Insert Interval -75 -150

https://neetcode.io/problems/insert-new-interval/question

```js
class Solution {
  /*
   * @param {number[][]} intervals
   * @param {number[]} newInterval
   * @return {number[][]}
   */
  insert(intervals, newInterval) {
    intervals.push(newInterval);
    intervals.sort((x1, x2) => x1[0] - x2[0]);
    let a = [intervals[0]];
    for (let [l, r] of intervals.slice(1)) {
      if (a.at(-1)[1] < l) a.push([l, r]);
      else a.at(-1)[1] = Math.max(a.at(-1)[1], r);
    }
    return a;
  }
}
```

```js
class Solution {
  /**
   * @param {number[][]} intervals
   * @param {number[]} newInterval
   * @return {number[][]}
   */
  insert(intervals, newInterval) {
    const n = intervals.length;
    let [a0, a1] = newInterval,
      b = [],
      i = 0;
    while (i < n && a0 > intervals[i][1]) {
      b.push(intervals[i]);
      i++;
    }
    if (i < n && intervals[i][0] <= a1) {
      a0 = Math.min(a0, intervals[i][0]);
      while (i < n && intervals[i][0] <= a1) {
        a1 = Math.max(a1, intervals[i][1]);
        i++;
      }
    }
    b.push([a0, a1], ...intervals.slice(i));
    return b;
  }
}
```

## Merge Intervals -75 -150

https://neetcode.io/problems/merge-intervals/question

```js
class Solution {
  /**
   * @param {number[][]} intervals
   * @return {number[][]}
   */
  merge(intervals) {
    intervals.sort((x1, x2) => x1[0] - x2[0]);
    let a = [],
      [b0, b1] = intervals[0];
    for (let [i0, i1] of intervals.slice(1)) {
      if (i0 > b1) {
        a.push([b0, b1]);
        [b0, b1] = [i0, i1];
      } else b1 = Math.max(b1, i1);
    }
    a.push([b0, b1]);
    return a;
  }
}
```

```js
class Solution {
  /**
   * @param {number[][]} intervals
   * @return {number[][]}
   */
  merge(intervals) {
    intervals.sort((x1, x2) => x1[0] - x2[0]);
    let a = [intervals[0]];
    for (let [i1, i2] of intervals.slice(1)) {
      if (a.at(-1)[1] < i1) a.push([i1, i2]);
      else a.at(-1)[1] = Math.max(a.at(-1)[1], i2);
    }
    return a;
  }
}
```

## Non overlapping Intervals -75 -150

https://neetcode.io/problems/non-overlapping-intervals/question

```js
class Solution {
  /**
   * @param {number[][]} intervals
   * @return {number}
   */
  eraseOverlapIntervals(intervals) {
    intervals.sort((x1, x2) => x1[0] - x2[0]);
    let a = 0,
      b = intervals[0][1];
    for (let [i0, i1] of intervals.slice(1)) {
      if (i0 >= b) b = i1;
      else {
        a++;
        b = Math.min(b, i1);
      }
    }
    return a;
  }
}
```

## Interval List Intersections

https://neetcode.io/problems/interval-list-intersections/question

```js
class Solution {
  /*
   * @param {number[][]} firstList
   * @param {number[][]} secondList
   * @return {number[][]}
   */
  intervalIntersection(firstList, secondList) {
    let a = [],
      i1 = 0,
      i2 = 0;
    while (i1 < firstList.length && i2 < secondList.length) {
      const [l1, r1] = firstList[i1],
        [l2, r2] = secondList[i2];
      const l = Math.max(l1, l2),
        r = Math.min(r1, r2);
      if (l <= r) a.push([l, r]);
      if (r1 < r2) i1++;
      else i2++;
    }
    return a;
  }
}
```

## Meeting Rooms II -75 -150

https://neetcode.io/problems/meeting-schedule-ii/question

```js
/**
 * Definition of Interval:
 * class Interval {
 *   constructor(start, end) {
 *     this.start = start;
 *     this.end = end;
 *   }
 * }
 */

class Solution {
  /**
   * @param {Interval[]} intervals
   * @returns {number}
   */
  minMeetingRooms(intervals) {
    let l = intervals.map((x) => x.start).sort((x1, x2) => x1 - x2),
      r = intervals.map((x) => x.end).sort((x1, x2) => x1 - x2);
    let a = 0,
      b = 0,
      i1 = 0,
      i2 = 0;
    while (i1 < l.length) {
      if (l[i1] < r[i2]) {
        i1++;
        b++;
      } else {
        i2++;
        b--;
      }
      a = Math.max(b, a);
    }
    return a;
  }
}
```

## Divide Intervals Into Minimum Number of Groups

https://leetcode.com/problems/divide-intervals-into-minimum-number-of-groups/description/

```js
/
 * @param {number[][]} intervals
 * @return {number}
 */
const minGroups = (intervals) => {
  let l = intervals.map((x) => x[0]).sort((x1, x2) => x1 - x2);
  let r = intervals.map((x) => x[1]).sort((x1, x2) => x1 - x2);
  let a = 0,
    b = 0,
    i1 = 0,
    i2 = 0;
  while (i1 < l.length) {
    if (l[i1] <= r[i2]) {
      (i1++, b++);
    } else {
      (i2++, b--);
    }
    a = Math.max(b, a);
  }
  return a;
};
```

```js
/
 * @param {number[][]} intervals
 * @return {number}
 */
const minGroups = (intervals) => {
  let a = Array(1e6 + 2).fill(0);
  for (let x of intervals) {
    a[x[0]]++;
    a[x[1] + 1]--;
  }
  for (let i = 1; i < a.length; i++) a[i] += a[i - 1];
  return Math.max(...a);
};
```

## Remove Covered Intervals

https://leetcode.com/problems/remove-covered-intervals/description/

```js
/
 * @param {number[][]} intervals
 * @return {number}
 */
const removeCoveredIntervals = (intervals) => {
  intervals.sort((x1, x2) => x1[0] - x2[0] || x2[1] - x1[1]);
  let a = 0,
    r0 = 0;
  for (let [l, r] of intervals) {
    if (r > r0) {
      a++;
      r0 = r;
    }
  }
  return a;
};
```

## Minimum Number of Arrows to Burst Baloons

https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/description/

```js
/
 * @param {number[][]} points
 * @return {number}
 */
const findMinArrowShots = (points) => {
  points.sort((x1, x2) => x1[1] - x2[1]);
  let a = 1,
    r0 = points[0][1];
  for (let [l, r] of points.slice(1)) {
    if (l <= r0) continue;
    a++;
    r0 = r;
  }
  return a;
};
```

## The Number of the Smallest Unoccupied Chair

https://leetcode.com/problems/the-number-of-the-smallest-unoccupied-chair/description/

```js
/
 * @param {number[][]} times
 * @param {number} targetFriend
 * @return {number}
 */
const smallestChair = (times, targetFriend) => {
  times = times.map((x, i) => [x[0], x[1], i]).sort((x1, x2) => x1[0] - x2[0]);
  const n = times.length;
  let a = Array(n).fill(0);
  for (let [l, r, i] of times) {
    let ii = 0;
    while (a[ii] > l) ii++;
    if (i == targetFriend) return ii;
    a[ii] = r;
  }
};
```

## Check if Grid can be Cut into Sections

https://leetcode.com/problems/check-if-grid-can-be-cut-into-sections/description/

```js
/
 * @param {number} n
 * @param {number[][]} rectangles
 * @return {boolean}
 */
const checkValidCuts = (n, rectangles) => {
  let x = rectangles.map((x) => [x[0], x[2]]).sort((x1, x2) => x1[0] - x2[0]);
  let y = rectangles.map((x) => [x[1], x[3]]).sort((x1, x2) => x1[0] - x2[0]);
  let a = 0,
    b = x[0][1];
  for (let [l, r] of x.slice(1)) {
    if (l >= b) {
      a++;
      if (a == 2) return true;
      b = r;
    } else b = Math.max(r, b);
  }
  ((a = 0), (b = y[0][1]));
  for (let [l, r] of y.slice(1)) {
    if (l >= b) {
      a++;
      if (a == 2) return true;
      b = r;
    } else b = Math.max(r, b);
  }
  return false;
};
```

## My Calendar I

https://neetcode.io/problems/my-calendar-i/question

```js
class MyCalendar {
  constructor() {
    this.a = [];
  }

  /*
   * @param {number} startTime
   * @param {number} endTime
   * @return {boolean}
   */
  book(startTime, endTime) {
    for (let [l, r] of this.a) {
      if (r > startTime && l < endTime) return false;
    }
    this.a.push([startTime, endTime]);
    return true;
  }
}
```

## My Calendar II

https://leetcode.com/problems/my-calendar-ii/description/

```js
const MyCalendarTwo = function () {
  this.a = [];
  this.b = [];
};

/
 * @param {number} startTime
 * @param {number} endTime
 * @return {boolean}
 */
MyCalendarTwo.prototype.book = function (startTime, endTime) {
  for (let [l, r] of this.b) if (l < endTime && startTime < r) return false;
  for (let [l, r] of this.a) {
    if (l < endTime && startTime < r) {
      this.b.push([Math.max(l, startTime), Math.min(r, endTime)]);
    }
  }
  this.a.push([startTime, endTime]);
  return true;
};

/
 * Your MyCalendarTwo object will be instantiated and called as such:
 * var obj = new MyCalendarTwo()
 * var param_1 = obj.book(startTime,endTime)
 */
```

## Count Days Without Meetings

https://leetcode.com/problems/count-days-without-meetings/description/

```js
/
 * @param {number} days
 * @param {number[][]} meetings
 * @return {number}
 */
const countDays = (days, meetings) => {
  meetings.sort((x1, x2) => x1[0] - x2[0]);
  let a = 0,
    r0 = 1,
    i = 1;
  for (let [l, r] of meetings) {
    if (l > i) a += l - i;
    r0 = Math.max(r, r0);
    i = r0 + 1;
  }
  return a + days - r0;
};
```

---

---

---

# Greedy

## Minimum Operations to Make Binary Array Elements Equal to One I

https://leetcode.com/problems/minimum-operations-to-make-binary-array-elements-equal-to-one-i/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const minOperations = (nums) => {
  let a = 0;
  for (let i = 0; i < nums.length - 2; i++) {
    if (nums[i]) continue;
    a++;
    [nums[i], nums[i + 1], nums[i + 2]] = [1, 1 - nums[i + 1], 1 - nums[i + 2]];
  }
  return !nums.at(-1) || !nums.at(-2) ? -1 : a;
};
```

## Buildings With an Ocean View

https://neetcode.io/problems/buildings-with-an-ocean-view/question

```js
class Solution {
  /*
   * @param {number[]} heights
   * @return {number[]}
   */
  findBuildings(heights) {
    let a = [],
      b = 0;
    for (let i = heights.length - 1; i >= 0; i--) {
      if (heights[i] <= b) continue;
      a.unshift(i);
      b = heights[i];
    }
    return a;
  }
}
```

## Minimum Length of String After Operations

https://leetcode.com/problems/minimum-length-of-string-after-operations/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minimumLength = (s) => {
  let a = {},
    b = 0;
  for (let c of s) a[c] = (a[c] ?? 0) + 1;
  for (let i of Object.values(a)) b += i % 2 ? 1 : 2;
  return b;
};
```

## Construct K Palindrome Strings

https://leetcode.com/problems/construct-k-palindrome-strings/description/

```js
/
 * @param {string} s
 * @param {number} k
 * @return {boolean}
 */
const canConstruct = (s, k) => {
  if (s.length < k) return false;
  let a = {},
    b = 0;
  for (let i of s) a[i] = (a[i] ?? 0) + 1;
  for (let i of Object.values(a)) b += i % 2 ? 1 : 0;
  return b <= k;
};
```

## Separate Black and White Balls

https://leetcode.com/problems/separate-black-and-white-balls/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minimumSteps = (s) => {
  let a = 0,
    b = [...s].map(Number);
  for (let i = 0; i < b.length - 1; i++) {
    if (!b[i]) continue;
    for (let ii = i + 1; ii < b.length; ii++) {
      if (b[ii]) continue;
      a++;
      [b[ii - 1], b[ii]] = [0, 1];
      i--;
      break;
    }
  }
  return a;
};
```

```js
/
 * @param {string} s
 * @return {number}
 */
const minimumSteps = (s) => {
  let a = 0,
    b = 0;
  for (let i = s.length - 1; i >= 0; i--) {
    if (s[i] == "0") a++;
    else b += a;
  }
  return b;
};
```

## Minimum Increment to Make Array Unique

https://leetcode.com/problems/minimum-increment-to-make-array-unique/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const minIncrementForUnique = (nums) => {
  nums.sort((x1, x2) => x1 - x2);
  let a = 0;
  for (let i = 1; i < nums.length; i++) {
    if (nums[i] > nums[i - 1]) continue;
    a += nums[i - 1] - nums[i] + 1;
    nums[i] = nums[i - 1] + 1;
  }
  return a;
};
```

## Maximum Subarray -75 -150

https://neetcode.io/problems/maximum-subarray/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  maxSubArray(nums) {
    let a = 0,
      b = -Infinity;
    for (let i of nums) {
      a += i;
      b = Math.max(b, a);
      a = a < 0 ? 0 : a;
    }
    return b;
  }
}
```

## Maximum Absolute Sum of Any Subarray

https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const maxAbsoluteSum = (nums) => {
  let a1 = nums[0],
    b1 = a1,
    a2 = a1,
    b2 = a2;
  for (let i = 1; i < nums.length; i++) {
    let c1 = a1 + nums[i],
      c2 = a2 + nums[i];
    if (nums[i] > c1) a1 = nums[i];
    else a1 = c1;
    b1 = Math.max(a1, b1);
    if (nums[i] < c2) a2 = nums[i];
    else a2 = c2;
    b2 = Math.min(a2, b2);
  }
  return Math.max(b1, -b2);
};
```

## Maximum Sum Circular Subarray

https://neetcode.io/problems/maximum-sum-circular-subarray/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  maxSubarraySumCircular(nums) {
    let a = nums[0],
      b = a,
      c = a,
      d = a,
      e = a;
    for (let i = 1; i < nums.length; i++) {
      a = Math.min(nums[i], a + nums[i]);
      b = Math.min(b, a);
      c = Math.max(nums[i], c + nums[i]);
      d = Math.max(d, c);
      e += nums[i];
    }
    return e == b ? d : Math.max(d, e - b);
  }
}
```

## Minimum Swaps to Group All 1's Together II

https://leetcode.com/problems/minimum-swaps-to-group-all-1s-together-ii/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const minSwaps = (nums) => {
  const n = nums.length,
    a = nums.reduce((a, x) => a + x, 0);
  let b = nums.slice(0, a).reduce((a, x) => a + x, 0),
    b0 = b;
  for (let i = a; i < n + a - 1; i++) {
    b += nums[i % n] - nums[(i - a) % n];
    b0 = Math.max(b, b0);
  }
  return a - b0;
};
```

## Longest Turbulent Subarray

https://neetcode.io/problems/longest-turbulent-subarray/question

```js
class Solution {
  /*
   * @param {number[]} arr
   * @return {number}
   */
  maxTurbulenceSize(arr) {
    let a = 1,
      a0 = 1;
    for (let i = 1; i < arr.length; i++) {
      if (arr[i] == arr[i - 1]) a = 1;
      else if (i == 1 || (arr[i - 1] - arr[i - 2]) * (arr[i] - arr[i - 1]) < 0)
        a++;
      else a = 2;
      a0 = Math.max(a, a0);
    }
    return a0;
  }
}
```

## Jump Game -75 -150

https://neetcode.io/problems/jump-game/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {boolean}
   */
  canJump(nums) {
    let a = 0;
    for (let i = 0; i < nums.length; i++) {
      if (i > a) return false;
      a = Math.max(a, i + nums[i]);
    }
    return true;
  }
}
```

## Jump Game II -150

https://neetcode.io/problems/jump-game-ii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  jump(nums) {
    let a = 0,
      l = 0,
      r = 0;
    while (r < nums.length - 1) {
      let b = 0;
      for (let i = l; i <= r; i++) b = Math.max(i + nums[i], b);
      [l, r] = [r + 1, b];
      a++;
    }
    return a;
  }
}
```

## Jump Game VII

https://neetcode.io/problems/jump-game-vii/question

```js
class Solution {
  /*
   * @param {string} s
   * @param {number} minJump
   * @param {number} maxJump
   * @return {boolean}
   */
  canReach(s, minJump, maxJump) {
    const n = s.length;
    let a = 0,
      q = [0];
    while (q.length) {
      const i = q.shift(),
        l = Math.max(i + minJump, a + 1),
        r = Math.min(i + maxJump, n - 1);
      for (let ii = l; ii <= r; ii++) {
        if (s[ii] == "0") {
          if (ii == n - 1) return true;
          q.push(ii);
        }
      }
      a = Math.max(r, a);
    }
    return false;
  }
}
```

## Gas Station -150

https://neetcode.io/problems/gas-station/question

```js
class Solution {
  /*
   * @param {number[]} gas
   * @param {number[]} cost
   * @return {number}
   */
  canCompleteCircuit(gas, cost) {
    const n = gas.length;
    let a = 0,
      l = 0,
      r = 0;
    while (l < n) {
      if (r - l == n) return l;
      a += gas[r % n] - cost[r % n];
      while (a < 0) {
        a += -gas[l] + cost[l];
        l++;
      }
      r++;
    }
    return -1;
  }
}
```

## Hand of Straights -150

https://neetcode.io/problems/hand-of-straights/question

```js
class Solution {
  /*
   * @param {number[]} hand
   * @param {number} groupSize
   * @return {boolean}
   */
  isNStraightHand(hand, groupSize) {
    if (hand.length % groupSize) return false;
    let a = [];
    for (let i of hand) a[i] = (a[i] ?? 0) + 1;
    for (let i = 0; i < a.length; i++) {
      while (a[i]) {
        for (let ii = i; ii < i + groupSize; ii++) {
          if (!a[ii]) return false;
          a[ii]--;
        }
      }
    }
    return true;
  }
}
```

## Minimum Number of Changes to Make Binary String Beautiful

https://leetcode.com/problems/minimum-number-of-changes-to-make-binary-string-beautiful/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minChanges = (s) => {
  let a = 0;
  for (let i = 0; i < s.length; i += 2) if (s[i] != s[i + 1]) a++;
  return a;
};
```

## Minimize Maximum of Array

https://leetcode.com/problems/minimize-maximum-of-array/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const minimizeArrayValue = (nums) => {
  let a = 0,
    b = 0;
  for (let i = 0; i < nums.length; i++) {
    a += nums[i];
    b = Math.max(Math.ceil(a / (i + 1)), b);
  }
  return b;
};
```

## Maximize Y-Sum by Picking a Triplet of Distinct X-Values

https://neetcode.io/problems/maximize-ysum-by-picking-a-triplet-of-distinct-xvalues/question

```js
class Solution {
  /*
   * @param {number[]} x
   * @param {number[]} y
   * @return {number}
   */
  maxSumDistinctTriplet(x, y) {
    let a = [];
    for (let i = 0; i < x.length; i++) a[x[i]] = Math.max(y[i], a[x[i]] ?? 0);
    a.sort((x1, x2) => x2 - x1);
    if (!a[2]) return -1;
    return a[0] + a[1] + a[2];
  }
}
```

## Minimum Difference Between Largest and Smallest Value in Three Moves

https://leetcode.com/problems/minimum-difference-between-largest-and-smallest-value-in-three-moves/description/

```js
/
 * @param {number[]} nums
 * @return {number}
 */
const minDifference = (nums) => {
  const n = nums.length;
  if (n < 5) return 0;
  nums.sort((x1, x2) => x1 - x2);
  return Math.min(
    nums[n - 4] - nums[0],
    nums[n - 3] - nums[1],
    nums[n - 2] - nums[2],
    nums[n - 1] - nums[3],
  );
};
```

## Maximum Total Importance of Roads

https://leetcode.com/problems/maximum-total-importance-of-roads/description/

```js
/
 * @param {number} n
 * @param {number[][]} roads
 * @return {number}
 */
const maximumImportance = (n, roads) => {
  let a = Array(n).fill(0);
  for (let [i1, i2] of roads) {
    (a[i1]++, a[i2]++);
  }
  a.sort((x1, x2) => x1 - x2);
  let b = 0;
  for (let i = 0; i < n; i++) b += a[i] * (i + 1);
  return b;
};
```

## Minimum Number of Pushes to Type Word II

https://leetcode.com/problems/minimum-number-of-pushes-to-type-word-ii/description/

```js
/
 * @param {string} word
 * @return {number}
 */
const minimumPushes = (word) => {
  let a = {};
  for (let i of word) a[i] = (a[i] ?? 0) + 1;
  let b = Object.values(a).sort((x1, x2) => x1 - x2);
  let c = 0,
    d = 0;
  while (b.length) {
    c += b.pop() * ((d >> 3) + 1);
    d++;
  }
  return c;
};
```

```js
/
 * @param {string} word
 * @return {number}
 */
const minimumPushes = (word) => {
  const a = {};
  for (let i of word) a[i] = (a[i] ?? 0) + 1;
  return Object.values(a)
    .sort((x1, x2) => x2 - x1)
    .reduce((a, x, i) => a + x * ((i >> 3) + 1), 0);
};
```

## Dota2 Senate

https://neetcode.io/problems/dota2-senate/question

```js
class Solution {
  /*
   * @param {string} senate
   * @return {string}
   */
  predictPartyVictory(senate) {
    const n = senate.length,
      r = [],
      d = [];
    for (let i = 0; i < n; i++) (senate[i] == "R" ? r : d).push(i);
    while (r.length && d.length) {
      const ri = r.shift(),
        di = d.shift();
      if (ri < di) r.push(ri + n);
      else d.push(di + n);
    }
    return r.length ? "Radiant" : "Dire";
  }
}
```

## Maximum Points You Can Obtain From Cards

https://neetcode.io/problems/maximum-points-you-can-obtain-from-cards/question

```js
class Solution {
  /*
   * @param {number[]} cardPoints
   * @param {number} k
   * @return {number}
   */
  maxScore(cardPoints, k) {
    let n = cardPoints.length,
      w = n - k,
      a = 0;
    for (let i = 0; i < w; i++) a += cardPoints[i];
    let b = a;
    for (let i = w; i < n; i++) {
      a += cardPoints[i] - cardPoints[i - w];
      b = Math.min(b, a);
    }
    return cardPoints.reduce((a, x) => a + x) - b;
  }
}
```

```js
class Solution {
  /
   * @param {number[]} cardPoints
   * @param {number} k
   * @return {number}
   */
  maxScore(cardPoints, k) {
    let a = cardPoints.slice(0, k).reduce((a, x) => a + x);
    let b = a;
    for (let i = 0; i < k; i++) {
      a -= cardPoints[k - 1 - i];
      a += cardPoints[cardPoints.length - 1 - i];
      b = Math.max(b, a);
    }
    return b;
  }
}
```

## Merge Triplets to Form Target -150

https://neetcode.io/problems/merge-triplets-to-form-target/question

```js
class Solution {
  /*
   * @param {number[][]} triplets
   * @param {number[]} target
   * @return {boolean}
   */
  mergeTriplets(triplets, target) {
    let a = [false, false, false];
    for (let i of triplets) {
      if (i[0] <= target[0] && i[1] <= target[1] && i[2] <= target[2]) {
        for (let ii = 0; ii < 3; ii++) if (i[ii] == target[ii]) a[ii] = true;
      }
    }
    return !!(a[0] && a[1] && a[2]);
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} triplets
   * @param {number[]} target
   * @return {boolean}
   */
  mergeTriplets(triplets, target) {
    let a = [];
    for (let i of triplets) {
      if (i[0] > target[0] || i[1] > target[1] || i[2] > target[2]) continue;
      let b = 0;
      b += i[0] == target[0];
      b += (i[1] == target[1]) * 2;
      b += (i[2] == target[2]) * 4;
      a.push(b);
    }
    let b = 0;
    for (let i of a) b |= i;
    return b == 7;
  }
}
```

## Partition Labels -150

https://neetcode.io/problems/partition-labels/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number[]}
   */
  partitionLabels(s) {
    let a = {},
      b = [];
    for (let i of s) a[i] = (a[i] ?? 0) + 1;
    let c = {},
      d = 0;
    for (let i of s) {
      c[i] = (c[i] ?? a[i]) - 1;
      d++;
      if (c[i]) continue;
      delete c[i];
      if (!Object.keys(c).length) {
        b.push(d);
        d = 0;
      }
    }
    return b;
  }
}
```

## Valid Parenthesis String -150

https://neetcode.io/problems/valid-parenthesis-string/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {boolean}
   */
  checkValidString(s) {
    let a = 0,
      b = 0;
    for (let i of s) {
      if (i == "(") [a, b] = [a + 1, b + 1];
      else if (i == ")") [a, b] = [a - 1, b - 1];
      else [a, b] = [a - 1, b + 1];
      if (b < 0) return false;
      a = Math.max(a, 0);
    }
    return a == 0;
  }
}
```

## Check if a Parentheses String Can Be Valid

https://leetcode.com/problems/check-if-a-parentheses-string-can-be-valid/description/

```js
/
 * @param {string} s
 * @param {string} locked
 * @return {boolean}
 */
const canBeValid = (s, locked) => {
  const n = s.length;
  if (n % 2) return false;
  let a = 0,
    b = 0;
  for (let i = 0; i < n; i++) {
    if (locked[i] == "0") {
      a++;
      continue;
    }
    b += s[i] == "(" ? 1 : -1;
    if (b < 0) {
      if (a < 1) return false;
      b++;
      a--;
    }
  }
  ((a = 0), (b = 0));
  for (let i = n - 1; i >= 0; i--) {
    if (locked[i] == "0") {
      a++;
      continue;
    }
    b += s[i] == ")" ? 1 : -1;
    if (b < 0) {
      if (a < 1) return false;
      b++;
      a--;
    }
  }
  return true;
};
```

```js
/
 * @param {string} s
 * @param {string} locked
 * @return {boolean}
 */
const canBeValid = (s, locked) => {
  const n = s.length;
  if (n % 2) return false;
  let a = 0;
  for (let i = 0; i < n; i++) {
    a += locked[i] == "0" || s[i] == "(" ? 1 : -1;
    if (a < 0) return false;
  }
  a = 0;
  for (let i = n - 1; i >= 0; i--) {
    a += locked[i] == "0" || s[i] == ")" ? 1 : -1;
    if (a < 0) return false;
  }
  return true;
};
```

## Eliminate Maximum Number of Monsters

https://leetcode.com/problems/eliminate-maximum-number-of-monsters/description/

```js
/
 * @param {number[]} dist
 * @param {number[]} speed
 * @return {number}
 */
const eliminateMaximum = (dist, speed) => {
  const n = dist.length;
  let a = Array(n);
  for (let i = 0; i < n; i++) a[i] = Math.ceil(dist[i] / speed[i]);
  a.sort((x1, x2) => x1 - x2);
  for (let i = a[0] | 0; i < n; i++) if (a[i] <= i) return i;
  return n;
};
```

## Two City Scheduling

https://neetcode.io/problems/two-city-scheduling/question

```js
class Solution {
  /*
   * @param {number[][]} costs
   * @return {number}
   */
  twoCitySchedCost(costs) {
    const n = costs.length / 2;
    costs.sort((x1, x2) => x1[0] - x1[1] - (x2[0] - x2[1]));
    let a = 0;
    for (let i = 0; i < n; i++) a += costs[i][0];
    for (let i = n; i < costs.length; i++) a += costs[i][1];
    return a;
  }
}
```

## Maximum Length of Pair Chain

https://leetcode.com/problems/maximum-length-of-pair-chain/description/

```js
/
 * @param {number[][]} pairs
 * @return {number}
 */
const findLongestChain = (pairs) => {
  pairs.sort((x1, x2) => x1[1] - x2[1]);
  let a = 0,
    b = -Infinity;
  for (let [l, r] of pairs) {
    if (l <= b) continue;
    a++;
    b = r;
  }
  return a;
};
```

## Best Sightseeing Pair

https://leetcode.com/problems/best-sightseeing-pair/description/

```js
/
 * @param {number[]} values
 * @return {number}
 */
const maxScoreSightseeingPair = (values) => {
  let a = 0,
    b = values[0];
  for (let i = 1; i < values.length; i++) {
    a = Math.max(b + values[i] - i, a);
    b = Math.max(values[i] + i, b);
  }
  return a;
};
```

## Make Lexicographically Smallest Array by Swapping Elements

https://leetcode.com/problems/make-lexicographically-smallest-array-by-swapping-elements/description/

```js
/
 * @param {number[]} nums
 * @param {number} limit
 * @return {number[]}
 */
const lexicographicallySmallestArray = (nums, limit) => {
  const n = nums.length;
  let a = nums.map((v, i) => [v, i]).sort((x1, x2) => x1[0] - x2[0]);
  for (let i1 = 0; i1 < n; ) {
    let i2 = i1 + 1;
    while (i2 < n && a[i2][0] - a[i2 - 1][0] <= limit) i2++;
    let b = a.slice(i1, i2);
    let c = b.map((x) => x[1]).sort((x1, x2) => x1 - x2);
    for (let i = 0; i < b.length; i++) nums[c[i]] = b[i][0];
    i1 = i2;
  }
  return nums;
};
```

## Minimum Deletions to Make Charavter Frequencies Unique

https://leetcode.com/problems/minimum-deletions-to-make-character-frequencies-unique/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minDeletions = (s) => {
  let a = {};
  for (let i of s) a[i] = (a[i] ?? 0) + 1;
  let b = Object.values(a).sort((x1, x2) => x2 - x1),
    c = 0;
  for (let i = 1; i < b.length; i++) {
    while (b[i] && b[i - 1] <= b[i]) {
      b[i]--;
      c++;
    }
  }
  return c;
};
```

## Minimum Deletions to Make String Balanced

https://leetcode.com/problems/minimum-deletions-to-make-string-balanced/description/

```js
/
 * @param {string} s
 * @return {number}
 */
const minimumDeletions = (s) => {
  let a = 0,
    b = 0;
  for (let i of s) {
    if (i == "b") b++;
    else a = Math.min(b, a + 1);
  }
  return a;
};
```

## Remove Colored Pieces if Both Neighbors are the Same Color

https://leetcode.com/problems/remove-colored-pieces-if-both-neighbors-are-the-same-color/description/

```js
/
 * @param {string} colors
 * @return {boolean}
 */
const winnerOfGame = (colors) => {
  const a = colors.split("B");
  const b = colors.split("A");
  const a1 = a.reduce((a, x) => a + Math.max(x.length - 2, 0), 0);
  const b1 = b.reduce((a, x) => a + Math.max(x.length - 2, 0), 0);
  return a1 > b1;
};
```

```js
/
 * @param {string} colors
 * @return {boolean}
 */
const winnerOfGame = (colors) => {
  let a = 0,
    b = 0;
  for (let i = 1; i < colors.length - 1; i++) {
    if (colors[i - 1] == colors[i] && colors[i] == colors[i + 1])
      colors[i] == "A" ? a++ : b++;
  }
  return a > b;
};
```

## Maximum Score From Removing Substrings

https://leetcode.com/problems/maximum-score-from-removing-substrings/description/

```js
/
 * @param {string} s
 * @param {number} x
 * @param {number} y
 * @return {number}
 */
const maximumGain = (s, x, y) => {
  let a = 0;
  const fn = (s, c1, c2, d) => {
    let c = [];
    for (let i of s) {
      if (i == c2 && c.at(-1) == c1) {
        c.pop();
        a += d;
      } else c.push(i);
    }
    return c;
  };

  if (x >= y) {
    s = fn(s, "a", "b", x);
    s = fn(s, "b", "a", y);
  } else {
    s = fn(s, "b", "a", y);
    s = fn(s, "a", "b", x);
  }
  return a;
};
```

## Maximum Element After Decreasing and Rearranging

https://leetcode.com/problems/maximum-element-after-decreasing-and-rearranging/description/

```js
/
 * @param {number[]} arr
 * @return {number}
 */
const maximumElementAfterDecrementingAndRearranging = (arr) => {
  arr.sort((x1, x2) => x1 - x2);
  let a = 1;
  for (let i = 1; i < arr.length; i++) a = Math.min(a + 1, arr[i]);
  return a;
};
```

## Number of Laser Beams in a Bank

https://leetcode.com/problems/number-of-laser-beams-in-a-bank/description/

```js
/
 * @param {string[]} bank
 * @return {number}
 */
const numberOfBeams = (bank) => {
  let a = bank.map((x) => x.replaceAll("0", "").length).filter((x) => x != 0);
  if (a.lenght == 0) return 0;
  let b = 0;
  for (let i = 1; i < a.length; i++) b += a[i - 1] * a[i];
  return b;
};
```

```js
/
 * @param {string[]} bank
 * @return {number}
 */
const numberOfBeams = (bank) => {
  let a = 0,
    b = 0;
  for (let i of bank) {
    const n = [...i].filter((x) => x == "1").length;
    if (n) {
      b += a * n;
      a = n;
    }
  }
  return b;
};
```

## Reveal Cards In Increasing Order

https://leetcode.com/problems/reveal-cards-in-increasing-order/description/

```js
/
 * @param {number[]} deck
 * @return {number[]}
 */
const deckRevealedIncreasing = (deck) => {
  const n = deck.length;
  let a = [...Array(n)].map((x, i) => i);
  let b = [];
  while (true) {
    b.push(a.shift());
    if (!a.length) break;
    a.push(a.shift());
  }
  deck.sort((x1, x2) => x1 - x2);
  let c = [];
  for (let i = 0; i < n; i++) c[b[i]] = deck[i];
  return c;
};
```

## Construct String With Repeat Limit

https://leetcode.com/problems/construct-string-with-repeat-limit/description/

```js
/
 * @param {string} s
 * @param {number} repeatLimit
 * @return {string}
 */
const repeatLimitedString = (s, repeatLimit) => {
  let a = {};
  for (let i of s) a[i] = (a[i] ?? 0) + 1;
  let b = Object.entries(a).sort().reverse();
  let c = "",
    i = 0;
  while (i < b.length) {
    if (b[i][1] > repeatLimit) {
      c += b[i][0].repeat(repeatLimit);
      b[i][1] -= repeatLimit;
      let i1 = i + 1;
      while (i1 < b.length && b[i1][1] == 0) i1++;
      if (i1 == b.length) break;
      c += b[i1][0];
      b[i1][1]--;
    } else {
      c += b[i1][0].repeat(b[i][1]);
      b[i][1] = 0;
      i++;
    }
  }
  return c;
};
```

```js
/
 * @param {string} s
 * @param {number} repeatLimit
 * @return {string}
 */
const repeatLimitedString = (s, repeatLimit) => {
  const a = Array(26).fill(0);
  for (let i of s) a[i.charCodeAt() - 97]++;
  let c = "";
  for (let i = 25; i >= 0; i--) {
    while (a[i]) {
      const n = Math.min(a[i], repeatLimit);
      c += String.fromCharCode(i + 97).repeat(n);
      a[i] -= n;
      if (!a[i]) break;
      let i1 = i - 1;
      while (i1 >= 0 && !a[j]) i1--;
      if (i1 < 0) return c;
      c += String.fromCharCode(i1 + 97);
      a[i1]--;
    }
  }
  return c;
};
```

## Find Valid Matrix Given Row and Column Sums

https://leetcode.com/problems/find-valid-matrix-given-row-and-column-sums/description/

```js
/
 * @param {number[]} rowSum
 * @param {number[]} colSum
 * @return {number[][]}
 */
const restoreMatrix = (rowSum, colSum) => {
  const l = rowSum.length,
    m = colSum.length;
  const a = Array(l)
    .fill()
    .map(() => Array(m).fill(0));
  for (let i = 0; i < l; i++) {
    for (let j = 0; j < m; j++) {
      const b = Math.min(rowSum[i], colSum[j]);
      ((a[i][j] = b), (rowSum[i] -= b), (colSum[j] -= b));
    }
  }
  return a;
};
```

## Score After Flipping Matrix

https://leetcode.com/problems/score-after-flipping-matrix/description/

```js
/
 * @param {number[][]} grid
 * @return {number}
 */
const matrixScore = (grid) => {
  const l = grid.length,
    m = grid[0].length;
  let a = l;
  for (let j = 1; j < m; j++) {
    let b = 0;
    for (let i = 0; i < l; i++) b += grid[i][j] == grid[i][0];
    a = a * 2 + Math.max(b, l - b);
  }
  return a;
};
```

## Maximum Matrix Sum

https://leetcode.com/problems/maximum-matrix-sum/description/

```js
/
 * @param {number[][]} matrix
 * @return {number}
 */
const maxMatrixSum = (matrix) => {
  const l = matrix.length;
  m = matrix[0].length;
  let a = 0,
    b = Infinity,
    c1 = 0;
  for (let i = 0; i < l; i++) {
    let c2 = 0;
    for (let j = 0; j < m; j++) {
      const d = matrix[i][j],
        e = Math.abs(d);
      a += e;
      b = e < b ? e : b;
      if (d < 0) c2++;
    }
    if (c2 % 2 != 0) c1++;
  }
  return c1 % 2 == 0 ? a : a - b * 2;
};
```

## Shortest Subarray to be Removed to Make Array Sorted

https://leetcode.com/problems/shortest-subarray-to-be-removed-to-make-array-sorted/description/

```js
/
 * @param {number[]} arr
 * @return {number}
 */
const findLengthOfShortestSubarray = (arr) => {
  const n = arr.length - 1;
  let l = 0,
    r = n;
  while (l < n && arr[l + 1] >= arr[l]) l++;
  if (l == n) return 0;
  while (r > 0 && arr[r - 1] <= arr[r]) r--;
  let a = Math.min(n - l, r),
    i = 0;
  while (i <= l && r <= n) {
    if (arr[i] <= arr[r]) {
      a = Math.min(r - i - 1, a);
      i++;
    } else r++;
  }
  return a;
};
```

## Max Chunks To Make Sorted

https://leetcode.com/problems/max-chunks-to-make-sorted/description/

```js
/
 * @param {number[]} arr
 * @return {number}
 */
const maxChunksToSorted = (arr) => {
  let a = 0,
    b = -1;
  for (let i = 0; i < arr.length; i++) {
    b = Math.max(arr[i], b);
    if (b == i) a++;
  }
  return a;
};
```

## Next Permutation

https://neetcode.io/problems/next-permutation/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {void} Do not return anything, modify nums in-place instead.
   */
  nextPermutation(nums) {
    const n = nums.length - 1;
    let i1 = n - 1,
      i2 = n;
    while (i1 >= 0 && nums[i1] >= nums[i1 + 1]) i1--;
    if (i1 >= 0) {
      while (nums[i2] <= nums[i1]) i2--;
      [nums[i1], nums[i2]] = [nums[i2], nums[i1]];
    }
    (i1++, (i2 = n));
    while (i1 < i2) {
      [nums[i1], nums[i2]] = [nums[i2], nums[i1]];
      (i1++, i2--);
    }
  }
}
```

## Maximum Swap

https://leetcode.com/problems/maximum-swap/description/

```js
/
 * @param {number} num
 * @return {number}
 */
const maximumSwap = (num) => {
  let a = (num + "").split("").map(Number);
  const n = a.length;
  for (let i = 0; i < n; i++) {
    if (a[i] == 9) continue;
    let b = 0,
      i0 = n;
    for (let ii = n - 1; ii > i; ii--) if (a[ii] > b) [b, i0] = [a[ii], ii];
    if (b <= a[i]) continue;
    [a[i], a[i0]] = [a[i0], a[i]];
    break;
  }
  return +a.map(String).join("");
};
```

## Maximal Score After Applying K Operations

https://leetcode.com/problems/maximal-score-after-applying-k-operations/description/

```js
/
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
const maxKelements = (nums, k) => {
  nums.sort((x1, x2) => x2 - x1);
  let a = 0,
    i1 = 0,
    i2 = 0,
    b = [];
  while (k--) {
    const c =
      i1 < nums.length && (i2 == b.length || nums[i1] >= b[i2])
        ? nums[i1++]
        : b[i2++];
    a += c;
    b.push(Math.ceil(c / 3));
  }
  return a;
};
```

## Maximum Frequency After Subarray Operation

https://neetcode.io/problems/maximum-frequency-after-subarray-operation/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  maxFrequency(nums, k) {
    const a = nums.filter((x) => x == k).length;
    let b = a;
    for (let i = 1; i <= 50; i++) {
      if (i == k) continue;
      let c = 0;
      for (let ii of nums) {
        if (ii == i) c++;
        else if (ii == k) c--;
        c = Math.max(0, c);
        b = Math.max(a + c, b);
      }
    }
    return b;
  }
}
```

---

---

---

# Graphs

## Count Servers that Communicate

https://neetcode.io/problems/count-servers-that-communicate/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  countServers(grid) {
    const m = grid.length,
      n = grid[0].length;
    let a = 0,
      r = Array(m).fill(0),
      c = Array(n).fill(0);
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j]) (a++, r[i]++, c[j]++);
      }
    }
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] && r[i] == 1 && c[j] == 1) a--;
      }
    }
    return a;
  }
}
```

## Find Champion II

https://leetcode.com/problems/find-champion-ii/description/

```js
/
 * @param {number} n
 * @param {number[][]} edges
 * @return {number}
 */
const findChampion = (n, edges) => {
  let a = Array(n).fill(0);
  for (let [u, v] of edges) a[v]++;
  let b = -1;
  for (let i = 0; i < n; i++) {
    if (a[i] == 0) {
      if (b != -1) return -1;
      b = i;
    }
  }
  return b;
};
```

## Number of Islands -75 -150

https://neetcode.io/problems/count-number-of-islands/question

```js
class Solution {
  /*
   * @param {character[][]} grid
   * @return {number}
   */
  numIslands(grid) {
    const m = grid.length,
      n = grid[0].length;
    let a = 0;
    const dfs = (y, x) => {
      if (y < 0 || x < 0 || y >= m || x >= n) return;
      if (grid[y][x] == "0") return;
      grid[y][x] = "0";
      dfs(y + 1, x);
      dfs(y - 1, x);
      dfs(y, x + 1);
      dfs(y, x - 1);
    };
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == "0") continue;
        a++;
        dfs(i, j);
      }
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {character[][]} grid
   * @return {number}
   */
  numIslands(grid) {
    const m = grid.length,
      n = grid[0].length;
    let a = 0;
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == "0") continue;
        a++;
        let q = [[i, j]];
        grid[i][j] = "0";
        while (q.length) {
          let q0 = [];
          for (const [y, x] of q) {
            for (const [dy, dx] of [
              [-1, 0],
              [0, -1],
              [1, 0],
              [0, 1],
            ]) {
              const y1 = y + dy,
                x1 = x + dx;
              if (y1 < 0 || y1 >= m || x1 < 0 || x1 >= n || grid[y1][x1] == "0")
                continue;
              grid[y1][x1] = "0";
              q0.push([y1, x1]);
            }
          }
          q = q0;
        }
      }
    }
    return a;
  }
}
```

## Max Area of Island -150

https://neetcode.io/problems/max-area-of-island/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  maxAreaOfIsland(grid) {
    const m = grid.length,
      n = grid[0].length;
    let a0 = 0,
      a;
    const dfs = (y, x) => {
      if (y < 0 || x < 0 || y >= m || x >= n) return;
      if (grid[y][x] != 1) return;
      a++;
      grid[y][x] = 0;
      dfs(y + 1, x);
      dfs(y - 1, x);
      dfs(y, x + 1);
      dfs(y, x - 1);
    };
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        a = 0;
        if (grid[i][j] == 1) dfs(i, j);
        a0 = Math.max(a, a0);
      }
    }
    return a0;
  }
}
```

## Maximum Number of Fish in a Grid

https://leetcode.com/problems/maximum-number-of-fish-in-a-grid/description/

```js
/
 * @param {number[][]} grid
 * @return {number}
 */
const findMaxFish = (grid) => {
  const m = grid.length,
    n = grid[0].length;
  let a0 = 0,
    a;
  const dfs = (y, x) => {
    if (y < 0 || x < 0 || y >= m || x >= n) return;
    if (!grid[y][x]) return;
    a += grid[y][x];
    grid[y][x] = 0;
    dfs(y + 1, x);
    dfs(y - 1, x);
    dfs(y, x + 1);
    dfs(y, x - 1);
  };
  for (let i = 0; i < m; i++) {
    for (let j = 0; j < n; j++) {
      a = 0;
      if (grid[i][j]) dfs(i, j);
      a0 = Math.max(a, a0);
    }
  }
  return a0;
};
```

## Clone Graph -75 -150

https://neetcode.io/problems/clone-graph/question

```js
/*
 * // Definition for a Node.
 * class Node {
 *     constructor(val = 0, neighbors = []) {
 *       this.val = val;
 *       this.neighbors = neighbors;
 *     }
 * }
 */

class Solution {
  /**
   * @param {Node} node
   * @return {Node}
   */
  cloneGraph(node) {
    if (!node) return null;
    let a = {};
    const dfs = (n) => {
      if (a[n.val]) return a[n.val];
      let b = new Node(n.val);
      a[n.val] = b;
      for (let i of n.neighbors) b.neighbors.push(dfs(i));
      return b;
    };
    return dfs(node);
  }
}
```

```js
class Solution {
  /**
   * @param {Node} node
   * @return {Node}
   */
  cloneGraph(node) {
    if (!node) return null;
    const a = new Map();
    const dfs = (n) => {
      if (a.has(n)) return a.get(n);
      let b = new Node(n.val);
      a.set(n, b);
      for (let i of n.neighbors) b.neighbors.push(dfs(i));
      return b;
    };
    return dfs(node);
  }
}
```

## Islands and Treasure -150

https://neetcode.io/problems/islands-and-treasure/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   */
  islandsAndTreasure(grid) {
    const m = grid.length,
      n = grid[0].length;
    let q = [];
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == 0) q.push([i, j]);
      }
    }
    let d = 0;
    while (q.length) {
      let q1 = [];
      while (q.length) {
        const [y, x] = q.pop();
        for (const [dy, dx] of [
          [1, 0],
          [-1, 0],
          [0, 1],
          [0, -1],
        ]) {
          const y1 = y + dy,
            x1 = x + dx;
          if (
            y1 < 0 ||
            x1 < 0 ||
            y1 >= m ||
            x1 >= n ||
            grid[y1][x1] != 2147483647
          )
            continue;
          grid[y1][x1] = d + 1;
          q1.push([y1, x1]);
        }
      }
      q = q1;
      d++;
    }
    return grid;
  }
}
```

## Rotting Fruit -150

https://neetcode.io/problems/rotting-fruit/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  orangesRotting(grid) {
    const m = grid.length,
      n = grid[0].length;
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == 0) grid[i][j] = -1;
        else if (grid[i][j] == 1) grid[i][j] = Infinity;
        else grid[i][j] = 0;
      }
    }
    const dfs = (y, x, d) => {
      if (y < 0 || x < 0 || y >= m || x >= n) return;
      if (grid[y][x] < d) return;
      grid[y][x] = d;
      dfs(y + 1, x, d + 1);
      dfs(y - 1, x, d + 1);
      dfs(y, x + 1, d + 1);
      dfs(y, x - 1, d + 1);
    };

    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == 0) dfs(i, j, 0);
      }
    }
    let a = 0;
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == Infinity) return -1;
        a = Math.max(a, grid[i][j]);
      }
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  orangesRotting(grid) {
    const m = grid.length,
      n = grid[0].length;
    let q = [];
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == 2) q.push([i, j]);
      }
    }
    let a = 0;
    while (q.length) {
      let q1 = [];
      while (q.length) {
        const [y, x] = q.pop();
        for (const [dy, dx] of [
          [1, 0],
          [-1, 0],
          [0, 1],
          [0, -1],
        ]) {
          const y1 = y + dy,
            x1 = x + dx;
          if (y1 < 0 || y1 >= m || x1 < 0 || x1 >= n || grid[y1][x1] != 1)
            continue;
          grid[y1][x1] = 2;
          q1.push([y1, x1]);
        }
      }
      if (q1.length) a++;
      q = q1;
    }
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == 1) return -1;
      }
    }
    return a;
  }
}
```

## Count Sub Islands

https://leetcode.com/problems/count-sub-islands/description/

```js
/
 * @param {number[][]} grid1
 * @param {number[][]} grid2
 * @return {number}
 */
const countSubIslands = (grid1, grid2) => {
  const m = grid1.length,
    n = grid1[0].length;
  let a = 0,
    b;
  const dfs = (y, x) => {
    if (y < 0 || x < 0 || y >= m || x >= n) return;
    if (grid2[y][x] != 1) return;
    if (grid1[y][x] != 1) b = 0;
    grid2[y][x] = 0;
    dfs(y + 1, x);
    dfs(y - 1, x);
    dfs(y, x + 1);
    dfs(y, x - 1);
  };
  for (let i = 0; i < m; i++) {
    for (let j = 0; j < n; j++) {
      if (grid2[i][j] == 1 && grid1[i][j] == 1) {
        b = 1;
        dfs(i, j);
        a += b;
      }
    }
  }
  return a;
};
```

## Pacific Atlantic Water Flow -75 -150

https://neetcode.io/problems/pacific-atlantic-water-flow/question

```js
class Solution {
  /*
   * @param {number[][]} heights
   * @return {number[][]}
   */
  pacificAtlantic(heights) {
    const m = heights.length,
      n = heights[0].length;
    const dfs = (y, x, v, a) => {
      if (y < 0 || x < 0 || y >= m || x >= n) return;
      if (a[y][x] || heights[y][x] < v) return;
      a[y][x] = true;
      const v0 = heights[y][x];
      dfs(y - 1, x, v0, a);
      dfs(y + 1, x, v0, a);
      dfs(y, x - 1, v0, a);
      dfs(y, x + 1, v0, a);
    };
    let a1 = Array(m)
      .fill()
      .map(() => Array(n).fill(false));
    let a2 = Array(m)
      .fill()
      .map(() => Array(n).fill(false));
    for (let i = 0; i < m; i++) {
      dfs(i, 0, 0, a1);
      dfs(i, n - 1, 0, a2);
    }
    for (let j = 0; j < n; j++) {
      dfs(0, j, 0, a1);
      dfs(m - 1, j, 0, a2);
    }
    let a = [];
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) if (a1[i][j] && a2[i][j]) a.push([i, j]);
    }
    return a;
  }
}
```

```js
class Solution {
  /**
   * @param {number[][]} heights
   * @return {number[][]}
   */
  pacificAtlantic(heights) {
    const m = heights.length,
      n = heights[0].length;
    let a1 = Array(m)
        .fill()
        .map((x) => Array(n).fill(false)),
      a2 = Array(m)
        .fill()
        .map((x) => Array(n).fill(false));
    const b = [
      [1, 0],
      [-1, 0],
      [0, 1],
      [0, -1],
    ];

    let q = [];
    for (let i = 0; i < m; i++) {
      a1[i][0] = true;
      q.push([i, 0]);
    }
    for (let j = 0; j < n; j++) {
      a1[0][j] = true;
      q.push([0, j]);
    }
    while (q.length) {
      let q1 = [];
      while (q.length) {
        const [y0, x0] = q.pop();
        for (let [dy, dx] of b) {
          const [y1, x1] = [y0 + dy, x0 + dx];
          if (y1 < 0 || y1 >= m || x1 < 0 || x1 >= n) continue;
          if (a1[y1][x1] || heights[y1][x1] < heights[y0][x0]) continue;
          a1[y1][x1] = true;
          q1.push([y1, x1]);
        }
      }
      q = q1;
    }

    for (let i = 0; i < m; i++) {
      a2[i][n - 1] = true;
      q.push([i, n - 1]);
    }
    for (let j = 0; j < n; j++) {
      a2[m - 1][j] = true;
      q.push([m - 1, j]);
    }
    while (q.length) {
      let q1 = [];
      while (q.length) {
        const [y0, x0] = q.pop();
        for (let [dy, dx] of b) {
          const [y1, x1] = [y0 + dy, x0 + dx];
          if (y1 < 0 || y1 >= m || x1 < 0 || x1 >= n) continue;
          if (a2[y1][x1] || heights[y1][x1] < heights[y0][x0]) continue;
          a2[y1][x1] = true;
          q1.push([y1, x1]);
        }
      }
      q = q1;
    }

    let c = [];
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) if (a1[i][j] && a2[i][j]) c.push([i, j]);
    }
    return c;
  }
}
```

## Surrounded Regions -150

https://neetcode.io/problems/surrounded-regions/question

```js
class Solution {
  /*
   * @param {character[][]} board
   * @return {void} Do not return anything, modify board in-place instead.
   */
  solve(board) {
    const m = board.length,
      n = board[0].length;
    const dfs = (y, x) => {
      if (y < 0 || x < 0 || y >= m || x >= n) return;
      if (board[y][x] != "O") return;
      board[y][x] = "@";
      dfs(y - 1, x);
      dfs(y + 1, x);
      dfs(y, x - 1);
      dfs(y, x + 1);
    };
    for (let i = 0; i < m; i++) {
      dfs(i, 0);
      dfs(i, n - 1);
    }
    for (let j = 0; j < n; j++) {
      dfs(0, j);
      dfs(m - 1, j);
    }
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) board[i][j] = board[i][j] == "@" ? "O" : "X";
    }
  }
}
```

## Reorder Routes to Make All Paths Lead to the City Zero

https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/description/

```js
/
 * @param {number} n
 * @param {number[][]} connections
 * @return {number}
 */
const minReorder = (n, connections) => {
  let a = Array(n)
      .fill()
      .map((x) => []),
    b = Array(n).fill(false),
    c = 0;
  for (let [i1, i2] of connections) {
    a[i1].push(-i2);
    a[i2].push(i1);
  }
  const dfs = (i) => {
    b[i] = true;
    for (let ii of a[i]) {
      const d = ii < 0;
      if (d) ii = -ii;
      if (b[ii]) continue;
      if (d) c++;
      dfs(ii);
    }
  };
  dfs(0);
  return c;
};
```

## Snakes and Ladders

https://leetcode.com/problems/snakes-and-ladders/description/

```js
/
 * @param {number[][]} board
 * @return {number}
 */
const snakesAndLadders = (board) => {
  const n = board.length;
  board.reverse();
  let a = [0];
  for (let i = 0; i < n; i++) {
    if (i % 2 == 0) a = [...a, ...board[i]];
    else a = [...a, ...board[i].reverse()];
  }
  let q = [1],
    vst = Array(n**2 + 1).fill(false),
    b = 1;
  vst[1] = true;
  while (q.length) {
    let q0 = [];
    while (q.length) {
      const i = q.pop();
      for (let ii = i + 1; ii <= i + 6; ii++) {
        const c = a[ii] == -1 ? ii : a[ii];
        if (c == n**2) return b;
        if (!vst[c]) {
          vst[c] = true;
          q0.push(c);
        }
      }
    }
    q = q0;
    b++;
  }
  return -1;
};
```

## Open The Lock

https://neetcode.io/problems/open-the-lock/question

```js
class Solution {
  /*
   * @param {string[]} deadends
   * @param {string} target
   * @return {number}
   */
  openLock(deadends, target) {
    let vst = Array(10000).fill(false),
      q = ["0000"],
      a = 0;
    vst[0] = true;
    while (q.length) {
      let q0 = [];
      while (q.length) {
        const b = q.pop();
        if (deadends.includes(b)) continue;
        if (b == target) return a;
        const b0 = b.split("");
        for (let i = 0; i < 4; i++) {
          let b1 = [...b0];
          let c1 = ((+b0[i] + 1) % 10) + "";
          let c2 = ((+b0[i] + 9) % 10) + "";
          b1[i] = c1;
          let b2 = b1.join("");
          if (!vst[+b2]) {
            vst[+b2] = true;
            q0.push(b2);
          }
          b1[i] = c2;
          b2 = b1.join("");
          if (!vst[+b2]) {
            vst[+b2] = true;
            q0.push(b2);
          }
        }
      }
      q = q0;
      a++;
    }
    return -1;
  }
}
```

## Find Eventual Safe States

https://leetcode.com/problems/find-eventual-safe-states/description/

```js
/
 * @param {number[][]} graph
 * @return {number[]}
 */
const eventualSafeNodes = (graph) => {
  const n = graph.length;
  let vst = Array(n).fill(0),
    a = [];
  const dfs = (i) => {
    if (vst[i]) return vst[i] == 2;
    vst[i] = 1;
    for (let ii of graph[i]) if (!dfs(ii)) return false;
    vst[i] = 2;
    return true;
  };
  for (let i = 0; i < n; i++) if (dfs(i)) a.push(i);
  return a;
};
```

## Course Schedule -75 -150

https://neetcode.io/problems/course-schedule/question

```js
class Solution {
  /**
   * @param {number} numCourses
   * @param {number[][]} prerequisites
   * @return {boolean}
   */
  canFinish(numCourses, prerequisites) {
    const n = numCourses;
    let a = Array(n)
      .fill()
      .map((x) => []);
    for (let [i1, i2] of prerequisites) a[i1].push(i2);
    let b = Array(n).fill(0);

    const dfs = (i) => {
      if (b[i] == 1) return false;
      if (b[i] == 2) return true;
      b[i] = 1;
      for (let ii of a[i]) if (!dfs(ii)) return false;
      b[i] = 2;
      return true;
    };

    for (let i = 0; i < n; i++) if (!b[i] && !dfs(i)) return false;
    return true;
  }
}
```

```js
class Solution {
  /**
   * @param {number} numCourses
   * @param {number[][]} prerequisites
   * @return {boolean}
   */
  canFinish(numCourses, prerequisites) {
    const n = numCourses;
    let a = Array(n)
      .fill()
      .map((x) => []);
    let b = Array(n).fill(0);
    for (let [i1, i2] of prerequisites) {
      a[i2].push(i1);
      b[i1]++;
    }
    let q = [];
    for (let i = 0; i < n; i++) if (b[i] == 0) q.push(i);
    let c = 0,
      d = 0;
    while (d < q.length) {
      const e = q[d++];
      c++;
      for (let i of a[e]) {
        b[i]--;
        if (b[i] == 0) q.push(i);
      }
    }
    return c == n;
  }
}
```

## Course Schedule II -150

https://neetcode.io/problems/course-schedule-ii/question

```js
class Solution {
  /*
   * @param {number} numCourses
   * @param {number[][]} prerequisites
   * @return {number[]}
   */
  findOrder(numCourses, prerequisites) {
    let a = Array(numCourses)
      .fill()
      .map(() => []);
    for (let [i1, i2] of prerequisites) a[i1].push(i2);
    let vst = Array(numCourses).fill(0);
    let b = [];
    const dfs = (i) => {
      if (vst[i] == 1) return false;
      if (vst[i] == 2) return true;
      vst[i] = 1;
      for (let ii of a[i]) if (!dfs(ii)) return false;
      vst[i] = 2;
      b.push(i);
      return true;
    };
    for (let i = 0; i < numCourses; i++) {
      if (!dfs(i)) return [];
    }
    return b;
  }
}
```

## Graph Valid Tree -75 -150

https://neetcode.io/problems/valid-tree/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} edges
   * @returns {boolean}
   */
  validTree(n, edges) {
    if (edges.length != n - 1) return false;
    let a = Array(n)
      .fill()
      .map((x) => []);
    for (let [i1, i2] of edges) {
      a[i1].push(i2);
      a[i2].push(i1);
    }
    let b = Array(n).fill(false),
      c = 0;

    const dfs = (i) => {
      b[i] = true;
      c++;
      for (let ii of a[i]) if (!b[ii]) dfs(ii);
      return false;
    };

    dfs(0);
    return c == n;
  }
}
```

```js
class Solution {
  /*
- @param {number} n
- @param {number[][]} edges
- @returns {boolean}
   */
  validTree(n, edges) {
    if (edges.length != n - 1) return false;
    let a = Array(n)
      .fill()
      .map((_, i) => i);
    for (let [i1, i2] of edges) {
      while (a[i1] != i1) i1 = a[i1];
      while (a[i2] != i2) i2 = a[i2];
      if (a[i1] == a[i2]) return false;
      a[i2] = i1;
    }
    return true;
  }
}
```

```js
class Solution {
  /*
- @param {number} n
- @param {number[][]} edges
- @returns {boolean}
   */
  validTree(n, edges) {
    if (edges.length != n - 1) return false;
    let a = Array(n)
      .fill()
      .map((_, i) => i);
    const find = (i) => {
      while (a[i] != i) {
        a[i] = a[a[i]];
        i = a[i];
      }
      return i;
    };
    for (let [i1, i2] of edges) {
      let b1 = find(i1),
        b2 = find(i2);
      if (b1 == b2) return false;
      a[b1] = b2;
    }
    return true;
  }
}
```

## Course Schedule IV

https://neetcode.io/problems/course-schedule-iv/question

```js
class Solution {
  /*
   * @param {number} numCourses
   * @param {number[][]} prerequisites
   * @param {number[][]} queries
   * @return {boolean[]}
   */
  checkIfPrerequisite(numCourses, prerequisites, queries) {
    const n = numCourses;
    let a = Array(n)
      .fill()
      .map(() => Array(n).fill(false));
    for (let [x, y] of prerequisites) a[x][y] = true;
    for (let k = 0; k < n; k++) {
      for (let i = 0; i < n; i++) {
        for (let j = 0; j < n; j++) {
          if (a[i][k] && a[k][j]) a[i][j] = true;
        }
      }
    }
    return queries.map(([x, y]) => a[x][y]);
  }
}
```

## Check if Move is Legal

https://leetcode.com/problems/check-if-move-is-legal/description/

```js
/
 * @param {character[][]} board
 * @param {number} rMove
 * @param {number} cMove
 * @param {character} color
 * @return {boolean}
 */
const checkMove = (board, rMove, cMove, color) => {
  const n = 8;
  const dirs = [
    [-1, -1],
    [-1, 0],
    [-1, 1],
    [0, -1],
    [0, 1],
    [1, -1],
    [1, 0],
    [1, 1],
  ];
  const a = color == "B" ? "W" : "B";
  for (let [dy, dx] of dirs) {
    let y = rMove + dy,
      x = cMove + dx,
      b = 0;
    while (y >= 0 && y < n && x >= 0 && x < n && board[y][x] == a) {
      ((y += dy), (x += dx), b++);
    }
    if (b > 0 && y >= 0 && y < n && x >= 0 && x < n && board[y][x] == color)
      return true;
  }
  return false;
};
```

## Shortest Bridge

https://neetcode.io/problems/shortest-bridge/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  shortestBridge(grid) {
    const n = grid.length,
      d = [
        [-1, 0],
        [0, -1],
        [1, 0],
        [0, 1],
      ];
    let q = [];
    const dfs = (y, x) => {
      if (y < 0 || x < 0 || y >= n || x >= n || grid[y][x] != 1) return;
      grid[y][x] = 2;
      q.push([y, x]);
      for (let [dy, dx] of d) dfs(y + dy, x + dx);
    };
    for (let y = 0; y < n; y++) {
      let f = false;
      for (let x = 0; x < n; x++) {
        if (grid[y][x] == 1) {
          dfs(y, x);
          f = true;
          break;
        }
      }
      if (f) break;
    }

    let a = 0;
    while (q.length) {
      let q0 = q;
      q = [];
      for (let [y, x] of q0) {
        for (let [dy, dx] of d) {
          let y1 = y + dy,
            x1 = x + dx;
          if (y1 < 0 || x1 < 0 || y1 >= n || x1 >= n) continue;
          if (grid[y1][x1] == 1) return a;
          if (grid[y1][x1] == 0) {
            grid[y1][x1] = 2;
            q.push([y1, x1]);
          }
        }
      }
      a++;
    }
  }
}
```

## Shortest Path in Binary Matrix

https://neetcode.io/problems/shortest-path-in-binary-matrix/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  shortestPathBinaryMatrix(grid) {
    const n = grid.length;
    if (grid[0][0] || grid[n - 1][n - 1]) return -1;
    const d = [
      [-1, -1],
      [-1, 0],
      [-1, 1],
      [0, -1],
      [0, 1],
      [1, -1],
      [1, 0],
      [1, 1],
    ];
    let q = [[0, 0]];
    grid[0][0] = 1;
    let a = 1;
    while (q.length) {
      let q0 = q;
      q = [];
      for (let [y, x] of q0) {
        if (y == n - 1 && x == n - 1) return a;
        for (let [dy, dx] of d) {
          let y1 = y + dy,
            x1 = x + dx;
          if (y1 < 0 || x1 < 0 || y1 >= n || x1 >= n) continue;
          if (grid[y1][x1]) continue;
          grid[y1][x1] = 1;
          q.push([y1, x1]);
        }
      }
      a++;
    }
    return -1;
  }
}
```

## Number of Connected Components in an Undirected Graph -75 -150

https://neetcode.io/problems/count-connected-components/question

```js
class Solution {
  /**
   * @param {number} n
   * @param {number[][]} edges
   * @returns {number}
   */
  countComponents(n, edges) {
    let a = Array(n)
        .fill()
        .map((x) => []),
      b = Array(n).fill(false),
      c = 0;
    for (let [i1, i2] of edges) {
      a[i1].push(i2);
      a[i2].push(i1);
    }
    const dfs = (i) => {
      b[i] = true;
      for (let ii of a[i]) if (!b[ii]) dfs(ii);
    };
    for (let i = 0; i < n; i++) {
      if (b[i]) continue;
      c++;
      dfs(i);
    }
    return c;
  }
}
```

```js
class Solution {
  /**
   * @param {number} n
   * @param {number[][]} edges
   * @returns {number}
   */
  countComponents(n, edges) {
    let a = Array(n)
      .fill()
      .map((_, i) => i);
    for (let [i1, i2] of edges) {
      while (a[i1] != i1) i1 = a[i1];
      while (a[i2] != i2) i2 = a[i2];
      if (i1 != i2) {
        a[i2] = i1;
        n--;
      }
    }
    return n;
  }
}
```

```js
class Solution {
  /**
   * @param {number} n
   * @param {number[][]} edges
   * @returns {number}
   */
  countComponents(n, edges) {
    let a = Array(n)
      .fill()
      .map((_, i) => i);
    for (let [i1, i2] of edges) {
      while (a[i1] != i1) {
        a[i1] = a[a[i1]];
        i1 = a[i1];
      }
      while (a[i2] != i2) {
        a[i2] = a[a[i2]];
        i2 = a[i2];
      }
      if (i1 != i2) {
        a[i2] = i1;
        n--;
      }
    }
    return n;
  }
}
```

## Redundant Connection -150

https://neetcode.io/problems/redundant-connection/question

```js
class Solution {
  /*
   * @param {number[][]} edges
   * @return {number[]}
   */
  findRedundantConnection(edges) {
    const n = edges.length;
    let a = Array(n + 1)
      .fill()
      .map((x) => []);
    const dfs = (i1, i2, vst) => {
      if (i1 == i2) return true;
      vst[i1] = true;
      for (let ii of a[i1]) {
        if (!vst[ii] && dfs(ii, i2, vst)) return true;
      }
      return false;
    };
    for (let [i1, i2] of edges) {
      if (dfs(i1, i2, Array(n + 1).fill(false))) return [i1, i2];

      a[i1].push(i2);
      a[i2].push(i1);
    }
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} edges
   * @return {number[]}
   */
  findRedundantConnection(edges) {
    const n = edges.length;
    let a = Array(n + 1)
      .fill()
      .map((_, i) => i);
    const find = (i) => {
      if (a[i] == i) return i;
      return (a[i] = find(a[i]));
    };
    for (let [i1, i2] of edges) {
      let b1 = find(i1),
        b2 = find(i2);
      if (b1 == b2) return [i1, i2];
      a[b1] = b2;
    }
  }
}
```

## Accounts Merge

https://neetcode.io/problems/accounts-merge/question

```js
class Solution {
  /*
   * @param {string[][]} accounts
   * @return {string[][]}
   */
  accountsMerge(accounts) {
    const n = accounts.length;
    let a = Array(n)
      .fill()
      .map((_, i) => i);
    let b = Array(n).fill(1);

    const find = (i) => {
      while (a[i] != i) {
        a[i] = a[a[i]];
        i = a[i];
      }
      return i;
    };

    const union = (i1, i2) => {
      ((i1 = find(i1)), (i2 = find(i2)));
      if (i1 == i2) return;
      if (b[i1] < b[i2]) [i1, i2] = [i2, i1];
      a[i2] = i1;
      b[i1] += b[i2];
    };

    let c = new Map();

    for (let i = 0; i < n; i++) {
      for (let j = 1; j < accounts[i].length; j++) {
        let s = accounts[i][j];
        if (c.has(s)) union(i, c.get(s));
        else c.set(s, i);
      }
    }

    let d = new Map();
    for (let [s, i] of c) {
      let ii = find(i);
      if (!d.has(ii)) d.set(ii, []);
      d.get(ii).push(s);
    }

    let e = [];
    for (let [i, strs] of d) {
      strs.sort();
      e.push([accounts[i][0], ...strs]);
    }
    return e;
  }
}
```

## Find Closest Node to Given Two Nodes

https://neetcode.io/problems/find-closest-node-to-given-two-nodes/question

```js
class Solution {
  /*
   * @param {number[]} edges
   * @return {number}
   */
  closestMeetingNode(edges, node1, node2) {
    const n = edges.length;
    const fn = (i) => {
      let d = Array(n).fill(-1),
        x = 0;
      while (i != -1 && d[i] == -1) {
        d[i] = x++;
        i = edges[i];
      }
      return d;
    };

    let d1 = fn(node1),
      d2 = fn(node2);
    let a = -1,
      b = Infinity;
    for (let i = 0; i < n; i++) {
      if (d1[i] != -1 && d2[i] != -1) {
        let d = Math.max(d1[i], d2[i]);
        if (d < b) [a, b] = [i, d];
      }
    }
    return a;
  }
}
```

## As Far from Land as Possible

https://neetcode.io/problems/as-far-from-land-as-possible/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  maxDistance(grid) {
    const n = grid.length;
    const a = grid.flat().reduce((a, x) => a + x);
    if (a == 0 || a == n ** 2) return -1;
    let q = [];
    for (let i = 0; i < n; i++) {
      for (let j = 0; j < n; j++) if (grid[i][j] == 1) q.push([i, j]);
    }
    let b = -1;
    const d = [
      [0, 1],
      [0, -1],
      [1, 0],
      [-1, 0],
    ];
    while (q.length) {
      b++;
      let q0 = [];
      for (let [y0, x0] of q) {
        for (let [dy, dx] of d) {
          const x = x0 + dx,
            y = y0 + dy;
          if (x < 0 || x >= n || y < 0 || y >= n) continue;
          if (grid[y][x] == 0) {
            q0.push([y, x]);
            grid[y][x] = 1;
          }
        }
      }
      q = q0;
    }
    return b;
  }
}
```

## Shortest Path with Alternating Colors

https://neetcode.io/problems/shortest-path-with-alternating-colors/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} redEdges
   * @param {number[][]} blueEdges
   * @returns {number[]}
   */
  shortestAlternatingPaths(n, redEdges, blueEdges) {
    let a1 = Array(n)
        .fill()
        .map((x) => []),
      a2 = Array(n)
        .fill()
        .map((x) => []);
    for (let [i1, i2] of redEdges) if (i2) a1[i1].push(i2);
    for (let [i1, i2] of blueEdges) if (i2) a2[i1].push(i2);
    let v1 = Array(n).fill(false),
      v2 = Array(n).fill(false);
    ((v1[0] = true), (v2[0] = true));
    let b = Array(n).fill(-1);
    b[0] = 0;
    let q1 = [0],
      q2 = [0];
    let c = 0;
    while (q1.length || q2.length) {
      c++;
      let q10 = [],
        q20 = [];
      for (let i of q1) {
        for (let ii of a2[i]) {
          if (v2[ii]) continue;
          v2[ii] = true;
          if (b[ii] == -1) b[ii] = c;
          q20.push(ii);
        }
      }
      for (let i of q2) {
        for (let ii of a1[i]) {
          if (v1[ii]) continue;
          v1[ii] = true;
          if (b[ii] == -1) b[ii] = c;
          q10.push(ii);
        }
      }
      q1 = q10;
      q2 = q20;
    }
    return b;
  }
}
```

## Minimun Fuel Cost to Report to the Capital

https://neetcode.io/problems/minimum-fuel-cost-to-report-to-the-capital/question

```js
class Solution {
  /*
   * @param {number} seats
   * @param {number[][]} roads
   * @returns {number}
   */
  minimumFuelCost(roads, seats) {
    const n = roads.length + 1;
    let a = Array(n)
      .fill()
      .map((x) => []);
    for (let [i1, i2] of roads) {
      a[i1].push(i2);
      a[i2].push(i1);
    }
    let p = Array(n).fill(-1);
    let q = [0];
    for (let i of q) {
      for (let ii of a[i]) {
        if (ii == p[i]) continue;
        p[ii] = i;
        q.push(ii);
      }
    }
    let c = Array(n).fill(1);
    let d = 0;
    for (let i = q.length - 1; i > 0; i--) {
      let e = q[i];
      d += Math.ceil(c[e] / seats);
      c[p[e]] += c[e];
    }
    return d;
  }
}
```

## Minimum Score of a Path between Two Cities

https://neetcode.io/problems/minimum-score-of-a-path-between-two-cities/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} roads
   * @returns {number}
   */
  minScore(n, roads) {
    let a = Array(n + 1)
      .fill()
      .map((x) => []);
    for (let [i1, i2, d] of roads) {
      a[i1].push([i2, d]);
      a[i2].push([i1, d]);
    }
    let q = [1],
      vst = Array(n + 1).fill(false);
    vst[1] = true;
    let b = Infinity;
    while (q.length) {
      let q0 = [];
      for (let i of q) {
        for (let [ii, d] of a[i]) {
          b = Math.min(b, d);
          if (vst[ii]) continue;
          vst[ii] = true;
          q0.push(ii);
        }
      }
      q = q0;
    }
    return b;
  }
}
```

## Number of Closed Islands

https://neetcode.io/problems/number-of-closed-islands/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  closedIsland(grid) {
    const m = grid.length,
      n = grid[0].length;
    let a = 0,
      b;

    const dfs = (y, x) => {
      let q = [[y, x]];
      while (q.length) {
        let [y, x] = q.pop();
        if (y < 0 || y >= m || x < 0 || x >= n) {
          b = true;
          continue;
        }
        if (grid[y][x]) continue;
        grid[y][x] = 1;
        q.push([y - 1, x]);
        q.push([y + 1, x]);
        q.push([y, x - 1]);
        q.push([y, x + 1]);
      }
    };

    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j]) continue;
        a++;
        b = false;
        dfs(i, j);
        if (b) a--;
      }
    }
    return a;
  }
}
```

## Number of Enclaves

https://neetcode.io/problems/number-of-enclaves/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  numEnclaves(grid) {
    const m = grid.length,
      n = grid[0].length;

    const dfs = (y, x) => {
      if (y < 0 || y >= m || x < 0 || x >= n || !grid[y][x]) return;
      grid[y][x] = 0;
      dfs(y - 1, x);
      dfs(y + 1, x);
      dfs(y, x - 1);
      dfs(y, x + 1);
    };

    for (let i = 0; i < m; i++) {
      if (grid[i][0]) dfs(i, 0);
      if (grid[i][n - 1]) dfs(i, n - 1);
    }
    for (let j = 0; j < n; j++) {
      if (grid[0][j]) dfs(0, j);
      if (grid[m - 1][j]) dfs(m - 1, j);
    }
    return grid.flat().reduce((a, x) => a + x);
  }
}
```

## Number of Provinces

https://neetcode.io/problems/number-of-provinces/question

```js
class Solution {
  /*
   * @param {number[][]} isConnected
   * @return {number}
   */
  findCircleNum(isConnected) {
    const n = isConnected.length;
    let vst = Array(n).fill(false),
      a = 0;
    const dfs = (i) => {
      vst[i] = true;
      for (let j = 0; j < n; j++) {
        if (isConnected[i][j] && !vst[j]) dfs(j);
      }
    };

    for (let i = 0; i < n; i++) {
      if (vst[i]) continue;
      a++;
      dfs(i);
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} isConnected
   * @return {number}
   */
  findCircleNum(isConnected) {
    const n = isConnected.length;
    let a = Array(n)
      .fill()
      .map((_, i) => i);
    let b = Array(n).fill(1);
    let c = n;
    const find = (i) => {
      while (i != a[i]) {
        a[i] = a[a[i]];
        i = a[i];
      }
      return i;
    };
    const union = (i, j) => {
      i = find(i);
      j = find(j);
      if (i == j) return;
      if (b[i] < b[j]) [i, j] = [j, i];
      a[j] = i;
      b[i] += b[j];
      c--;
    };
    for (let i = 0; i < n; i++) {
      for (let j = i + 1; j < n; j++) {
        if (isConnected[i][j]) union(i, j);
      }
    }
    return c;
  }
}
```

## Regions Cut By Slashes

https://neetcode.io/problems/regions-cut-by-slashes/question

```js
class Solution {
  regionsBySlashes(grid) {
    const n = grid.length;
    const p = Array(n * n * 4)
      .fill()
      .map((_, i) => i);

    const find = (x) => {
      while (x != p[x]) {
        p[x] = p[p[x]];
        x = p[x];
      }
      return x;
    };

    const union = (x, y) => {
      x = find(x);
      y = find(y);
      if (x != y) p[y] = x;
    };

    const id = (i, j, k) => (i * n + j) * 4 + k;

    for (let i = 0; i < n; i++) {
      for (let j = 0; j < n; j++) {
        const c = grid[i][j];
        if (c == " ") {
          union(id(i, j, 0), id(i, j, 1));
          union(id(i, j, 1), id(i, j, 2));
          union(id(i, j, 2), id(i, j, 3));
        } else if (c == "/") {
          union(id(i, j, 0), id(i, j, 3));
          union(id(i, j, 1), id(i, j, 2));
        } else {
          union(id(i, j, 0), id(i, j, 1));
          union(id(i, j, 2), id(i, j, 3));
        }
        if (i > 0) union(id(i, j, 0), id(i - 1, j, 2));
        if (j > 0) union(id(i, j, 3), id(i, j - 1, 1));
      }
    }

    let a = 0;
    for (let i = 0; i < p.length; i++) if (find(i) == i) a++;
    return a;
  }
}
```

## Minimum Number of Vertices to Reach all Nodes

https://neetcode.io/problems/minimum-number-of-vertices-to-reach-all-nodes/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} edges
   * @returns {number[]}
   */
  findSmallestSetOfVertices(n, edges) {
    let a = Array(n).fill(true);
    for (let [i1, i2] of edges) a[i2] = false;
    let b = [];
    for (let i = 0; i < n; i++) if (a[i]) b.push(i);
    return b;
  }
}
```

## Is Graph Bipartite

https://neetcode.io/problems/is-graph-bipartite/question

```js
class Solution {
  /*
   * @param {number[][]} graph
   * @return {boolean}
   */
  isBipartite(graph) {
    let a = [];
    const dfs = (i, c) => {
      a[i] = c;
      for (let ii of graph[i]) {
        if (a[ii] == c) return false;
        if (a[ii] == undefined && !dfs(ii, 1 - c)) return false;
      }
      return true;
    };
    for (let i = 0; i < graph.length; i++) {
      if (a[i] == undefined && !dfs(i, 0)) return false;
    }
    return true;
  }
}
```

## Count the Number of Complete Components

https://neetcode.io/problems/count-the-number-of-complete-components/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} edges
   * @returns {number}
   */
  countCompleteComponents(n, edges) {
    let a = Array(n)
      .fill()
      .map((x) => []);
    for (let [i1, i2] of edges) {
      a[i1].push(i2);
      a[i2].push(i1);
    }
    let b = 0,
      vst = Array(n).fill(false);

    const dfs = (i) => {
      if (vst[i]) return [0, 0];
      vst[i] = true;
      let k = 1,
        e = a[i].length;
      for (let ii of a[i]) {
        let [k0, e0] = dfs(ii);
        k += k0;
        e += e0;
      }
      return [k, e];
    };

    for (let i = 0; i < n; i++) {
      if (vst[i]) continue;
      let [k, e] = dfs(i);
      if (e == k * (k - 1)) b++;
    }
    return b;
  }
}
```

## Evaluate Division

https://neetcode.io/problems/evaluate-division/question

```js
class Solution {
  /*
   * @param {string[][]} equations
   * @param {number[]} values
   * @param {string[][]} queries
   * @return {number[]}
   */
  calcEquation(equations, values, queries) {
    let a = {};
    for (let i = 0; i < equations.length; i++) {
      const [i1, i2] = equations[i];
      (a[i1] ??= []).push([i2, values[i]]);
      (a[i2] ??= []).push([i1, 1 / values[i]]);
    }

    const dfs = (i, t, v0, vst) => {
      if (i == t) return v0;
      if (vst[i]) return -1;
      vst[i] = true;
      for (let [ii, v] of a[i]) {
        let b = dfs(ii, t, v0 * v, vst);
        if (b != -1) return b;
      }
      return -1;
    };

    let b = [];
    for (let [s, t] of queries) {
      if (a[s] == undefined || a[t] == undefined) {
        b.push(-1);
        continue;
      }
      b.push(dfs(s, t, 1, {}));
    }
    return b;
  }
}
```

## Detonate the Maximum Bombs

https://neetcode.io/problems/detonate-the-maximum-bombs/question

```js
class Solution {
  /*
   * @param {number[][]} bombs
   * @return {number}
   */
  maximumDetonation(bombs) {
    const n = bombs.length,
      a = Array(n)
        .fill()
        .map((x) => []);
    for (let i1 = 0; i1 < n - 1; i1++) {
      for (let i2 = i1 + 1; i2 < n; i2++) {
        const [x1, y1, r1] = bombs[i1],
          [x2, y2, r2] = bombs[i2];
        const r = (x1 - x2) ** 2 + (y1 - y2) ** 2;
        if (r <= r1 ** 2) a[i1].push(i2);
        if (r <= r2 ** 2) a[i2].push(i1);
      }
    }
    const dfs = (i, vst) => {
      if (vst[i]) return 0;
      vst[i] = true;
      let b = 1;
      for (let ii of a[i]) b += dfs(ii, vst);
      return b;
    };
    let c = 0;
    for (let i = 0; i < n; i++) {
      let vst = [];
      c = Math.max(dfs(i, vst), c);
    }
    return c;
  }
}
```

## Find All Possible Recipes from Given Supplies

https://neetcode.io/problems/find-all-possible-recipes-from-given-supplies/question

```js
class Solution {
  findAllRecipes(recipes, ingredients, supplies) {
    let a = {},
      b = {},
      c = [];
    for (let i = 0; i < recipes.length; i++) a[recipes[i]] = ingredients[i];
    for (let i of supplies) b[i] = true;

    const dfs = (i, vst) => {
      if (b[i]) return true;
      if (vst[i]) return false;
      if (a[i] == undefined) return false;
      vst[i] = true;
      for (let ii of a[i]) if (!dfs(ii, vst)) return false;
      b[i] = true;
      return true;
    };

    for (let i of recipes) {
      if (dfs(i, {})) c.push(i);
    }
    return c;
  }
}
```

```js
class Solution {
  findAllRecipes(recipes, ingredients, supplies) {
    const n = recipes.length;
    let a = [];
    for (let i = 0; i < n; i++) a[i] = new Set(ingredients[i]);
    let b = new Set(supplies),
      c = [];
    let d = true;
    while (d) {
      d = false;
      for (let i = 0; i < n; i++) {
        const e = recipes[i];
        if (!e) continue;
        if (a[i].difference(b).size == 0) {
          b.add(e);
          c.push(e);
          recipes[i] = "";
          d = true;
        }
      }
    }
    return c;
  }
}
```

## Shortest Distance After Road Addition Queries I

https://neetcode.io/problems/shortest-distance-after-road-addition-queries-i/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} queries
   * @returns {number[]}
   */
  shortestDistanceAfterQueries(n, queries) {
    let a = Array(n)
      .fill()
      .map(() => []);
    for (let i = 0; i < n - 1; i++) a[i].push(i + 1);
    let b = [];
    for (let [i1, i2] of queries) {
      a[i1].push(i2);
      let d = Array(n).fill(-1),
        q = [0];
      d[0] = 0;
      while (q.length) {
        let q0 = [];
        while (q.length) {
          const i = q.pop();
          for (let ii of a[i]) {
            if (d[ii] == -1) {
              d[ii] = d[i] + 1;
              q0.push(ii);
            }
          }
        }
        q = q0;
      }
      b.push(d[n - 1]);
    }
    return b;
  }
}
```

## Minimum Height Trees

https://neetcode.io/problems/minimum-height-trees/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} edges
   * @return {number[]}
   */
  findMinHeightTrees(n, edges) {
    if (n == 1) return [0];
    let a = Array(n)
      .fill()
      .map(() => []);
    let d = Array(n).fill(0);
    for (let [i1, i2] of edges) {
      a[i1].push(i2);
      d[i1]++;
      a[i2].push(i1);
      d[i2]++;
    }
    let q = [];
    for (let i = 0; i < n; i++) if (d[i] == 1) q.push(i);
    let b = n;
    while (b > 2) {
      let q0 = [];
      for (let i of q) {
        b--;
        for (let ii of a[i]) {
          d[ii]--;
          if (d[ii] == 1) q0.push(ii);
        }
      }
      q = q0;
    }
    return q;
  }
}
```

## Path with Maximum Gold

https://neetcode.io/problems/path-with-maximum-gold/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  getMaximumGold(grid) {
    const m = grid.length,
      n = grid[0].length;
    const dfs = (y, x) => {
      if (y < 0 || y >= m || x < 0 || x >= n || !grid[y][x]) return 0;
      let a = grid[y][x];
      grid[y][x] = 0;
      let b = Math.max(
        dfs(y - 1, x),
        dfs(y + 1, x),
        dfs(y, x - 1),
        dfs(y, x + 1),
      );
      grid[y][x] = a;
      return a + b;
    };

    let b = 0;
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) if (grid[i][j]) b = Math.max(dfs(i, j), b);
    }
    return b;
  }
}
```

## Most Profitable Path in a Tree

https://neetcode.io/problems/most-profitable-path-in-a-tree/question

```js
class Solution {
  /*
   * @param {number} bob
   * @param {number[][]} edges
   * @param {number[]} amount
   * @returns {number}
   */
  mostProfitablePath(edges, bob, amount) {
    const n = amount.length;
    let a = Array(n)
      .fill()
      .map(() => []);
    for (let [i1, i2] of edges) {
      a[i1].push(i2);
      a[i2].push(i1);
    }
    let b = Array(n).fill(Infinity);

    const dfs1 = (i, p, t) => {
      if (i == 0) {
        b[i] = t;
        return true;
      }
      for (let ii of a[i]) {
        if (ii != p && dfs1(ii, i, t + 1)) {
          b[i] = t;
          return true;
        }
      }
      return false;
    };

    dfs1(bob, -1, 0);

    let d = -Infinity;

    const dfs2 = (i, p, t, v) => {
      if (t < b[i]) v += amount[i];
      else if (t == b[i]) v += amount[i] / 2;
      let c = true;
      for (let ii of a[i]) {
        if (ii != p) {
          c = false;
          dfs2(ii, i, t + 1, v);
        }
      }
      if (c) d = Math.max(v, d);
    };

    dfs2(0, -1, 0, 0);
    return d;
  }
}
```

```js
class Solution {
  /*
   * @param {number} bob
   * @param {number[][]} edges
   * @param {number[]} amount
   * @returns {number}
   */
  mostProfitablePath(edges, bob, amount) {
    const n = amount.length;
    let a = Array(n)
      .fill()
      .map(() => []);
    for (let [i1, i2] of edges) {
      a[i1].push(i2);
      a[i2].push(i1);
    }

    let p = Array(n).fill(-1),
      q = [0];
    for (let k = 0; k < q.length; k++) {
      let i = q[k];
      for (let ii of a[i]) {
        if (ii == p[i]) continue;
        p[ii] = i;
        q.push(ii);
      }
    }

    let b = Array(n).fill(Infinity);
    let i = bob,
      t = 0;
    while (i != -1) {
      b[i] = t++;
      i = p[i];
    }

    let d = -Infinity;
    let e = [[0, -1, 0, 0]];
    while (e.length) {
      let [i, pi, t, v] = e.pop();
      if (t < b[i]) v += amount[i];
      else if (t == b[i]) v += amount[i] / 2;
      let c = true;
      for (let ii of a[i]) {
        if (ii == pi) continue;
        c = false;
        e.push([ii, i, t + 1, v]);
      }
      if (c) d = Math.max(v, d);
    }
    return d;
  }
}
```

---

---

---

# 1-D DP

## House Robber -75 -150

https://neetcode.io/problems/house-robber/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  rob(nums) {
    let a = 0,
      b = 0;
    for (let i of nums) [a, b] = [b, Math.max(b, a + i)];
    return b;
  }
}
```

## House Robber II -75 -150

https://neetcode.io/problems/house-robber-ii/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  rob(nums) {
    const n = nums.length;
    if (n == 1) return nums[0];
    let a = 0,
      b1 = 0,
      b2 = 0;
    for (let i = 0; i < n - 1; i++) [a, b1] = [b1, Math.max(b1, a + nums[i])];
    a = 0;
    for (let i = 1; i < n; i++) [a, b2] = [b2, Math.max(b2, a + nums[i])];
    return Math.max(b1, b2);
  }
}
```

## Longest Palindromic Substring -75 -150

https://neetcode.io/problems/longest-palindromic-substring/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {string}
   */
  longestPalindrome(s) {
    const n = s.length;
    let a = 0,
      b = "";
    for (let i = 0; i < n; i++) {
      let l = i,
        r = i;
      while (l >= 0 && r < n && s[l] == s[r]) {
        if (r - l + 1 > a) {
          ((a = r - l + 1), (b = s.slice(l, r + 1)));
        }
        (l--, r++);
      }
    }
    for (let i = 0; i < n; i++) {
      let l = i,
        r = i + 1;
      while (l >= 0 && r < n && s[l] == s[r]) {
        if (r - l + 1 > a) {
          ((a = r - l + 1), (b = s.slice(l, r + 1)));
        }
        (l--, r++);
      }
    }
    return b;
  }
}
```

## Palindromic Substrings -75 -150

https://neetcode.io/problems/palindromic-substrings/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  countSubstrings(s) {
    const n = s.length;
    let a = 0;
    for (let i = 0; i < n; i++) {
      let l = i,
        r = i;
      while (l >= 0 && r < n && s[l] == s[r]) (a++, l--, r++);
    }
    for (let i = 0; i < n; i++) {
      let l = i,
        r = i + 1;
      while (l >= 0 && r < n && s[l] == s[r]) (a++, l--, r++);
    }
    return a;
  }
}
```

## Decode Ways -75 -150

https://neetcode.io/problems/decode-ways/question

```js
class Solution {
  /**
   * @param {string} s
   * @return {number}
   */
  numDecodings(s) {
    if (s[0] == "0") return 0;
    const n = s.length;
    let a = 1,
      b = 1;
    for (let i = 1; i < n; i++) {
      let c = 0,
        d = +(s[i - 1] + s[i]);
      if (s[i] != "0") c = b;
      if (d >= 10 && d <= 26) c += a;
      // if(!c) return 0
      [a, b] = [b, c];
    }
    return b;
  }
}
```

## Coin Change -75 -150

https://neetcode.io/problems/coin-change/question

```js
class Solution {
  /*
   * @param {number[]} coins
   * @param {number} amount
   * @return {number}
   */
  coinChange(coins, amount) {
    let dp = Array(amount + 1).fill(Infinity);
    dp[0] = 0;
    for (let i = 1; i <= amount; i++) {
      for (let ii of coins) {
        if (i >= ii) dp[i] = Math.min(dp[i], dp[i - ii] + 1);
      }
    }
    return dp[amount] == Infinity ? -1 : dp[amount];
  }
}
```

## Maximum Product Subarray -75 -150

https://neetcode.io/problems/maximum-product-subarray/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  maxProduct(nums) {
    let a = nums[0],
      b = a,
      c = a;
    for (let i = 1; i < nums.length; i++) {
      let d = nums[i];
      [a, b] = [Math.max(d, a * d, b * d), Math.min(d, a * d, b * d)];
      c = Math.max(c, a);
    }
    return c;
  }
}
```

## Word Break -75 -150

https://neetcode.io/problems/word-break/question

```js
class Solution {
  /**
   * @param {string} s
   * @param {string[]} wordDict
   * @return {boolean}
   */
  wordBreak(s, wordDict) {
    const n = s.length;
    let dp = Array(n + 1).fill(false);
    dp[0] = true;
    for (let i = 0; i < n; i++) {
      if (!dp[i]) continue;
      for (let w of wordDict) {
        const a = w.length;
        if (s.slice(i, i + a) == w) dp[i + a] = true;
      }
      if (dp[n]) return true;
    }
    return false;
  }
}
```

## Longest Increasing Subsequence -75 -150

https://neetcode.io/problems/longest-increasing-subsequence/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  lengthOfLIS(nums) {
    const n = nums.length;
    let dp = Array(n).fill(1),
      a = 1;
    for (let i1 = 1; i1 < n; i1++) {
      for (let i2 = 0; i2 < i1; i2++) {
        if (nums[i1] > nums[i2]) dp[i1] = Math.max(dp[i1], dp[i2] + 1);
      }
      a = Math.max(a, dp[i1]);
    }
    return a;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number}
   */
  lengthOfLIS(nums) {
    let a = [];
    for (let i of nums) {
      let l = 0,
        r = a.length;
      while (l < r) {
        const m = (l + r) >> 1;
        [l, r] = a[m] < i ? [m + 1, r] : [l, m];
      }
      a[l] = i;
    }
    return a.length;
  }
}
```

## Partition Equal Subset Sum -150

https://neetcode.io/problems/partition-equal-subset-sum/question

```js
class Solution {
    /*
     * @param {number[]} nums
     * @return {boolean}
     */
    canPartition(nums) {
        const a = nums.reduce((a,x) => a+x);
        if (a % 2) return false;
        const b>>1;
        let dp = Array(b + 1).fill(false);
        dp[0] = true;
        for (let i of nums) {
            for (let ii = b; ii >= i; ii--) dp[ii] ||= dp[ii - i];
        }
        return dp[b];
    }
}
```

## Triangle

https://neetcode.io/problems/triangle/question

```js
class Solution {
  /*
   * @param {number[][]} triangle
   * @return {number}
   */
  minimumTotal(triangle) {
    for (let i = triangle.length - 2; i >= 0; i--) {
      for (let ii = 0; ii <= i; ii++) {
        triangle[i][ii] += Math.min(
          triangle[i + 1][ii],
          triangle[i + 1][ii + 1],
        );
      }
    }
    return triangle[0][0];
  }
}
```

## Delete and Earn

https://leetcode.com/problems/delete-and-earn/description/

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  deleteAndEarn(nums) {
    const b = Math.max(...nums);
    let a = Array(b + 1).fill(0);
    for (let i of nums) a[i] += i;
    let c1 = 0,
      c2 = 0;
    for (let i = 0; i <= b; i++) [c1, c2] = [Math.max(c1, c2 + a[i]), c1];
    return c1;
  }
}
```

## Filling Bookcase Shelves

https://leetcode.com/problems/filling-bookcase-shelves/description/

```js
class Solution {
  /**
   * @param {number[][]} books
   * @param {number} shelfWidth
   * @return {number}
   */
  minHeightShelves(books, shelfWidth) {
    const n = books.length;
    let dp = Array(n + 1).fill(Infinity);
    dp[0] = 0;
    for (let i = 1; i <= n; i++) {
      let w = 0,
        h = 0;
      for (let ii = i - 1; ii >= 0; ii--) {
        w += books[ii][0];
        if (w > shelfWidth) break;
        h = Math.max(h, books[ii][1]);
        dp[i] = Math.min(dp[i], dp[ii] + h);
      }
    }
    return dp[n];
  }
}
```

## Combination Sum IV

https://neetcode.io/problems/combination-sum-iv/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number}
   */
  combinationSum4(nums, target) {
    let dp = Array(target + 1).fill(0);
    dp[0] = 1;
    for (let i = 0; i < target; i++) {
      for (let ii of nums) dp[i + ii] += dp[i];
    }
    return dp[target];
  }
}
```

## Perfect Squares

https://neetcode.io/problems/perfect-squares/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  numSquares(n) {
    let dp = Array(n + 1).fill(Infinity);
    dp[0] = 0;
    for (let i = 1; i <= n; i++) {
      for (let ii = 1; ii ** 2 <= i; ii++) {
        dp[i] = Math.min(dp[i], dp[i - ii ** 2] + 1);
      }
    }
    return dp[n];
  }
}
```

## Check if There is a Valid Partition for the Array

https://leetcode.com/problems/check-if-there-is-a-valid-partition-for-the-array/description/

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {boolean}
   */
  validPartition(nums) {
    const n = nums.length;
    let dp = Array(n + 1).fill(false);
    ((dp[0] = true), (dp[2] = nums[0] == nums[1]));
    for (let i = 3; i <= n; i++) {
      dp[i] ||= dp[i - 2] && nums[i - 2] == nums[i - 1];
      dp[i] ||=
        dp[i - 3] && nums[i - 3] == nums[i - 2] && nums[i - 3] == nums[i - 1];
      dp[i] ||=
        dp[i - 3] &&
        nums[i - 3] == nums[i - 2] - 1 &&
        nums[i - 3] == nums[i - 1] - 2;
    }
    return dp[n];
  }
}
```

## Maximum Subarray Min Product

https://leetcode.com/problems/maximum-subarray-min-product/description/

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  maxSumMinProduct(nums) {
    const n = nums.length;
    let a = 0n;
    for (let i = 0; i < n; i++) {
      const c = BigInt(nums[i]);
      let b = c,
        ii = i - 1;
      while (ii >= 0 && nums[ii] >= nums[i]) b += BigInt(nums[ii--]);
      ii = i + 1;
      while (ii < n && nums[ii] >= nums[i]) b += BigInt(nums[ii++]);
      a = a > b * c ? a : b * c;
    }
    return Number(a % 1000000007n);
  }
}
```

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  maxSumMinProduct(nums) {
    const n = nums.length;
    let a = 0n,
      s = [0n],
      q = [];
    for (let i = 0; i < n; i++) s.push(s[i] + BigInt(nums[i]));
    for (let i = 0; i <= n; i++) {
      const x = i < n ? nums[i] : 0;
      while (q.length && nums[q.at(-1)] > x) {
        const ii = q.pop();
        const l = q.length ? q.at(-1) + 1 : 0;
        const r = i - 1;
        const b = BigInt(nums[ii]) * (s[r + 1] - s[l]);
        a = a > b ? a : b;
      }
      q.push(i);
    }
    return Number(a % 1000000007n);
  }
}
```

## Minimum Cost For Tickets

https://neetcode.io/problems/minimum-cost-for-tickets/question

```js
class Solution {
  /*
   * @param {number[]} days
   * @param {number[]} costs
   * @return {number}
   */
  mincostTickets(days, costs) {
    const n = days.length;
    let dp = Array(n + 1).fill(Infinity);
    dp[0] = 0;
    for (let i = 0; i < n; i++) {
      dp[i + 1] = Math.min(dp[i + 1], dp[i] + costs[0]);
      let ii = i + 1;
      while (ii < n && days[ii] < days[i] + 7) ii++;
      dp[ii] = Math.min(dp[ii], dp[i] + costs[1]);
      ii = i + 1;
      while (ii < n && days[ii] < days[i] + 30) ii++;
      dp[ii] = Math.min(dp[ii], dp[i] + costs[2]);
    }
    return dp[n];
  }
}
```

## Integer Break

https://neetcode.io/problems/integer-break/question

```js
class Solution {
  /*
   * @param {number} n
   * @return {number}
   */
  integerBreak(n) {
    let dp = Array(n + 1).fill(0);
    dp[1] = 1;
    for (let i = 2; i <= n; i++) {
      for (let ii = 1; ii < i; ii++) {
        dp[i] = Math.max(dp[i], ii * Math.max(i - ii, dp[i - ii]));
      }
    }
    return dp[n];
  }
}
```

## Number of Longest Increasing Subsequence

https://leetcode.com/problems/number-of-longest-increasing-subsequence/description/

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  findNumberOfLIS(nums) {
    const n = nums.length;
    let dp = Array(n).fill(1),
      c = Array(n).fill(1);
    let a = 1;
    for (let i = 0; i < n; i++) {
      for (let ii = 0; ii < i; ii++) {
        if (nums[ii] < nums[i]) {
          if (dp[ii] + 1 > dp[i]) [dp[i], c[i]] = [dp[ii] + 1, c[ii]];
          else if (dp[ii] + 1 == dp[i]) c[i] += c[ii];
        }
      }
      a = Math.max(a, dp[i]);
    }
    let b = 0;
    for (let i = 0; i < n; i++) if (dp[i] == a) b += c[i];
    return b;
  }
}
```

## Uncrossed Lines

https://leetcode.com/problems/uncrossed-lines/description/

```js
class Solution {
  /**
   * @param {number[]} nums1
   * @param {number[]} nums2
   * @return {number}
   */
  maxUncrossedLines(nums1, nums2) {
    const n1 = nums1.length,
      n2 = nums2.length;
    let dp = Array(n2 + 1).fill(0);
    for (let i1 = 1; i1 <= n1; i1++) {
      let a = 0;
      for (let i2 = 1; i2 <= n2; i2++) {
        const b = dp[i2];
        if (nums1[i1 - 1] == nums2[i2 - 1]) dp[i2] = a + 1;
        else dp[i2] = Math.max(dp[i2], dp[i2 - 1]);
        a = b;
      }
    }
    return dp[n2];
  }
}
```

## Solving Questions with Brainpower

https://leetcode.com/problems/solving-questions-with-brainpower/description/

```js
class Solution {
  /**
   * @param {number[][]} questions
   * @return {number}
   */
  mostPoints(questions) {
    const n = questions.length;
    let a = Array(n).fill(0);
    const fn = (i) => {
      if (i >= n) return 0;
      if (a[i]) return a[i];
      const [b, c] = questions[i];
      a[i] = Math.max(fn(i + 1), b + fn(i + 1 + c));
      return a[i];
    };
    return fn(0);
  }
}
```

```js
class Solution {
  /**
   * @param {number[][]} questions
   * @return {number}
   */
  mostPoints(questions) {
    const n = questions.length;
    let a = Array(n + 1).fill(0);
    for (let i = n - 1; i >= 0; i--) {
      const [b, c] = questions[i];
      a[i] = Math.max(a[i + 1], b + (a[i + c + 1] || 0));
    }
    return a[0];
  }
}
```

## Count Ways To Build Good Strings

https://leetcode.com/problems/count-ways-to-build-good-strings/description/

```js
class Solution {
  /**
   * @param {number} low
   * @param {number} high
   * @param {number} zero
   * @param {number} one
   * @return {number}
   */
  countGoodStrings(low, high, zero, one) {
    const m = 1e9 + 7;
    let dp = Array(high + 1).fill(0);
    dp[0] = 1;
    for (let i = 1; i <= high; i++) {
      if (i >= zero) dp[i] = (dp[i] + dp[i - zero]) % m;
      if (i >= one) dp[i] = (dp[i] + dp[i - one]) % m;
    }
    let a = 0;
    for (let i = low; i <= high; i++) a = (a + dp[i]) % m;
    return a;
  }
}
```

## Ugly Number II

https://leetcode.com/problems/ugly-number-ii/description/

```js
class Solution {
  /**
   * @param {number} n
   * @return {number}
   */
  nthUglyNumber(n) {
    if (n < 7) return n;
    let dp = Array(n);
    dp[0] = 1;
    let i2 = 0,
      i3 = 0,
      i5 = 0;
    for (let i = 1; i < n; i++) {
      dp[i] = Math.min(dp[i2] * 2, dp[i3] * 3, dp[i5] * 5);
      if (dp[i] == dp[i2] * 2) i2++;
      if (dp[i] == dp[i3] * 3) i3++;
      if (dp[i] == dp[i5] * 5) i5++;
    }
    return dp[n - 1];
  }
}
```

## New 21 Game

https://neetcode.io/problems/new-21-game/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number} k
   * @param {number} maxPts
   * @return {number}
   */
  new21Game(n, k, maxPts) {
    let dp = Array(n + 1).fill(0);
    dp[0] = 1;
    for (let i = 1; i <= n; i++) {
      for (let ii = 1; ii <= maxPts; ii++) {
        if (i - ii < 0) break;
        if (i - ii >= k) continue;
        dp[i] += dp[i - ii] / maxPts;
      }
    }
    return dp.slice(k).reduce((a, x) => a + x);
  }
}
```

```js
class Solution {
  /*
   * @param {number} n
   * @param {number} k
   * @param {number} maxPts
   * @return {number}
   */
  new21Game(n, k, maxPts) {
    if (k == 0 || n >= k + maxPts - 1) return 1;
    let dp = Array(n + 1).fill(0);
    dp[0] = 1;
    let a = 1;
    for (let i = 1; i <= n; i++) {
      dp[i] = a / maxPts;
      if (i < k) a += dp[i];
      if (i - maxPts >= 0 && i - maxPts < k) a -= dp[i - maxPts];
    }
    return dp.slice(k).reduce((a, x) => a + x);
  }
}
```

## Best Team with no Conflicts

https://leetcode.com/problems/best-team-with-no-conflicts/description/

```js
class Solution {
  /**
   * @param {number[]} scores
   * @param {number[]} ages
   * @return {number}
   */
  bestTeamScore(scores, ages) {
    const n = ages.length;
    let a = [];
    for (let i = 0; i < n; i++) a.push([scores[i], ages[i]]);
    a.sort((x1, x2) => x1[1] - x2[1] || x1[0] - x2[0]);
    let dp = Array(n).fill(0);
    for (let i = 0; i < n; i++) {
      dp[i] = a[i][0];
      for (let ii = 0; ii < i; ii++) {
        if (a[ii][0] <= a[i][0]) dp[i] = Math.max(dp[i], dp[ii] + a[i][0]);
      }
    }
    return Math.max(...dp);
  }
}
```

## Longest String Chain

https://leetcode.com/problems/longest-string-chain/description/

```js
class Solution {
  /**
   * @param {string[]} words
   * @return {number}
   */
  longestStrChain(words) {
    let dp = {},
      a = [];
    for (let i of words) {
      dp[i] = 1;
      (a[i.length] ??= []).push(i);
    }
    for (let i = 1; i < a.length; i++) {
      if (!a[i]) continue;
      for (let c0 of a[i]) {
        for (let ii = 0; ii < c0.length; ii++) {
          const c1 = c0.slice(0, ii) + c0.slice(ii + 1);
          if (dp[c1]) dp[c0] = Math.max(dp[c0], dp[c1] + 1);
        }
      }
    }
    return Math.max(...Object.values(dp));
  }
}
```

```js
class Solution {
  /**
   * @param {string[]} words
   * @return {number}
   */
  longestStrChain(words) {
    words.sort((x1, x2) => x1.length - x2.length);
    let dp = {},
      a = 1;
    for (let c0 of words) {
      dp[c0] = 1;
      for (let i = 0; i < c0.length; i++) {
        const c1 = c0.slice(0, i) + c0.slice(i + 1);
        if (dp[c1]) dp[c0] = Math.max(dp[c0], dp[c1] + 1);
      }
      a = Math.max(a, dp[c0]);
    }
    return a;
  }
}
```

## Knight Dialer

https://leetcode.com/problems/knight-dialer/description/

```js
class Solution {
  /**
   * @param {number} n
   * @return {number}
   */
  knightDialer(n) {
    const a = [
      [4, 6],
      [6, 8],
      [7, 9],
      [4, 8],
      [0, 3, 9],
      [],
      [0, 1, 7],
      [2, 6],
      [1, 3],
      [2, 4],
    ];
    let b = Array(10).fill(1),
      c = 10;
    for (let i = 1; i < n; i++) {
      let b0 = Array(10).fill(0);
      for (let ii = 0; ii < 10; ii++) {
        for (let iii of a[ii]) b0[iii] = (b0[iii] + b[ii]) % (1e9 + 7);
      }
      b = b0;
    }
    return b.reduce((a, x) => (a + x) % (1e9 + 7));
  }
}
```

## Partition Array for Maximum Sum

https://leetcode.com/problems/partition-array-for-maximum-sum/description/

```js
class Solution {
  /**
   * @param {number[]} arr
   * @param {number} k
   * @return {number}
   */
  maxSumAfterPartitioning(arr, k) {
    const n = arr.length;
    let dp = Array(n + 1).fill(0);
    for (let i = 1; i <= n; i++) {
      let a = 0;
      for (let ii = 1; ii <= k && ii <= i; ii++) {
        a = Math.max(a, arr[i - ii]);
        dp[i] = Math.max(dp[i], dp[i - ii] + a * ii);
      }
    }
    return dp[n];
  }
}
```

## Largest Divisible Subset

https://neetcode.io/problems/largest-divisible-subset/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number[]}
   */
  largestDivisibleSubset(nums) {
    nums.sort((x1, x2) => x1 - x2);
    const n = nums.length;
    let dp = Array(n).fill(1);
    let a = Array(n).fill(-1);
    let b = 0;
    for (let i = 1; i < n; i++) {
      for (let ii = 0; ii < i; ii++) {
        if (nums[i] % nums[ii]) continue;
        if (dp[ii] + 1 > dp[i]) {
          dp[i] = dp[ii] + 1;
          a[i] = ii;
        }
      }
      if (dp[i] > dp[b]) b = i;
    }
    let c = [];
    while (b != -1) {
      c.push(nums[b]);
      b = a[b];
    }
    return c.reverse();
  }
}
```

---

---

---

# 2-D DP

## Unique Paths -75 -150

https://neetcode.io/problems/count-paths/question

```js
class Solution {
  /**
   * @param {number} m
   * @param {number} n
   * @return {number}
   */
  uniquePaths(m, n) {
    let dp0 = Array(n).fill(1);
    for (let i = 1; i < m; i++) {
      let dp1 = [1];
      for (let j = 1; j < n; j++) dp1[j] = dp0[j] + dp1[j - 1];
      dp0 = dp1;
    }
    return dp0[n - 1];
  }
}
```

```js
class Solution {
  /*
   * @param {number} m
   * @param {number} n
   * @return {number}
   */
  uniquePaths(m, n) {
    let dp = Array(n).fill(1);
    for (let i = 1; i < m; i++) {
      for (let j = 1; j < n; j++) dp[j] += dp[j - 1];
    }
    return dp[n - 1];
  }
}
```

## Unique Paths II

https://neetcode.io/problems/unique-paths-ii/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  uniquePathsWithObstacles(grid) {
    const m = grid.length,
      n = grid[0].length;
    let dp = Array(m)
      .fill()
      .map((x) => Array(n).fill(0));
    if (grid[0][0]) return 0;
    dp[0][0] = 1;
    for (let i = 1; i < m; i++) dp[i][0] = dp[i - 1][0] * !grid[i][0];
    for (let j = 1; j < n; j++) dp[0][j] = dp[0][j - 1] * !grid[0][j];
    for (let i = 1; i < m; i++) {
      for (let j = 1; j < n; j++) {
        if (grid[i][j]) continue;
        dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
      }
    }
    return dp[m - 1][n - 1];
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  uniquePathsWithObstacles(grid) {
    const m = grid.length,
      n = grid[0].length;
    let dp = Array(n).fill(0);
    dp[0] = 1;
    for (let i = 0; i < m; i++) {
      dp[0] = grid[i][0] ? 0 : dp[0];
      for (let j = 1; j < n; j++) {
        if (grid[i][j]) dp[j] = 0;
        else dp[j] += dp[j - 1];
      }
    }
    return dp[n - 1];
  }
}
```

## Minimum Path Sum

https://neetcode.io/problems/minimum-path-sum/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  minPathSum(grid) {
    const m = grid.length,
      n = grid[0].length;
    for (let i = 1; i < m; i++) grid[i][0] += grid[i - 1][0];
    for (let j = 1; j < n; j++) grid[0][j] += grid[0][j - 1];
    for (let i = 1; i < m; i++) {
      for (let j = 1; j < n; j++) {
        grid[i][j] += Math.min(grid[i - 1][j], grid[i][j - 1]);
      }
    }
    return grid[m - 1][n - 1];
  }
}
```

## Maximum Number of Points with Cost

https://neetcode.io/problems/maximum-number-of-points-with-cost/question

```js
class Solution {
  /*
   * @param {number[][]} points
   * @return {number}
   */
  maxPoints(points) {
    const m = points.length,
      n = points[0].length;
    let dp = [...points[0]];
    for (let i = 1; i < m; i++) {
      let a = Array(n),
        b = Array(n);
      a[0] = dp[0];
      b[n - 1] = dp[n - 1];
      for (let j = 1; j < n; j++) a[j] = Math.max(dp[j], a[j - 1] - 1);
      for (let j = n - 2; j >= 0; j--) b[j] = Math.max(dp[j], b[j + 1] - 1);
      for (let j = 0; j < n; j++) a[j] = points[i][j] + Math.max(a[j], b[j]);
      dp = a;
    }
    return Math.max(...dp);
  }
}
```

## Longest Common Subsequence -75 -150

https://neetcode.io/problems/longest-common-subsequence/question

```js
class Solution {
  /**
   * @param {string} text1
   * @param {string} text2
   * @return {number}
   */
  longestCommonSubsequence(text1, text2) {
    const m = text1.length,
      n = text2.length;
    let dp = Array(m + 1)
      .fill()
      .map((x) => Array(n + 1).fill(0));
    for (let i = 1; i <= m; i++) {
      for (let j = 1; j <= n; j++) {
        if (text1[i - 1] == text2[j - 1]) dp[i][j] = dp[i - 1][j - 1] + 1;
        else dp[i][j] = Math.max(dp[i][j - 1], dp[i - 1][j]);
      }
    }
    return dp[m][n];
  }
}
```

```js
class Solution {
  /**
   * @param {string} text1
   * @param {string} text2
   * @return {number}
   */
  longestCommonSubsequence(text1, text2) {
    let m = text1.length,
      n = text2.length;
    if (m < n) [text1, text2, m, n] = [text2, text1, n, m];
    const dp = Array(n + 1).fill(0);
    for (let i = 0; i < m; i++) {
      let a = 0;
      for (let j = 1; j <= n; j++) {
        const b = dp[j];
        if (text1[i] == text2[j - 1]) dp[j] = a + 1;
        else dp[j] = Math.max(dp[j], dp[j - 1]);
        a = b;
      }
    }
    return dp[n];
  }
}
```

## Longest Palindromic Subsequence

https://neetcode.io/problems/longest-palindromic-subsequence/question

```js
class Solution {
  /*
   * @param {string} s
   * @return {number}
   */
  longestPalindromeSubseq(s) {
    const s1 = s.split("").reverse().join("");
    const m = s.length,
      n = s1.length;
    const dp = Array.from({ length: m + 1 }, () => Array(n + 1).fill(0));
    for (let i = 1; i <= m; i++) {
      for (let j = 1; j <= n; j++) {
        if (s[i - 1] == s1[j - 1]) dp[i][j] = dp[i - 1][j - 1] + 1;
        else dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
      }
    }
    return dp[m][n];
  }
}
```

## Length of Longest Fibonacci Subsequence

https://leetcode.com/problems/length-of-longest-fibonacci-subsequence/description/

```js
class Solution {
  /**
   * @param {number[]} arr
   * @return {number}
   */
  lenLongestFibSubseq(arr) {
    const n = arr.length;
    const dp = Array(n)
      .fill()
      .map((x) => Array(n).fill(2));
    let a = 0;
    for (let i = 2; i < n; i++) {
      for (let j = 1; j < i; j++) {
        for (let k = 0; k < j; k++) {
          if (arr[k] + arr[j] == arr[i]) {
            dp[j][i] = dp[k][j] + 1;
            a = Math.max(a, dp[j][i]);
            break;
          }
        }
      }
    }
    return a;
  }
}
```

```js
class Solution {
  /**
   * @param {number[]} arr
   * @return {number}
   */
  lenLongestFibSubseq(arr) {
    const n = arr.length;
    const dp = Array(n)
      .fill()
      .map((x) => Array(n).fill(2));
    let a = 0;
    for (let i = 2; i < n; i++) {
      let i1 = 0,
        i2 = i - 1;
      while (i1 < i2) {
        const b = arr[i1] + arr[i2];
        if (b < arr[i]) i1++;
        else if (b > arr[i]) i2--;
        else {
          dp[i2][i] = dp[i1][i2] + 1;
          a = Math.max(a, dp[i2][i]);
          i1++;
          i2--;
        }
      }
    }
    return a;
  }
}
```

## Last Stone Weight II

https://neetcode.io/problems/last-stone-weight-ii/question

```js
class Solution {
  /*
   * @param {number[]} stones
   * @return {number}
   */
  lastStoneWeightII(stones) {
    const sum = stones.reduce((a, b) => a + b, 0);
    const n = Math.floor(sum / 2);
    let dp = Array(n + 1).fill(false);
    dp[0] = true;

    for (let i of stones) {
      for (let j = n; j >= i; j--) {
        dp[j] = dp[j] || dp[j - i];
      }
    }

    for (let i = n; i >= 0; i--) {
      if (dp[i]) return sum - i * 2;
    }
  }
}
```

## Best Time to Buy and Sell Stock with Cooldown -150

https://neetcode.io/problems/buy-and-sell-crypto-with-cooldown/question

```js
class Solution {
  /*
   * @param {number[]} prices
   * @return {number}
   */
  maxProfit(prices) {
    const n = prices.length;
    let a = Array(n).fill(0),
      b = Array(n).fill(0);
    a[0] = -prices[0];
    for (let i = 1; i < n; i++) {
      a[i] = Math.max(a[i - 1], (i >= 2 ? b[i - 2] : 0) - prices[i]);
      b[i] = Math.max(b[i - 1], a[i - 1] + prices[i]);
    }
    return b[n - 1];
  }
}
```

## Coin Change II -150

https://neetcode.io/problems/coin-change-ii/question

```js
class Solution {
  /*
   * @param {number} amount
   * @param {number[]} coins
   * @return {number}
   */
  change(amount, coins) {
    let dp = Array(amount + 1).fill(0);
    dp[0] = 1;
    for (let i of coins) {
      for (let ii = i; i <= amount; i++) dp[i] += dp[i - ii];
    }
    return dp[amount];
  }
}
```

## Target Sum -150

https://neetcode.io/problems/target-sum/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @param {number} target
   * @return {number}
   */
  findTargetSumWays(nums, target) {
    let b = nums.reduce((a, x) => a + Math.abs(x), 0);
    if (Math.abs(target) > b) return 0;
    let a = Array(b * 2 + 1).fill(0);
    a[b] = 1;
    for (let i of nums) {
      let a1 = Array(b * 2 + 1).fill(0);
      for (let ii = 0; ii <= b * 2; ii++)
        a1[ii] = (a[ii - i] ?? 0) + (a[ii + i] ?? 0);
      a = a1;
    }
    return a[target + b];
  }
}
```

## Interleaving String -150

https://neetcode.io/problems/interleaving-string/question

```js
class Solution {
  /*
   * @param {string} s1
   * @param {string} s2
   * @param {string} s3
   * @return {boolean}
   */
  isInterleave(s1, s2, s3) {
    const n1 = s1.length,
      n2 = s2.length,
      n3 = s3.length;
    if (n3 != n1 + n2) return false;
    let a = [[0, 0]],
      i = 0;
    while (a.length) {
      let a1 = [];
      while (a.length) {
        const [i1, i2] = a.pop();
        i = i1 + i2;
        if (i == n3) return true;
        if (s3[i] == s1[i1]) a1.push([i1 + 1, i2]);
        if (s3[i] == s2[i2]) a1.push([i1, i2 + 1]);
      }
      a = a1;
    }
    return false;
  }
}
```

```js
class Solution {
  /*
   * @param {string} s1
   * @param {string} s2
   * @param {string} s3
   * @return {boolean}
   */
  isInterleave(s1, s2, s3) {
    const n1 = s1.length,
      n2 = s2.length,
      n3 = s3.length;
    if (n3 != n1 + n2) return false;
    let a = [[0, 0]],
      vst = Array(n1 + 1)
        .fill()
        .map((x) => Array(n2 + 1).fill(false));
    vst[0][0] = true;
    while (a.length) {
      let a1 = [];
      while (a.length) {
        const [i1, i2] = a.pop(),
          i = i1 + i2;
        if (i == n3) return true;
        if (s3[i] == s1[i1] && !vst[i1 + 1][i2]) {
          vst[i1 + 1][i2] = true;
          a1.push([i1 + 1, i2]);
        }
        if (s3[i] == s2[i2] && !vst[i1][i2 + 1]) {
          vst[i1][i2 + 1] = true;
          a1.push([i1, i2 + 1]);
        }
      }
      a = a1;
    }
    return false;
  }
}
```

```js
class Solution {
  /*
   * @param {string} s1
   * @param {string} s2
   * @param {string} s3
   * @return {boolean}
   */
  isInterleave(s1, s2, s3) {
    const n1 = s1.length,
      n2 = s2.length,
      n3 = s3.length;
    if (n3 != n1 + n2) return false;
    let a = Array(n2 + 1).fill(false);
    a[0] = true;
    for (let j = 1; j <= n2; j++) a[j] = a[j - 1] && s2[j - 1] == s3[j - 1];
    for (let i = 1; i <= n1; i++) {
      a[0] = a[0] && s1[i - 1] == s3[i - 1];
      for (let j = 1; j <= n2; j++) {
        const k = i + j - 1;
        a[j] = (a[j] && s1[i - 1] == s3[k]) || (a[j - 1] && s2[j - 1] == s3[k]);
      }
    }
    return a[n2];
  }
}
```

## Stone Game

https://neetcode.io/problems/stone-game/question

```js
class Solution {
  /*
   * @param {number[]} piles
   * @return {boolean}
   */
  stoneGame(piles) {
    const n = piles.length;
    let dp = piles.slice();
    for (let l = n - 2; l >= 0; l--) {
      for (let r = l + 1; r < n; r++) {
        dp[r] = Math.max(piles[l] - dp[r], piles[r] - dp[r - 1]);
      }
    }
    return dp[n - 1] > 0;
  }
}
```

```js
class Solution {
  /*
   * @param {number[]} piles
   * @return {boolean}
   */
  stoneGame(piles) {
    return true;
  }
}
```

## Stone Game II

https://neetcode.io/problems/stone-game-ii/question

```js
class Solution {
  /*
   * @param {number[]} piles
   * @return {number}
   */
  stoneGameII(piles) {
    const n = piles.length;
    let dp = Array(n)
      .fill()
      .map((x) => Array(n + 1).fill(-1));
    let a = Array(n + 1).fill(0);
    for (let i = n - 1; i >= 0; i--) a[i] = a[i + 1] + piles[i];

    const fn = (i, m) => {
      if (i >= n) return 0;
      if (dp[i][m] != -1) return dp[i][m];
      let b = 0;
      for (let x = 1; x <= 2 * m && i + x <= n; x++) {
        b = Math.max(b, a[i] - fn(i + x, Math.max(m, x)));
      }
      return (dp[i][m] = b);
    };

    return fn(0, 1);
  }
}
```

## Maximal Square

https://neetcode.io/problems/maximal-square/question

```js
class Solution {
  /*
   * @param {character[][]} matrix
   * @return {number}
   */
  maximalSquare(matrix) {
    if (!matrix.flat().includes("1")) return 0;
    let a = 1;
    for (let i = 1; i < matrix.length; i++) {
      for (let j = 1; j < matrix[0].length; j++) {
        if (matrix[i][j] == "0") continue;
        let b =
          Math.min(
            +matrix[i - 1][j - 1],
            +matrix[i - 1][j],
            +matrix[i][j - 1],
          ) + 1;
        matrix[i][j] = b;
        a = Math.max(a, b);
      }
    }
    return a ** 2;
  }
}
```

## Count Square Submatrices with All Ones

https://leetcode.com/problems/count-square-submatrices-with-all-ones/description/

```js
class Solution {
  /**
   * @param {number[][]} matrix
   * @return {number}
   */
  countSquares(matrix) {
    if (!matrix.flat().includes(1)) return 0;
    const m = matrix.length,
      n = matrix[0].length;
    let a = 0;
    for (let i = 0; i < m; i++) a += matrix[i][0];
    for (let j = 1; j < n; j++) a += matrix[0][j];
    for (let i = 1; i < matrix.length; i++) {
      for (let j = 1; j < matrix[0].length; j++) {
        if (matrix[i][j] == 0) continue;
        let b =
          Math.min(matrix[i - 1][j - 1], matrix[i - 1][j], matrix[i][j - 1]) +
          1;
        matrix[i][j] = b;
        a += b;
      }
    }
    return a;
  }
}
```

## Ones and Zeroes

https://neetcode.io/problems/ones-and-zeroes/question

```js
class Solution {
  /*
   * @param {string[]} strs
   * @param {number} m
   * @param {number} n
   * @return {number}
   */
  findMaxForm(strs, m, n) {
    const count1 = (s) => {
      let a = 0;
      for (let c of s) if (c == "1") a++;
      return a;
    };

    let dp = Array(m + 1)
      .fill()
      .map((x) => Array(n + 1).fill(0));
    for (let s of strs) {
      const a1 = count1(s),
        a0 = s.length - a1;
      for (let i = m; i >= a0; i--) {
        for (let j = n; j >= a1; j--) {
          dp[i][j] = Math.max(dp[i][j], dp[i - a0][j - a1] + 1);
        }
      }
    }
    return dp[m][n];
  }
}
```

## 2 Keys Keyboard

https://leetcode.com/problems/2-keys-keyboard/description/

```js
/**
 * @param {number} n
 * @return {number}
 */
const minSteps = (n) => {
  let dp = Array(n + 1).fill(0);
  for (let i = 2; i <= n; i++) {
    dp[i] = i;
    for (let j = 2; j * j <= i; j++) {
      if (i % j == 0) {
        dp[i] = dp[i / j] + j;
        break;
      }
    }
  }
  return dp[n];
};
```

```js
class Solution {
  /**
   * @param {number} n
   * @return {number}
   */
  minSteps(n) {
    if (n == 1) return 0;
    let a = 0;
    for (let i = 2; i * i <= n; i++) {
      while (n % i == 0) {
        a += i;
        n /= i;
      }
    }
    return a + (n > 1 ? n : 0);
  }
}
```

## Maximum Alternating Subsequence Sum

https://leetcode.com/problems/maximum-alternating-subsequence-sum/description/

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  maxAlternatingSum(nums) {
    const n = nums.length;
    let dp = Array(n)
      .fill()
      .map((x) => Array(2).fill(0));
    dp[0][0] = nums[0];
    for (let i = 1; i < n; i++) {
      dp[i][0] = Math.max(dp[i - 1][0], dp[i - 1][1] + nums[i]);
      dp[i][1] = Math.max(dp[i - 1][1], dp[i - 1][0] - nums[i]);
    }
    return Math.max(dp[n - 1][0], dp[n - 1][1]);
  }
}
```

## Edit Distance -150

https://neetcode.io/problems/edit-distance/question

```js
class Solution {
  /*
   * @param {string} word1
   * @param {string} word2
   * @return {number}
   */
  minDistance(word1, word2) {
    const n1 = word1.length,
      n2 = word2.length;
    let dp = Array(n1 + 1)
      .fill()
      .map((x) => Array(n2 + 1).fill(Infinity));
    for (let i1 = 0; i1 <= n1; i1++) dp[i1][0] = i1;
    for (let i2 = 0; i2 <= n2; i2++) dp[0][i2] = i2;
    for (let i1 = 1; i1 <= n1; i1++) {
      for (let i2 = 1; i2 <= n2; i2++) {
        if (word1[i1 - 1] == word2[i2 - 1]) dp[i1][i2] = dp[i1 - 1][i2 - 1];
        else
          dp[i1][i2] = Math.min(
            dp[i1 - 1][i2 - 1] + 1,
            dp[i1 - 1][i2] + 1,
            dp[i1][i2 - 1] + 1,
          );
      }
    }
    return dp[n1][n2];
  }
}
```

## Number of Dice Rolls with Target Sum

https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/description/

```js
class Solution {
  /**
   * @param {number} n
   * @param {number} k
   * @param {number} target
   * @return {number}
   */
  numRollsToTarget(n, k, target) {
    let dp = Array(n + 1)
      .fill()
      .map((x) => Array(target + 1).fill(0));
    dp[0][0] = 1;
    for (let i1 = 1; i1 <= n; i1++) {
      for (let i2 = 1; i2 <= target; i2++) {
        for (let a = 1; a <= k && a <= i2; a++) {
          dp[i1][i2] = (dp[i1][i2] + dp[i1 - 1][i2 - a]) % (1e9 + 7);
        }
      }
    }
    return dp[n][target];
  }
}
```

## Minimum Falling Path Sum

https://leetcode.com/problems/minimum-falling-path-sum/description/

```js
class Solution {
  /**
   * @param {number[][]} matrix
   * @return {number}
   */
  minFallingPathSum(matrix) {
    const m = matrix.length,
      n = matrix[0].length;
    for (let i = 1; i < m; i++) {
      matrix[i][0] += Math.min(matrix[i - 1][0], matrix[i - 1][1]);
      matrix[i][n - 1] += Math.min(matrix[i - 1][n - 2], matrix[i - 1][n - 1]);
      for (let j = 1; j < n - 1; j++) {
        matrix[i][j] += Math.min(
          matrix[i - 1][j - 1],
          matrix[i - 1][j],
          matrix[i - 1][j + 1],
        );
      }
    }
    return Math.min(...matrix[m - 1]);
  }
}
```

## Out of Boundary Paths

https://leetcode.com/problems/out-of-boundary-paths/description/

```js
class Solution {
  /**
   * @param {number} m
   * @param {number} n
   * @param {number} maxMove
   * @param {number} startRow
   * @param {number} startColumn
   * @return {number}
   */
  findPaths(m, n, maxMove, startRow, startColumn) {
    let a = 0,
      dp = Array(m)
        .fill()
        .map((x) => Array(n).fill(0));
    dp[startRow][startColumn] = 1;
    for (let k = 0; k < maxMove; k++) {
      let dp1 = Array(m)
        .fill()
        .map((x) => Array(n).fill(0));
      for (let i = 0; i < m; i++) {
        for (let j = 0; j < n; j++) {
          for (let [dy, dx] of [
            [1, 0],
            [-1, 0],
            [0, 1],
            [0, -1],
          ]) {
            const y = i + dy,
              x = j + dx;
            if (y < 0 || y >= m || x < 0 || x >= n)
              a = (a + dp[i][j]) % (1e9 + 7);
            else dp1[y][x] = (dp1[y][x] + dp[i][j]) % (1e9 + 7);
          }
        }
      }
      dp = dp1;
    }
    return a;
  }
}
```

## Longest Ideal Subsequence

https://leetcode.com/problems/longest-ideal-subsequence/description/

```js
class Solution {
  /**
   * @param {string} s
   * @return {number}
   */
  longestIdealString(s, k) {
    let a = [...s].map((x) => x.charCodeAt(0) - 97);
    let dp = Array(26).fill(0);
    dp[a[0]] = 1;
    for (let i = 1; i < s.length; i++) {
      let b = 0;
      for (let j = 0; j < 26; j++) {
        if (Math.abs(j - a[i]) <= k) b = Math.max(b, dp[j]);
      }
      dp[a[i]] = b + 1;
    }
    return Math.max(...dp);
  }
}
```

## Count Number of Teams

https://leetcode.com/problems/count-number-of-teams/description/

```js
class Solution {
  /**
   * @param {number[]} rating
   * @return {number}
   */
  numTeams(rating) {
    let a = 0;
    for (let i0 = 1; i0 < rating.length - 1; i0++) {
      let l1 = 0,
        l2 = 0;
      for (let i = i0 - 1; i >= 0; i--) {
        if (rating[i] < rating[i0]) l1++;
        if (rating[i] > rating[i0]) l2++;
      }
      let r1 = 0,
        r2 = 0;
      for (let i = i0 + 1; i < rating.length; i++) {
        if (rating[i] > rating[i0]) r1++;
        if (rating[i] < rating[i0]) r2++;
      }
      a += l1 * r1 + l2 * r2;
    }
    return a;
  }
}
```

## Flip String to Monotone Increasing

https://leetcode.com/problems/flip-string-to-monotone-increasing/description/

```js
class Solution {
  /**
   * @param {string} s
   * @return {number}
   */
  minFlipsMonoIncr(s) {
    let a = 0,
      b = 0;
    for (let i of s) {
      if (i == "1") b++;
      else a = Math.min(a + 1, b);
    }
    return a;
  }
}
```

---

---

---

# Advanced Graphs

## Path with Minimum Effort

https://neetcode.io/problems/path-with-minimum-effort/question

```js
class Solution {
  /*
   * @param {number[][]} heights
   * @return {number}
   */
  minimumEffortPath(heights) {
    const m = heights.length,
      n = heights[0].length;
    let dp = Array(m)
      .fill()
      .map(() => Array(n).fill(Infinity));
    dp[0][0] = 0;
    let q = [[0, 0, 0]];
    while (q.length) {
      q.sort((x1, x2) => x2[0] - x1[0]);
      let [d0, y0, x0] = q.pop();
      if (y0 == m - 1 && x0 == n - 1) return d0;
      if (d0 > dp[y0][x0]) continue;
      for (let [dy, dx] of [
        [1, 0],
        [-1, 0],
        [0, 1],
        [0, -1],
      ]) {
        let y1 = y0 + dy,
          x1 = x0 + dx;
        if (y1 < 0 || y1 >= m || x1 < 0 || x1 >= n) continue;
        let d1 = Math.max(d0, Math.abs(heights[y0][x0] - heights[y1][x1]));
        if (d1 < dp[y1][x1]) {
          dp[y1][x1] = d1;
          q.push([d1, y1, x1]);
        }
      }
    }
    return 0;
  }
}
```

## Network Delay Time -150

https://neetcode.io/problems/network-delay-time/question

```js
class Solution {
  /*
   * @param {number[][]} times
   * @param {number} n
   * @param {number} k
   * @return {number}
   */
  networkDelayTime(times, n, k) {
    let a = Array(n)
      .fill()
      .map((x) => []);
    for (let [i1, i2, t] of times) a[i1 - 1].push([i2 - 1, t]);
    let b = Array(n).fill(Infinity);
    k--;
    b[k] = 0;
    let q = [[k, 0]];
    while (q.length) {
      let q0 = [];
      while (q.length) {
        const [i, t] = q.pop();
        for (let [ii, ti] of a[i]) {
          if (t + ti < b[ii]) {
            b[ii] = t + ti;
            q0.push([ii, t + ti]);
          }
        }
      }
      q = q0;
    }
    const c = Math.max(...b);
    return c == Infinity ? -1 : c;
  }
}
```

```js
class Solution {
  /*
   * @param {number[][]} times
   * @param {number} n
   * @param {number} k
   * @return {number}
   */
  networkDelayTime(times, n, k) {
    let a = Array(n)
      .fill()
      .map((x) => []);
    for (let [i1, i2, t] of times) a[i1 - 1].push([i2 - 1, t]);
    let b = Array(n).fill(Infinity);
    k--;
    b[k] = 0;
    let q = [[k, 0]];
    while (q.length) {
      q.sort((x1, x2) => x2[1] - x1[1]);
      let [i, t] = q.pop();
      if (t > b[i]) continue;
      for (let [ii, ti] of a[i]) {
        if (t + ti < b[ii]) {
          b[ii] = t + ti;
          q.push([ii, t + ti]);
        }
      }
    }
    let ans = Math.max(...b);
    return ans == Infinity ? -1 : ans;
  }
}
```

## Min Cost to Connect Points -150

https://neetcode.io/problems/min-cost-to-connect-points/question

```js
class Solution {
  /*
   * @param {number[][]} points
   * @return {number}
   */
  minCostConnectPoints(points) {
    const n = points.length;
    let a = Array(n).fill(Infinity),
      b = Array(n).fill(false),
      c = 0;
    a[0] = 0;
    for (let i = 0; i < n; i++) {
      let i1 = -1;
      for (let k = 0; k < n; k++) {
        if (!b[k] && (i1 == -1 || a[k] < a[i1])) i1 = k;
      }
      c += a[i1];
      b[i1] = true;
      for (let k = 0; k < n; k++) {
        if (b[k]) continue;
        let d =
          Math.abs(points[i1][0] - points[k][0]) +
          Math.abs(points[i1][1] - points[k][1]);
        a[k] = Math.min(a[k], d);
      }
    }
    return c;
  }
}
```

## Path with Maximum Probability

https://neetcode.io/problems/path-with-maximum-probability/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} edges
   * @param {number[]} succProb
   * @param {number} start_node
   * @param {number} end_node
   * @return {number}
   */
  maxProbability(n, edges, succProb, start_node, end_node) {
    let g = Array(n)
      .fill()
      .map(() => []);
    for (let i = 0; i < edges.length; i++) {
      const [u, v] = edges[i];
      g[u].push([v, succProb[i]]);
      g[v].push([u, succProb[i]]);
    }
    let dp = Array(n).fill(0);
    dp[start_node] = 1;
    let q = [[1, start_node]];
    while (q.length) {
      q.sort((a, b) => b[0] - a[0]);
      const [p, u] = q.shift();
      if (u == end_node) return p;
      if (p < dp[u]) continue;
      for (let [v, w] of g[u]) {
        let p1 = p * w;
        if (p1 > dp[v]) {
          dp[v] = p1;
          q.push([p1, v]);
        }
      }
    }

    return 0;
  }
}
```

## Find the Safest Path in a Grid

https://neetcode.io/problems/find-the-safest-path-in-a-grid/question

```js
class Solution {
  /*
   * @param {number[][]} grid
   * @return {number}
   */
  maximumSafenessFactor(grid) {
    const n = grid.length;
    let a = Array(n)
      .fill()
      .map(() => Array(n).fill(-1));
    let q = [];
    for (let i = 0; i < n; i++) {
      for (let j = 0; j < n; j++) {
        if (grid[i][j] == 1) {
          a[i][j] = 0;
          q.push([i, j]);
        }
      }
    }

    const dir = [0, 1, 0, -1, 0];
    let h = 0;
    while (h < q.length) {
      let [i, j] = q[h++];
      for (let k = 0; k < 4; k++) {
        let y = i + dir[k],
          x = j + dir[k + 1];
        if (y < 0 || y >= n || x < 0 || x >= n || a[y][x] != -1) continue;
        a[y][x] = a[i][j] + 1;
        q.push([y, x]);
      }
    }

    const canReach = (d) => {
      if (a[0][0] < d) return false;
      let q = [[0, 0]];
      let vst = Array(n)
        .fill()
        .map(() => Array(n).fill(false));
      vst[0][0] = true;
      for (let h = 0; h < q.length; h++) {
        let [i, j] = q[h];
        if (i == n - 1 && j == n - 1) return true;
        for (let k = 0; k < 4; k++) {
          let y = i + dir[k],
            x = j + dir[k + 1];
          if (y < 0 || y >= n || x < 0 || x >= n) continue;
          if (vst[y][x] || a[y][x] < d) continue;
          vst[y][x] = true;
          q.push([y, x]);
        }
      }
      return false;
    };

    let l = 0,
      r = 2 * (n - 1);
    while (l < r) {
      let m = (l + r + 1) >> 1;
      if (canReach(m)) l = m;
      else r = m - 1;
    }
    return l;
  }
}
```

## Cheapest Flights Within K Stops -150

https://neetcode.io/problems/cheapest-flight-path/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} flights
   * @param {number} src
   * @param {number} dst
   * @param {number} k
   * @return {number}
   */
  findCheapestPrice(n, flights, src, dst, k) {
    let a = Array(n).fill(Infinity);
    a[src] = 0;
    for (let i = 0; i <= k; i++) {
      let b = [...a];
      for (let [i1, i2, t] of flights) {
        if (a[i1] != Infinity) b[i2] = Math.min(b[i2], a[i1] + t);
      }
      a = b;
    }
    return a[dst] == Infinity ? -1 : a[dst];
  }
}
```

## Find the City With the Smallest Number of Neighbors at a Threshold Distance

https://neetcode.io/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} edges
   * @param {number} distanceThreshold
   * @return {number}
   */
  findTheCity(n, edges, distanceThreshold) {
    let a = Array(n)
      .fill()
      .map(() => Array(n).fill(Infinity));
    for (let i = 0; i < n; i++) a[i][i] = 0;
    for (let [i1, i2, w] of edges) [a[i1][i2], a[i2][i1]] = [w, w];
    for (let k = 0; k < n; k++) {
      for (let i = 0; i < n; i++) {
        for (let j = 0; j < n; j++)
          a[i][j] = Math.min(a[i][j], a[i][k] + a[k][j]);
      }
    }
    let ans = -1,
      min = Infinity;
    for (let i = 0; i < n; i++) {
      let cnt = 0;
      for (let j = 0; j < n; j++) {
        if (i != j && a[i][j] <= distanceThreshold) cnt++;
      }
      if (cnt <= min) [min, ans] = [cnt, i];
    }
    return ans;
  }
}
```

## Minimum Cost to Convert String I

https://neetcode.io/problems/minimum-cost-to-convert-string-i/question

```js
class Solution {
  /*
   * @param {string} source
   * @param {string} target
   * @param {string[]} original
   * @param {string[]} changed
   * @param {number[]} cost
   * @return {number}
   */
  minimumCost(source, target, original, changed, cost) {
    let a = Array(26)
      .fill()
      .map(() => Array(26).fill(Infinity));

    for (let i = 0; i < 26; i++) a[i][i] = 0;
    for (let i = 0; i < cost.length; i++) {
      let i1 = original[i].charCodeAt(0) - 97;
      let i2 = changed[i].charCodeAt(0) - 97;
      a[i1][i2] = Math.min(a[i1][i2], cost[i]);
    }
    for (let k = 0; k < 26; k++) {
      for (let i = 0; i < 26; i++) {
        for (let j = 0; j < 26; j++) {
          a[i][j] = Math.min(a[i][j], a[i][k] + a[k][j]);
        }
      }
    }
    let ans = 0;
    for (let i = 0; i < source.length; i++) {
      let i1 = source.charCodeAt(i) - 97;
      let i2 = target.charCodeAt(i) - 97;
      if (a[i1][i2] == Infinity) return -1;
      ans += a[i1][i2];
    }
    return ans;
  }
}
```

## Number of Ways to Arrive at Destination

https://neetcode.io/problems/number-of-ways-to-arrive-at-destination/question

```js
class Solution {
  /*
   * @param {number} n
   * @param {number[][]} roads
   * @return {number}
   */
  countPaths(n, roads) {
    const mod = 1e9 + 7;
    let a = Array(n)
      .fill()
      .map(() => []);
    for (let [i1, i2, t] of roads) {
      a[i1].push([i2, t]);
      a[i2].push([i1, t]);
    }
    let b = Array(n).fill(Infinity);
    let c = Array(n).fill(0);
    let vst = Array(n).fill(false);
    b[0] = 0;
    c[0] = 1;
    for (let i = 0; i < n; i++) {
      let i1 = -1;
      for (let k = 0; k < n; k++) {
        if (!vst[k] && (i1 == -1 || b[k] < b[i1])) i1 = k;
      }
      vst[i1] = true;
      for (let [ii, t] of a[i1]) {
        let d = b[i1] + t;
        if (d < b[ii]) [b[ii], c[ii]] = [d, c[i1]];
        else if (d == b[ii]) c[ii] = (c[ii] + c[i1]) % mod;
      }
    }
    return c[n - 1];
  }
}
```

---

---

---

# Bit manupulation

## Single Number II

https://leetcode.com/problems/single-number-ii/description/

```js
/**
 * @param {number[]} nums
 * @return {number}
 */
const singleNumber = (nums) => {
  let a = 0,
    b = 0;
  for (let i of nums) {
    a = (a ^ i) & ~b;
    b = (b ^ i) & ~a;
  }
  return a;
};
```

## Single Number III

https://neetcode.io/problems/single-number-iii/question

```js
class Solution {
  /*
   * @param {number[]} nums
   * @return {number[]}
   */
  singleNumber(nums) {
    let a = 0;
    for (let i of nums) a ^= i;
    let b = a & -a,
      c = 0,
      d = 0;
    for (let i of nums) {
      if (i & b) c ^= i;
      else d ^= i;
    }
    return [c, d];
  }
}
```

## Sum of Two Integers -75 -150

https://neetcode.io/problems/sum-of-two-integers/question

```js
class Solution {
  /*
   * @param {number} a
   * @param {number} b
   * @return {number}
   */
  getSum(a, b) {
    while (b) [a, b] = [a ^ b, (a & b) << 1];
    return a;
  }
}
```

## Reverse Integer -150

https://neetcode.io/problems/reverse-integer/question

```js
class Solution {
  /*
   * @param {number} x
   * @return {number}
   */
  reverse(x) {
    let a = "";
    for (let i of Math.abs(x) + "") a = i + a;
    const b = x >= 0 ? +a : -a;
    return b < -(2 ** 31) || b > 2 ** 31 - 1 ? 0 : b;
  }
}
```

## Bitwise XOR of All Pairings

https://neetcode.io/problems/bitwise-xor-of-all-pairings/question

```js
class Solution {
  /**
   * @param {number[]} nums1
   * @param {number[]} nums2
   * @return {number}
   */
  xorAllNums(nums1, nums2) {
    let a = 0;
    if (nums1.length % 2) {
      for (let i of nums2) a ^= i;
    }
    if (nums2.length % 2) {
      for (let i of nums1) a ^= i;
    }
    return a;
  }
}
```

## Largest Combination With Bitwise AND Greater Than Zero

https://neetcode.io/problems/largest-combination-with-bitwise-and-greater-than-zero/question

```js
class Solution {
  /**
   * @param {number[]} candidates
   * @return {number}
   */
  largestCombination(candidates) {
    let a = 0;
    for (let i = 0; i < 32; i++) {
      let b = 0;
      for (let ii of candidates) {
        if (ii & (1 << i)) b++;
        a = Math.max(a, b);
      }
    }
    return a;
  }
}
```

## XOR Queries of a Subarray

https://neetcode.io/problems/xor-queries-of-a-subarray/question

```js
class Solution {
  /**
   * @param {number[]} arr
   * @param {number[][]} queries
   * @return {number[]}
   */
  xorQueries(arr, queries) {
    let a = [0],
      b = [];
    for (let i of arr) a.push(a.at(-1) ^ i);
    for (let [l, r] of queries) b.push(a[l] ^ a[r + 1]);
    return b;
  }
}
```

## Maximum XOR for Each Query

https://neetcode.io/problems/maximum-xor-for-each-query/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @param {number} maximumBit
   * @return {number[]}
   */
  getMaximumXor(nums, maximumBit) {
    let a = nums.reduce((a, x) => a ^ x, 0);
    let b = [],
      c = 2 ** maximumBit - 1;
    for (let i = nums.length - 1; i >= 0; i--) {
      b.push(a ^ c);
      a ^= nums[i];
    }
    return b;
  }
}
```

## Neighboring Bitwise XOR

https://neetcode.io/problems/neighboring-bitwise-xor/question

```js
class Solution {
  /**
   * @param {number[]} derived
   * @return {boolean}
   */
  doesValidArrayExist(derived) {
    let a = 0;
    for (let i of derived) a ^= i;
    return !a;
  }
}
```

## Shortest Subarray With OR at Least K II

https://neetcode.io/problems/shortest-subarray-with-or-at-least-k-ii/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @param {number} k
   * @return {number}
   */
  minimumSubarrayLength(nums, k) {
    const n = nums.length;
    let a = n + 1,
      b = 0,
      i = 0;
    let c = Array(32).fill(0);
    if (k == 0) return 1;
    for (let ii = 0; ii < n; ii++) {
      let x = nums[ii];
      while (x) {
        let d = 31 - Math.clz32(x & -x);
        c[d]++;
        b |= 1 << d;
        x &= x - 1;
      }
      while (b >= k) {
        a = Math.min(a, ii - i + 1);
        x = nums[i];
        while (x) {
          let d = 31 - Math.clz32(x & -x);
          c[d]--;
          if (c[d] === 0) b &= ~(1 << d);
          x &= x - 1;
        }
        i++;
      }
    }
    return a <= n ? a : -1;
  }
}
```

## Bitwise AND of Numbers Range

https://neetcode.io/problems/bitwise-and-of-numbers-range/question

```js
class Solution {
  /**
   * @param {number} left
   * @param {number} right
   * @return {number}
   */
  rangeBitwiseAnd(left, right) {
    let a = 0;
    while (left != right) {
      left >>= 1;
      right >>= 1;
      a++;
    }
    return left << a;
  }
}
```

## Find Kth Bit in Nth Binary String

https://neetcode.io/problems/find-kth-bit-in-nth-binary-string/question

```js
class Solution {
  /**
   * @param {number} n
   * @param {number} k
   * @return {string}
   */
  findKthBit(n, k) {
    let a = 2 ** n - 1,
      b = false;
    while (a > 1) {
      const c = (a / 2) | 0;
      if (k <= c) a = c;
      else if (k > c + 1) {
        k = 1 + a - k;
        a = c;
        b = !b;
      } else return b ? "0" : "1";
    }
    return b ? "1" : "0";
  }
}
```

## Count Triplets That Can Form Two Arrays of Equal XOR

https://neetcode.io/problems/count-triplets-that-can-form-two-arrays-of-equal-xor/question

```js
class Solution {
  /**
   * @param {number[]} arr
   * @return {number}
   */
  countTriplets(arr) {
    const n = arr.length;
    let a = 0;
    for (let i1 = 0; i1 < n - 1; i1++) {
      let b = arr[i1];
      for (let i2 = i1 + 1; i2 < n; i2++) {
        b ^= arr[i2];
        if (b == 0) a += i2 - i1;
      }
    }
    return a;
  }
}
```

## Minimum Array End

https://neetcode.io/problems/minimum-array-end/question

```js
class Solution {
  /**
   * @param {number} n
   * @param {number} x
   * @return {number}
   */
  minEnd(n, x) {
    let a = BigInt(x),
      b = BigInt(n - 1);
    for (let i = 0; b > 0n; i++) {
      if ((a & (1n << BigInt(i))) == 0n) {
        a |= (b & 1n) << BigInt(i);
        b >>= 1n;
      }
    }
    return Number(a);
  }
}
```

```js
class Solution {
  /**
   * @param {number} n
   * @param {number} x
   * @return {number}
   */
  minEnd(n, x) {
    let a = x,
      b = n - 1,
      i = 1;
    while (b > 0) {
      if (Math.floor(a / i) % 2 == 0) {
        a += (b % 2) * i;
        b = Math.floor(b / 2);
      }
      i *= 2;
    }
    return a;
  }
}
```

## Find if Array Can Be Sorted

https://neetcode.io/problems/find-if-array-can-be-sorted/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {boolean}
   */
  canSortArray(nums) {
    const fn = (n) => {
      let a = 0;
      while (n) [n, a] = [n & (n - 1), a + 1];
      return a;
    };

    let b = -Infinity,
      cmin = nums[0],
      cmax = nums[0],
      d = fn(nums[0]);
    for (let i = 1; i < nums.length; i++) {
      const x = nums[i],
        e = fn(x);
      if (e == d) {
        cmin = Math.min(cmin, x);
        cmax = Math.max(cmax, x);
      } else {
        if (cmin < b) return false;
        b = cmax;
        cmin = x;
        cmax = x;
        d = e;
      }
    }
    return cmin >= b;
  }
}
```

## Longest Subarray With Maximum Bitwise AND

https://neetcode.io/problems/longest-subarray-with-maximum-bitwise-and/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  longestSubarray(nums) {
    const a = Math.max(...nums);
    let b0 = 0,
      b = 0;
    for (let i of nums) {
      b++;
      if (i != a) b = 0;
      b0 = Math.max(b0, b);
    }
    return b0;
  }
}
```

## Longest Nice Subarray

https://neetcode.io/problems/longest-nice-subarray/question

```js
class Solution {
  /**
   * @param {number[]} nums
   * @return {number}
   */
  longestNiceSubarray(nums) {
    let a = 0,
      b = 0,
      i1 = 0;
    for (let i2 = 0; i2 < nums.length; i2++) {
      while (b & nums[i2]) [b, i1] = [b ^ nums[i1], i1 + 1];
      a = Math.max(a, i2 - i1 + 1);
      b ^= nums[i2];
    }
    return a;
  }
}
```

## Find the Longest Substring Containing Vowels in Even Counts

https://neetcode.io/problems/find-the-longest-substring-containing-vowels-in-even-counts/question

```js
class Solution {
  /**
   * @param {string} s
   * @return {number}
   */
  findTheLongestSubstring(s) {
    let a = 0,
      b = 0;
    const d = Array(32).fill(-2);
    d[0] = -1;
    for (let i = 0; i < s.length; i++) {
      const c = "aeiou".indexOf(s[i]);
      if (c >= 0) a ^= 1 << c;
      if (d[a] >= -1) b = Math.max(b, i - d[a]);
      else d[a] = i;
    }
    return b;
  }
}
```

## Minimize XOR

https://neetcode.io/problems/minimize-xor/question

```js
class Solution {
  /**
   * @param {number} num1
   * @param {number} num2
   * @return {number}
   */
  minimizeXor(num1, num2) {
    const fn = (n) => {
      let a = 0;
      while (n) [n, a] = [n & (n - 1), a + 1];
      return a;
    };
    let a = fn(num2),
      b = 0;
    for (let i = 30; i >= 0 && a > 0; i--) {
      if ((num1 >> i) & 1) [a, b] = [a - 1, b | (1 << i)];
    }
    for (let i = 0; i <= 30 && a > 0; i++) {
      if (!((num1 >> i) & 1)) [a, b] = [a - 1, b | (1 << i)];
    }
    return b;
  }
}
```

---

---

---

# Math & Geometry

## Insert Greatest Common Divisors in Linked List

https://neetcode.io/problems/insert-greatest-common-divisors-in-linked-list/question

```js
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     constructor(val = 0, next = null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
class Solution {
  /**
   * @param {ListNode} head
   * @return {ListNode}
   */
  insertGreatestCommonDivisors(head) {
    const gcm = (a, b) => {
      while (b) [a, b] = [b, a % b];
      return a;
    };

    let n = head;
    while (n.next) {
      n.next = new ListNode(gcm(n.val, n.next.val), n.next);
      n = n.next.next;
    }
    return head;
  }
}
```

## Magic Squares In Grid

https://neetcode.io/problems/magic-squares-in-grid/question

```js
class Solution {
  /**
   * @param {number[][]} grid
   * @return {number}
   */
  numMagicSquaresInside(grid) {
    const m = grid.length,
      n = grid[0].length;
    let a = 0;
    for (let i = 1; i < m - 1; i++) {
      for (let j = 1; j < n - 1; j++) {
        if (grid[i][j] != 5 || grid[i][j + 1] == 5) continue;
        if (grid[i - 1][j - 1] + 5 + grid[i + 1][j + 1] != 15) continue;
        if (grid[i + 1][j - 1] + 5 + grid[i - 1][j + 1] != 15) continue;
        let b = true;
        for (let k = -1; k < 2; k++) {
          if (grid[i + k][j - 1] + grid[i + k][j] + grid[i + k][j + 1] != 15) {
            b = false;
            break;
          }
          if (grid[i - 1][j + k] + grid[i][j + k] + grid[i + 1][j + k] != 15) {
            b = false;
            break;
          }
        }
        if (b) a++;
      }
    }
    return a;
  }
}
```

## Rotate Image -75 -150

https://neetcode.io/problems/rotate-matrix/question

```js
class Solution {
  /**
   * @param {number[][]} matrix
   * @return {void}
   */
  rotate(matrix) {
    const n = matrix.length;
    let i1 = 0,
      i2 = n - 1,
      j1 = 0,
      j2 = n - 1;
    while (i1 < n >> 1) {
      for (let k = 0; k < i2 - i1; k++) {
        [
          matrix[i1 + k][j2],
          matrix[i2][j2 - k],
          matrix[i2 - k][j1],
          matrix[i1][j1 + k],
        ] = [
          matrix[i1][j1 + k],
          matrix[i1 + k][j2],
          matrix[i2][j2 - k],
          matrix[i2 - k][j1],
        ];
      }
      (i1++, i2--, j1++, j2--);
    }
  }
}
```

## Spiral Matrix -75 -150

https://neetcode.io/problems/spiral-matrix/question

```js
class Solution {
  /**
   * @param {number[][]} matrix
   * @return {number[]}
   */
  spiralOrder(matrix) {
    const m = matrix.length,
      n = matrix[0].length;
    let i1 = 0,
      i2 = m - 1,
      j1 = 0,
      j2 = n - 1;
    let a = [];
    while (i1 <= i2 && j1 <= j2) {
      for (let j = j1; j <= j2; j++) a.push(matrix[i1][j]);
      i1++;
      for (let i = i1; i <= i2; i++) a.push(matrix[i][j2]);
      j2--;
      if (i1 <= i2) {
        for (let j = j2; j >= j1; j--) a.push(matrix[i2][j]);
        i2--;
      }
      if (j1 <= j2) {
        for (let i = i2; i >= i1; i--) a.push(matrix[i][j1]);
        j1++;
      }
    }
    return a;
  }
}
```

## Spiral Matrix II

https://neetcode.io/problems/spiral-matrix-ii/question

```js
class Solution {
  /**
   * @param {number} n
   * @return {number[][]}
   */
  generateMatrix(n) {
    let i1 = 0,
      i2 = n - 1,
      j1 = 0,
      j2 = n - 1;
    let a = Array(n)
        .fill()
        .map((x) => Array(n)),
      b = 0;
    while (b < n ** 2) {
      for (let j = j1; j <= j2; j++) a[i1][j] = ++b;
      i1++;
      for (let i = i1; i <= i2; i++) a[i][j2] = ++b;
      j2--;
      for (let j = j2; j >= j1; j--) a[i2][j] = ++b;
      i2--;
      for (let i = i2; i >= i1; i--) a[i][j1] = ++b;
      j1++;
    }
    return a;
  }
}
```

## Spiral Matrix III

https://neetcode.io/problems/spiral-matrix-iii/question

```js
class Solution {
  spiralMatrixIII(rows, cols, rStart, cStart) {
    let a = [[rStart, cStart]],
      i = rStart,
      j = cStart,
      b = 1;
    const d = [
      [0, 1],
      [1, 0],
      [0, -1],
      [-1, 0],
    ];
    while (a.length < rows * cols) {
      for (let k = 0; k < 2; k++) {
        for (let kk = 0; kk < b; kk++) {
          i += d[k * 2][0];
          j += d[k * 2][1];
          if (i >= 0 && i < rows && j >= 0 && j < cols) a.push([i, j]);
        }
        for (let kk = 0; kk < b; kk++) {
          i += d[k * 2 + 1][0];
          j += d[k * 2 + 1][1];
          if (i >= 0 && i < rows && j >= 0 && j < cols) a.push([i, j]);
        }
        b++;
      }
    }
    return a;
  }
}
```

## Spiral Matrix IV

https://neetcode.io/problems/spiral-matrix-iv/question

```js
class Solution {
  spiralMatrix(m, n, head) {
    let i1 = 0,
      i2 = m - 1,
      j1 = 0,
      j2 = n - 1;
    let a = Array(m)
      .fill()
      .map((x) => Array(n).fill(-1));
    let b = head;
    while (b) {
      for (let j = j1; j <= j2; j++) {
        [a[i1][j], b] = [b.val, b.next];
        if (!b) return a;
      }
      i1++;
      for (let i = i1; i <= i2; i++) {
        [a[i][j2], b] = [b.val, b.next];
        if (!b) return a;
      }
      j2--;
      for (let j = j2; j >= j1; j--) {
        [a[i2][j], b] = [b.val, b.next];
        if (!b) return a;
      }
      i2--;
      for (let i = i2; i >= i1; i--) {
        [a[i][j1], b] = [b.val, b.next];
        if (!b) return a;
      }
      j1++;
    }
    return a;
  }
}
```

## Set Matrix Zeroes -75 -150

https://neetcode.io/problems/set-zeroes-in-matrix/question

```js
class Solution {
  /**
   * @param {number[][]} matrix
   * @return {void}
   */
  setZeroes(matrix) {
    const m = matrix.length,
      n = matrix[0].length;
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (matrix[i][j] != 0) continue;
        for (let ii = 0; ii < m; ii++) {
          if (matrix[ii][j] != 0) matrix[ii][j] = null;
        }
        for (let jj = 0; jj < n; jj++) {
          if (matrix[i][jj] != 0) matrix[i][jj] = null;
        }
      }
    }
    for (let i = 0; i < m; i++) {
      for (let j = 0; j < n; j++) {
        if (!matrix[i][j]) matrix[i][j] = 0;
      }
    }
  }
}
```

```js
class Solution {
  /**
   * @param {number[][]} matrix
   * @return {void}
   */
  setZeroes(matrix) {
    const m = matrix.length,
      n = matrix[0].length;
    let a = false,
      b = false;
    for (let i = 0; i < m; i++) {
      if (matrix[i][0] == 0) a = true;
    }
    for (let j = 0; j < n; j++) {
      if (matrix[0][j] == 0) b = true;
    }
    for (let i = 1; i < m; i++) {
      for (let j = 1; j < n; j++) {
        if (matrix[i][j] == 0) {
          matrix[i][0] = 0;
          matrix[0][j] = 0;
        }
      }
    }
    for (let i = 1; i < m; i++) {
      for (let j = 1; j < n; j++) {
        if (matrix[i][0] == 0 || matrix[0][j] == 0) matrix[i][j] = 0;
      }
    }
    if (a) for (let i = 0; i < m; i++) matrix[i][0] = 0;
    if (b) for (let j = 0; j < n; j++) matrix[0][j] = 0;
  }
}
```

## Integer to Roman

https://neetcode.io/problems/integer-to-roman/question

```js
class Solution {
  /**
   * @param {number} num
   * @return {string}
   */
  intToRoman(num) {
    let a = "";
    while (num >= 1000) {
      a += "M";
      num -= 1000;
    }
    if (num >= 900) {
      a += "CM";
      num -= 900;
    } else if (num >= 500) {
      a += "D";
      num -= 500;
    } else if (num >= 400) {
      a += "CD";
      num -= 400;
    }
    while (num >= 100) {
      a += "C";
      num -= 100;
    }
    if (num >= 90) {
      a += "XC";
      num -= 90;
    } else if (num >= 50) {
      a += "L";
      num -= 50;
    } else if (num >= 40) {
      a += "XL";
      num -= 40;
    }
    while (num >= 10) {
      a += "X";
      num -= 10;
    }
    if (num >= 9) {
      a += "IX";
      num -= 9;
    } else if (num >= 5) {
      a += "V";
      num -= 5;
    } else if (num >= 4) {
      a += "IV";
      num -= 4;
    }
    while (num > 0) {
      a += "I";
      num--;
    }
    return a;
  }
}
```

## Pow(x, n) -150

https://neetcode.io/problems/pow-x-n/question

```js

```

## Find the Punishment Number of an Integer

https://neetcode.io/problems/find-the-punishment-number-of-an-integer/question

```js

```

## Check if Number is a Sum of Powers of Three

https://neetcode.io/problems/check-if-number-is-a-sum-of-powers-of-three/question

```js

```

## Multiply Strings -150

https://neetcode.io/problems/multiply-strings/question

```js

```

## Detect Squares -150

https://neetcode.io/problems/count-squares/question

```js

```

## Robot Bounded In Circle

https://neetcode.io/problems/robot-bounded-in-circle/question

```js

```

## Walking Robot Simulation

https://neetcode.io/problems/walking-robot-simulation/question

```js

```

## Zigzag Conversion

https://neetcode.io/problems/zigzag-conversion/question

```js

```

## Rotating the Box

https://neetcode.io/problems/rotating-the-box/question

```js

```

## Sum of Square Numbers

https://neetcode.io/problems/sum-of-square-numbers/question

```js

```

## Find Missing Observations

https://neetcode.io/problems/find-missing-observations/question

```js

```

## Minimum Time Difference

https://neetcode.io/problems/minimum-time-difference/question

```js

```

## Minimum Operations to Make a Uni-Value Grid

https://neetcode.io/problems/minimum-operations-to-make-a-uni-value-grid/question

```js

```

## Largest Submatrix With Rearrangements

https://neetcode.io/problems/largest-submatrix-with-rearrangements/question

```js

```

## Tuple with Same Product

https://neetcode.io/problems/tuple-with-same-product/question

```js

```

## Lexicographical Numbers

https://neetcode.io/problems/lexicographical-numbers/question

```js

```

## Find the Winner of the Circular Game

https://neetcode.io/problems/find-the-winner-of-the-circular-game/question

```js

```

## Count Total Number of Colored Cells

https://neetcode.io/problems/count-total-number-of-colored-cells/question

```js

```

## Prime Subtraction Operation

https://neetcode.io/problems/prime-subtraction-operation/question

```js

```

## Closest Prime Numbers in Range

https://neetcode.io/problems/closest-prime-numbers-in-range/question

```js

```

## Count Primes

https://neetcode.io/problems/count-primes/question

```js

```

## Distribute Candies Among Children II

https://neetcode.io/problems/distribute-candies-among-children-ii/question

```js

```

---

---

---

# High Problems neetcode 75/150

## Stack - Largest Rectangle In Histogram -150

https://neetcode.io/problems/largest-rectangle-in-histogram/question

```js

```

## Two Pointers - Trapping Rain Water -150

https://neetcode.io/problems/trapping-rain-water/question

```js

```

## Sliding Window - Minimum Window Substring -75 -150

https://neetcode.io/problems/minimum-window-with-characters/question

```js

```

## Sliding Window - Sliding Window Maximum -150

https://neetcode.io/problems/sliding-window-maximum/question

```js

```

## Binary Search - Median of Two Sorted Arrays -150

https://neetcode.io/problems/median-of-two-sorted-arrays/question

```js

```

## Linked List - Merge K Sorted Linked Lists -75 -150

https://neetcode.io/problems/merge-k-sorted-linked-lists/question

```js

```

## Linked List - Reverse Nodes in K-Group -150

https://neetcode.io/problems/reverse-nodes-in-k-group/question

```js

```

## Trees - Binary Tree Maximum Path Sum -75 -150

https://neetcode.io/problems/binary-tree-maximum-path-sum/question

```js

```

## Trees - Serialize and Deserialize Binary Tree -75 -150

https://neetcode.io/problems/serialize-and-deserialize-binary-tree/question

```js

```

## Tries - Word Search II -75 -150

https://neetcode.io/problems/search-for-word-ii/question

```js

```

## Heap/Priority Queue - Find Median From Data Stream -75 -150

https://neetcode.io/problems/find-median-in-a-data-stream/question

```js

```

## Intervals - Minimum Interval to Include Each Query -150

https://neetcode.io/problems/minimum-interval-including-query/question

```js

```

## Back Tracking - N-Queens -150

https://neetcode.io/problems/n-queens/question

```js

```

## Graphs - Word Ladder -150

https://neetcode.io/problems/word-ladder/question

```js

```

## 2-D DP - Longest Increasing Path in Matrix -150

https://neetcode.io/problems/longest-increasing-path-in-matrix/question

```js

```

## 2-D DP - Distinct Subsequences -150

https://neetcode.io/problems/count-subsequences/question

```js

```

## 2-D DP - Burst Balloons -150

https://neetcode.io/problems/burst-balloons/question

```js

```

## 2-D DP - Regular Expression Matching -150

https://neetcode.io/problems/regular-expression-matching/question

```js

```

## Advanced Graphs - Reconstruct Flight Path -150

https://neetcode.io/problems/reconstruct-flight-path/question

```js

```

## Advanced Graphs - Swim in Rising Water -150

https://neetcode.io/problems/swim-in-rising-water/question

```js

```

## Advanced Graphs - Alien Dictionary -75 -150

https://neetcode.io/problems/foreign-dictionary/question

```js

```
