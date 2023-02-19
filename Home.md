# StellarculatorのWikiへようこそ！
このwikiは、Stellarculatorの仕様書及び設計書となっています。

# 主なページ
 - [プログラムの全体構成](https://github.com/starkoka/Stellarculator/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%81%AE%E5%85%A8%E4%BD%93%E6%A7%8B%E6%88%90)

 - [Raspberry Piとの入出力](https://github.com/starkoka/Stellarculator/wiki/Raspberry-Pi%E3%81%A8%E3%81%AE%E5%85%A5%E5%87%BA%E5%8A%9B)

# このプログラムの使い方
このプログラムは、2bit全加減算機をRaspberry Piに接続して、それを用いて計算させるプログラムです。
詳しい使い方は[README](https://github.com/starkoka/Stellarculator/blob/main/README.md)や、wikiの各ページを確認してください。

# 開発者向けメモ
- main.py6行目で宣言されているCHANGE_EI変数を0にすると開発用の内蔵モードになり、加減算機に接続しなくてもほぼすべての機能を使えるようになります。

# ライセンス
MIT License

Copyright (c) 2023 kokastar

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.