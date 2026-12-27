---
layout:       ../../layouts/LayoutBlogMD.astro
title:        "D言語で競プロを走ろう"
createdDate:  2026-12-27T02:10:13+09:00
updatedDate:  2026-12-27T02:10:13+09:00
description:  "兼、備忘録。"
author:       "GIGAHERTZ00"
category:     "kyopro"
tags:         ["dlang"]
---

備忘録も兼ねて書く。***随時追加予定***。
ただし、基本的なお作法は公式の[D言語ツアー](https://tour.dlang.org/tour/ja/welcome/welcome-to-d)を参照されたい。(なんと日本語対応！うれしいね)

## ことはじめ
### 競プロ用テンプレ

```d
import std;
void scan(T...)(ref T args){auto a=readln.chomp.split;foreach(i,t;T)args[i]=a[i].to!t;}
T[] readarr(T)(){return readln.chomp.split.map!(x => x.to!(T)).array;}

void main(){
  
}
```
ちなみにコンパイラに`gdc`を使うと`import std;`の部分で怒られるので、競プロ用途では`dmd`か`ldc`の使用を薦める。[AOJ](https://onlinejudge.u-aizu.ac.jp/beta/ice/)は何故か`gdc`にしか対応してないので、AOJをやりたいときは大人しく
```d
import std.stdio,std.string,std.functional,std.conv,std.algorithm,std.range,std.traits,std.math,std.container,std.bigint,std.numeric,std.conv,std.typecons,std.uni,std.ascii,std.bitmanip,core.bitop;
```
のように†力技†に頼ろう。  

ちなみに`dlang-tools`を入れると`rdmd`というコンパイルと実行を同時にやってくれるコマンドが使えてこれが便利。

#### 使い方とか

```d
---略---

void main(){
  int x,y;
  char c;
  scan(x,y,c);              // 入力受け取り用の自作関数。型ごちゃまぜでもよしなにしてくれる
  int[] A = readarr!int;    // readarrは配列を返してくれる仕組み
  char[] S = readarr!char;  // 他の型にも対応
}
```

## 特に競プロに便利そうなもの
### 統一関数呼出構文(UFCS)

正しい情報は[公式HP](https://tour.dlang.org/tour/ja/gems/uniform-function-call-syntax-ufcs)を参照されたいが、端的に言うと、
```d
scan(A);
A.scan();
A.scan;
```
上記3つは全て同じ働きをする、というものである。第一引数は先頭に括り出せるし、括弧内に引数が無ければ括弧を省略できる。  
しかし、
```d
A.max(B);
```
これは流石にキモいので、用法用量は守った方がいいと思う。  

これの何が嬉しいかというと、例えば、
```d
writeln(uniq(sort(A)));
A.sort.uniq.writeln;
```
みたいなのがあったときに、下は「Aをsortしてuniq取ったやつをwriteしたいんだなー」とぱっと見で読める。ぶっちゃけそんくらい。

### 配列関連

```d
long[] A; A.length = 10;
```
なんと、プロパティに直接代入ができます(~~キモいかも~~)！例えば上記では長さ10の配列ができる。
```d
A[] = 1;
A[] += 1;
```
当たり前やけど配列全体に対しての操作も可能。
```d
foreach(idx,a; A){
  writefln("%d %d",idx,e);
}
A[0..4].writeln; // [2, 2, 2, 2] ←[a..b]で[a,b)の範囲を取得できる
```
当然、範囲for文とスライスもあります。

```d
long[] B = A ~ [1,2,3,4,5];
B ~= 1;
```
配列の結合は`~`でできて、これには複合代入演算子もある。

```d
long[] C = B.dup;
```
ディープコピーしたいよって場合は`dup()`を使ってあげてください。  

あとさっきからちょいちょい使ってるけど、
```d
A.writeln;
```
のように配列を雑に`write`に突っ込むだけで中身を確認できて、デバッグ時にこれが便利。

## 困りごと解決コーナ(旧JIS対応)
### 配列をスマートに出力したい

`writef`を使いましょう。

```d
writefln("%(%s %)",[1,2,3]);                  // これで[1,2,3]ではなく1 2 3が出力される
writefln("%(%(%s %)  %)",[[1,2,3],[1,2,4]]);  // 1 2 3  1 2 4 ←二重にもできます
writefln("%(%s %)",['a','b','c']);            // 'a' 'b' 'c'
writefln("%-(%s %)",['a','b','c']);           // a b c ←'-'を入れると余計な装飾を外せる
```

### queue無くね

`std.container.dlist`がそれっぽい。(cf. [std.container.dlist](https://dlang.org/phobos/std_container_dlist.html))

> This module implements a generic doubly-linked list container. It can be used as a queue, dequeue or stack. 

どうやらqueueに限らずdequeueやstackとしても使えるらしい。

#### 使い方とか
```d
DList!int q;
q.insertFront(1);      // 先頭に追加
q.insertBack(1);       // 末尾に追加
q.removeFront;         // 先頭要素削除
q.removeBack;          // 末尾要素削除
q.insertFront([1,2,3]) // 配列を突っ込むこともできる

// 他にも色々あるので先程貼ったページを参照することをおすすめする
```

queueとして使う場合は`insertBack`と`removeFront`を使うとFIFO感出ていいんじゃないかなと。stackとして使う場合は[std.container.slist](https://dlang.org/phobos/std_container_slist.html)のがいいかもしれない。

### set欲しい

`std.container.rbtree`を使いましょう。赤黒木のことらしい。~~正直仕組みよく解らん~~ (cf. [std.container.rbtree](https://dlang.org/phobos/std_container_rbtree.html))

#### 使い方とか
```d
auto rbt = new RedBlackTree!(long, `a < b`,false)(); // 第三引数をtrueにすると重複要素が削除されなくなる
rbt.insert(5);                                       // RedBlackTree([5])
rbt.insert(1);                                       // RedBlackTree([1, 5])
rbt.insert([3,5,7,6,2]);                             // RedBlackTree([1, 2, 3, 5, 6, 7])
rbt.removeKey(5);                                    // RedBlackTree([1, 2, 3, 6, 7])

auto rbt2 = new RedBlackTree!(long, `a < b`,false)([1,2,3,4,5]); // 作成時に配列を突っ込んでおくこともできる
```

### N進変換したい

$N \in \mathbb{Z}$, $M \in [2,36] \cap \mathbb{N}$として、
```d
N.to!string(M);
```
とすると、10進のNをM進法で表記したときの結果が得られる。

### コンフリした

<details>
  <summary>歌います。</summary>
  ズォールヒ～～↑ｗｗｗｗヴィヤーンタースｗｗｗｗｗワース フェスツｗｗｗｗｗｗｗルオルｗｗｗｗｗプローイユクｗｗｗｗｗｗｗダルフェ スォーイヴォーｗｗｗｗｗスウェンネｗｗｗｗヤットゥ ヴ ヒェンヴガｒジョｊゴアｊガオガオッガｗｗｗじゃｇｊｊ
</details>

`import std;`をした際、例えば[std.range.stride](https://dlang.org/library/std/range/stride.html)と[std.utf.stride](https://dlang.org/phobos/std_utf.html#stride)がコンフリする。こういうとき、`std.range.stride`を使いたくば
```d
std.range.stride(A, 3);
```
のようにするとよい。
