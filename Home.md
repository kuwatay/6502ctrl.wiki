## Welcome to the 6502ctrl wiki!

6502ctrlは[z80ctrl](https://github.com/jblang/z80ctrl)の6502版です。

<img src="https://github.com/kuwatay/6502ctrl/raw/main/hardware/6502ctrl-mega.jpg" alt="6502ctrl-mega" width="500"/>

## 特徴
次の特徴があります。
* W65C02をフルスピードで動かすことができます。

  AVRのハードウェアタイマでクロックを生成します。6502ctrl-megaのハードウェアでは、8MHzまで対応
* AVRにより6502のバスの状態をモニタしながら実行できます。(ロジックアナライザ）

  この場合には、AVRがソフトウェアでクロックを生成します。上記より遅くなります。

* [Western Design Center(WDC)](https://www.westerndesigncenter.com/)の[W65C02](https://www.westerndesigncenter.com/wdc/w65c02s-chip.php)のみで動作します。

  WAI命令でI/Oを行う設計のためです。

* 6502の逆アセンブラを内蔵しています。

  * メモリ上のプログラムを逆アセンブルできます。
  * バスをモニタしながらの実行時に、実行中の命令を表示できます。

* AVRから、SDカードからのメモリへのロードやセーブを行えます。

  Intel Hex形式、バイナリ形式のロード、セーブができます。(z80ctrlの機能そのままです）

* W65C02のWAI命令を使って、入出力を行います。

  * 現在はコンソールの入出力のみをサポートしています。
  * 詳しくは[こちら](https://github.com/kuwatay/6502ctrl/wiki/DMA-I-O-request)をご覧ください。


## 6502ctrl-megaの特徴

* Arduino Megaのシールドなのでお手軽に作成できます。
  
* I/Oは全くないフルRAM構成です。
  * Mega のピンが余っていますので、ここにI/Oを拡張するのが良いと思います。
  * 例えば、SPI/I2Cなどで周辺をつけて、DMAで出力する構成とかもできると思います。

* 128KBのRAMを使っていますので、バンク切り替えもできます
  * 回路的に何の工夫もないので、64KB全部のメモリが全て切り替わります。
  * CPUをリセットして良いなら、２つのプログラムを切り替えて使用できそうですが、使い道の模索中です。

