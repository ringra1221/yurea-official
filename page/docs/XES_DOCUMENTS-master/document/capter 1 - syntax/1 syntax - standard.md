
# 基本的な文法のための考え方

## 1 基本思想

### 1 形状について
XES は、ゲーム全般のイベント処理および脚本記述を目的として設計された軽量スクリプト言語です。
XESは「コマンド＋引数」を基本構造として、一番近いのは、コマンドプロンプト系言語を大幅に拡張した高機能（ゲームに特化した上位互換）な言語として位置付けられます。（そうなるように作ったつもりではある）

### 2 安定性について
文法は複雑なものはなく、実行系が安定して動作することを最優先として設計されています。
制御構造は最低限のものに限定して、頻繁に使用される if / while / for などのみで安定させています。
滅多に使われない高級構文は使わずに作れます。例えばノベルゲームを製作するなら、プログラミングに詳しくなくても、自分で脚本を書けると思います。

### 3 型について
型については静的型を基本として、β版程度に型推論も入れておきます。
動的型は誤った入力や不正値が入ってしまうと予測可能な動作が期待できない場合があるため採用していません。
これによってゲームイベント処理における安全性と一貫性を確保することができます。

### 4 つまり、まとめると
XESの設計思想は「安定性」「明快さ」「軽量性」を重視させています。
ゲームイベント処理に必要な機能だけを提供し、複雑な構文や高負荷な処理を避けることで、大規模なシナリオやイベントでも安定して動作する言語環境を実現しています。

## 2 字句の構造

### 1 識別子
変数名として扱えます。``` ( {変数} ) ``` つまり()で囲むと扱えます。
例 ```music```, ```Move```, ```x```, ```enemyHP``` 
注意 予約語と同じ名前にしてしまうと、そのコマンドが使えなくなるので注意してください。
### 2 数値リテラル
数字のみを扱えます。``` ( {数値} ) ``` つまり()で囲むと扱えます。
例 ```10```, ```256```, ```0```, ```1234567890```(10桁程度まで扱えます)

### 3 文字列リテラル
文字列を扱えます。``` " {内容} " ``` つまり""で囲むと扱えます。
例  ```Hello World```, ```Xalpha```, ```b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9```

### 4 予約語
すでにXESが使っている単語のことです。
例 ```if```, ```for```, ```while```, ```music```

### 5 コメント
コメントを置くことでメモを書けます。脚本のメモなどを扱えるように複数行にも対応しております。
1行のコメントアウト ```// {内容}```
複数行のコメントアウト ```/* {内容} */```

例 ```// 59004年14月103日 xxと合流する帰宅ルート``` ,
```
/*
59004年14月103日 xxと合流する帰宅ルート
場所 下校中の橋の上
内容 橋の上で溺れそうになっている神様を助ける
神様の好感度 100/ 現在 - 140
もし好感度が0以下になったらゲームオーバー
*/
```

### つまり、まとめると
変数名や数字は()でかこみ、文字列は""でかこめます。変数名の指定は予約語と被らないようにすることをお勧めします。

## 基本的な構文の考え方

## 文の基本形
XESの文は ```コマンド + 引数幾つか``` を基本とします。
```
{コマンド} {引数1} {引数2}
```
例
```
music id=(0) src="example.wav" run=(true) 
```
インデントは自由度を保つために、以下の形でも扱えます。
```
/variable name=(volume_1) value=(100) type="standard_int" /music src="example_music.mp3" volume=(volume_1) play=(true)
```

通常
```
/variable name=(volume_1) value=(100) type="standard_int"
/music src="example_music.mp3" volume=(volume_1) play=(true)
```

## 型の種類

型は現時点では、大まかに言うと、文字列と数値があります。
具体的に、

1. standard_int
2. decimal_int
3. standard_string
4. vector_string
5. vector_int
6. key_string_int
7. key_int_string
8. key_string_string
9. key_int_int

です。


### ＿＿＿数値型＿＿＿

### standard_int
前置詞 stdint^
standard_intは、-2,147,483,648 から、 2,147,483,647 まで又は、
unsignedを使うと、0 から、 4,294,967,295まで扱えます。

### decimal_int
前置詞 decint\
decimal_intは、 -9,007,199,254,740,991 から、 9,007,199,254,740,991 の15桁まで扱えます。
IEEE 754規格を利用しているため、unsignedを扱うことはできません。

### ＿＿＿文字列型＿＿＿

### standard_string
前置詞 std_str
standard_stringは、メモリが許す限り理論上無限の桁数が入ります。

### ＿＿＿1次元配列＿＿＿

### vector_string
前置詞 vec_str
standard_string型を可変長配列として入れることができます。

### vector_int
前置詞 vec_int
standard_int型を可変長配列として入れることができます。

### ＿＿＿１次元連想配列＿＿＿

### key_string_int
前置詞 key_si
standard_stringはキーとして、standard_intは値として入れることができます。

### key_int_string
前置詞 key_is
standard_intはキーとして、standard_stringは値として入れることができます。

### key_string_string
前置詞 key_s
standard_stringはキーとして、standard_intは値として入れることができます。

### key_int_int
前置詞 key_i
standard_intはキーとして、standard_intは値として入れることができます。

### つまり、まとめると
文字列と、数値と、配列と、連想配列が扱えることを覚えておいてください。

## 実用例

ここに、どのようにして書くのか手本となるコードを書いておきます。

### ( 1 + 1 = 2 ) であるなら、音楽の再生を開始する
```
struct name=(play_samplemusic_mp3) body={
    music src="sample_music.mp3" play=(true) volume=(100)
		}

struct name=(ifroot1) body={
		if expression=(1 + 1 = 2) execute=(play_samplemusic_mp3)
		}


struct execute=(ifroot1)
```

### (「帰る」の方を選択した) であるなら、好感度を-100にする

```
execute name=(l_down_100) body={
		variable name=(l_player) value-=(100)
		
execute name=(l_up_100) body={
		variable name=(l_player) value+=(100)

execute name=(ifroot1) body={
		select char="xalpha" title="ついていくか？" argument="行く" argument2="帰る"
		if expression=(return_value == "帰る") execute=(l_down_100) not_execut=(l_up_100)
```
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTM1MzQzNDc1MF19
-->