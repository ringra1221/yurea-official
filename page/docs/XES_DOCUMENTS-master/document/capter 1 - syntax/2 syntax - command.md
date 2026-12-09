# すべてのコマンドとその引数

## 引数

### 利用可能引数
＿＿＿区別系＿＿＿
id (int) 例 id=(2)
name (識別) 例 name=(struct_example)
type (識別) 例 type=(int)
＿＿＿引数系＿＿＿
body (中身) 例 body={variable name=(variable_example)}
argument, argument2, argument{3 ~ 9までの数字} (auto)例 argument=(2)
＿＿＿戻り値系＿＿＿
return_value, return_valuke2, return_value{3 ~ 9までの数字} (auto) 例 variable name=(variable_example) value=(return_value)
＿＿＿内容変更と代入可能な付属引数系＿＿＿
value, value2, value{3 ~ 9までの数字} (auto) 例 variable name=(variable_example) valkue=(100)
＿＿＿汎用系＿＿＿
body, body2, body{3 ~ 9までの数字} 例 (内容) struct name=(struct_example) body={variable name=(variable_example) value=(100)}
contents 
＿＿＿式と記号＿＿＿
expression (式) 例 if expression=(a + b = 5) execute=(struct_example) not_exexut=(struct_example2)
execute (識別) 例 if expression=(a + b = 5) execute=(struct_example)
not_execut (識別) 例 if expression=(a + b = 5) not_execut=(struct_example)

## 記号
### 算術演算子 
```
"+" 加算
"-" 減算
"/" 除算
"*" 乗算
"%" 剰余
"**" 累乗
```
### 比較演算子
```
"==" 等価
"!=" 不等
"===" 厳密等価
"!==" 厳密不等
"<" 未満
">" 超過
"<=" 以上
">=" 以下
```

## すべてのコマンド
###   基本と構文制御
＿＿＿struct＿＿＿
例 struct name=(struct_example) body={variable name=(variable?example) value=(4) type=(standard_int)}
＿＿＿variable＿＿＿
例 variable name=(variable_example) value=(5) type=(standard_int)
＿＿＿if＿＿＿
if expression=(1 + 1 = 2) execute=(struct_example)
＿＿＿for＿＿＿
＿＿＿wait＿＿＿
＿＿＿effect＿＿＿
＿＿＿while＿＿＿
### システム権限UI
＿＿＿sysui_label＿＿＿
例 sysui_label name=(label_example) contents="hello world"
システム権限でラベルを表示させる。
＿＿＿sysui_image＿＿＿
例 sysui_image src=(image_example.jpg) x=(0) y=(0)
システム権限で画像を表示させる。
＿＿＿sysui_text＿＿＿
例 sysui_text name=(text_example) contents="hello world"
システム権限でテキストを表示させる。
＿＿＿sysui_button＿＿＿
sysui_button name=(button_example) contents=(hello world)
システム権限でボタンを表示させる。
＿＿＿sysui_input＿＿＿
sysui_input name=(input_example) contents=(hello world)
システム権限でテキストボックスを表示させ、入力を読み取る。
＿＿＿sysui_slider＿＿＿
sysui_slider

＿＿＿sysui_scroll＿＿＿

＿＿＿sysui_scrollbar＿＿＿

＿＿＿sysui_dropdown＿＿＿


＿＿＿＿＿＿
＿＿＿＿＿＿









<!--stackedit_data:
eyJoaXN0b3J5IjpbLTE4NjMwNTkyOTUsLTE0MTQ1NDk2MjgsMT
U1ODYzMTU2OSwxNTc4NjM1NjIsMTEzNjI0MDQ4LC0xOTg2OTc2
NzY0XX0=
-->