# Raspberry Piとの入出力
## ピンの割り当て
AB ± CD = XYZ(S=0の時+)の計算をさせる全加算器があるとき、それぞれの記号には標準で以下のピンが割り当てられています。

| 記号  | GPIOポート | ピン番号 |
|-----|---------|------| 
| A   | 15      | 10   | 
| B   | 7       | 26   | 
| C   | 20      | 38   | 
| D   | 21      | 40   | 
| X   | 26      | 37   | 
| Y   | 22      | 15   | 
| Z   | 5       | 29   | 
| S   | 4       | 7    | 

この割り当ては、[main.py](https://github.com/starkoka/Stellarculator/blob/main/main.py)の9行目～17行目のLEDの引数を対応するGPIOポート番号に変えることで変更可能です。例えば、AとBのピンを入れ替えたかったら、

```
    PI_INPUT_A = LED(7)
    PI_INPUT_B = LED(15)
    PI_INPUT_C = LED(20)
    PI_INPUT_D = LED(21)
    PI_INPUT_S = LED(4) 

    PI_OUTPUT_X = Button(26)
    PI_OUTPUT_Y = Button(22)
    PI_OUTPUT_Z = Button(5)
```
とすれば入れ替わります。

## 信号の入力と受信
先ほどの記号のABCDSは、Raspberry Pi側がON/OFFを切り替えるとその状態を加減算機に入力するものになります。そのため、対応するポートとGNDを繋いだ回路に電気が流れたら、加減算機にも入力されるように回路を設計してください。Raspberry Pi側では、1を入力したいときにLEDを点灯させるのと同じ仕組みで回路に3V電流を流します。

僕が作成した回路では以下のようにフォトトランジスタを使って電流を制御していますが、リレーなどでも制御が可能です。
![image](https://user-images.githubusercontent.com/103174676/219978644-6b6b2026-1b3b-42a7-bd07-4391620f3825.png)

また、XYZは加減算機側がON/OFFを切り替えるとその状態をRaspberry Piに入力するものになります。そのため、加減算機が電流を流したら、対応するポートとGNDを繋いだ回路に電流が流れるように回路を設計してください。Raspberry Pi側では、対応するポートからGNDを繋ぐ回路に電流が流れると、ボタンを押したときと同じ仕組みで回路に電流が流れたことを検知します。

僕が作成した回路では以下のようにフォトトランジスタを使って電流を制御していますが、こちらもリレーなどでも制御が可能です。

![image](https://user-images.githubusercontent.com/103174676/219978878-ed3cd8ed-2ebf-4bfc-950a-0214b6dc7a23.png)

Raspberry Pi 3BのGPIOポートの出力は最大3Vなので、それよりも少し低い電圧でも正常に動作するような部品を選んで作成してください。

