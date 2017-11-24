# DX妖怪ウォッチ

[DX妖怪ウォッチ](http://yw.b-boys.jp/member/products/watch/)のToyHack接続・利用情報です。

## 必要なもの

* ブレッドボード
* 8chソースタイプDMOSトランジスタアレイ [TBD62783APG](http://toshiba.semicon-storage.com/jp/product/linear/transistor-array/detail.TBD62783APG.html)
* ジャンパワイヤー
    * オス - メス（Raspberry Pi～ブレッドボード間接続）×5本
    * オス - オス（ブレッドボード内接続）×1本

※好みに応じてヘッダピンもご用意ください

## 配線

*零式の場合はSW[番号]をS[番号]と読み替えてください。*

![](http://yasuenag.github.io/images/yokai-watch/dx/yokai-watch-dx.png)

### Raspberry Piとの接続

| ピン番号 | GPIO # | 接続先                        |
|:-------:|:------:|:-----------------------------:|
|      11 |    17  | TBD62783APGのI1               |
|      12 |    18  | TBD62783APGのI2               |
|      14 |   GND  | 妖怪ウォッチ、TBD62783APGのGND |
|      15 |   22   | TBD62783APGのI3               |
|      16 |   23   | TBD62783APGのI4               |

### 妖怪ウォッチとTBD62783APGの接続

| ピン | 接続先  |
|:----:|:------:|
|   O1 | SW6 -  |
|   O2 | SW5 -  |
|   O3 | SW4 -  |
|   O4 | SW3 -  |
|  Vcc | BATT + |

## 妖怪ウォッチのスイッチ配置

妖怪ウォッチのメダル認識用スイッチは、スイッチ部（黒色の部分）上にしたとき、下が+で上がGND側になります。このGND側にTBD62783APGを接続してRaspberry Piからの3.3V出力を利用してスイッチングします。

![](http://yasuenag.github.io/images/yokai-watch/dx/yokai-watch-sw.png)

## yokai-watch_ctl

妖怪ウォッチをコマンドラインで制御するためには、 `yokai-watch_ctl` コマンドを使用します。零式の場合は `yokai-watch-zero_ctl` です。どちらもそれぞれの妖怪ウォッチを制御するための対話型コンソールアプリケーションで、コマンドは同じです。違うのは受け付けるメダルIDがそれぞれのものに特化しているところだけです。

### コマンドリファレンス

| コマンド          | 概要                         |
|:----------------:|:----------------------------:|
| help             | ヘルプメッセージの表示         |
| list             | 妖怪メダルリストの表示         |
| insert <メダルID> | <ID>で指定した妖怪メダルの挿入 |
| eject            | 妖怪メダルの取り外し           |
| exit             | 終了                         |

## 妖怪メダルビットパターン

妖怪メダルの表側（シール側）から見て左上をMSB、右下をLSBとしたビットで表現します。定義については `src/yokai-watch/yokai-medal.h` の `medal_list` をご覧ください。
なお、本リスト・ビットパターン作成には [妖怪ウォッチ情報局](http://yokai.kaathemachine.com/2014/05/dx妖怪ウォッチ用メダルの音声解析対応表/) を参考にさせていただきました。

## libyokai-watch.so

妖怪ウォッチの実際のGPIO制御は `libyokai-watch.so` で行っています。 このライブラリを使用することで `yokai-watch_ctl` 以外のプログラムを自作し、そこから妖怪ウォッチを制御することが可能です。

### GPIOピンアサインの変更方法

妖怪ウォッチ（実際にはTBD62783APG）との接続に用いるGPIOポートの変更を行うためには `src/yokai-watch/dx/lib/libyokai-watch.c` のマクロ定義を変更する必要があります。

| マクロ    | Wiring Pi # | GPIO # | スイッチ |
|:--------:|:-----------:|:------:|:--------:|
| GPIO_SW6 |           0 |     17 |      SW6 |
| GPIO_SW5 |           1 |     18 |      SW5 |
| GPIO_SW4 |           3 |     22 |      SW4 |
| GPIO_SW3 |           4 |     23 |      SW3 |

