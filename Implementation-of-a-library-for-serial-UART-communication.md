# Implementation of a library for serial UART communication

## `putc`
`putc` によって、1文字を送ることができた。ただし、連続して送るのは、tiny2313にて、システムクロック 8MHz、baud rate 9600 bps ではbitがずれて異なる文字が表示されるなど、不安定になりがち。システムクロック 1MHz (fuse の 8 分周を有効にする) にして 1200 bps にすれば誤り率は 10 回に 1回程度になった。ただし要改善。

## `puts`
`puts` に限らず `putc` を使うときでも、文字列リテラルを定義してそれを参照してシリアル送信しようとすると失敗する。88P, 2313 にて再現する。オシロスコープで見る限り、何も出力されていないようだ。AVR の flash を read して、Intel HEX 形式で取り出し、objcopy で elf32-avr に変換し objdump でディスアセンブルすると、文字列自体は flash に格納されているところまでわかった。

```sh
# First, readout `Document.hex` from avr using Atmel Studio Device Programming.
$ avr-objcopy --input-target=ihex --output-target=elf32-avr DOcument.hex Document.elf
$ avr-objdump -D Document.elf
```

したがって、リンカスクリプトに問題はなさそう。

さらなるデバッグのためにはメモリを見ながらステップ実行する必要がありそうである。AVRをオンチップデバッグするには、JTAGを使う方法とdebugWireを使う方法がある [[1]](#debugby_jtag_and_debugwire)。debugWire を使うと、他に必要なものがなさそう。もしくは、デバッガを使わずに、`putc` のみで printf デバッグのようなことができるかもしれない。

### その他

`avr-objcopy` に `--outpt-target=elf32-avr` をつけることで、AVR用として解釈される。 `avr-objcopy` でサポートされている object format は、

```sh
$ avr-objcopy --info
```

で確認できる。 `avr-readelf -h` で elf のヘッダを確認することで、AVR用になっているか (objdump で disassemble できるか) をチェックできる。

# Reference
- <a name="debugby_jtag_and_debugwire">1. </a>http://easylabo.com/2015/02/atmel/6854/
- 2. http://luniks.net/avr-debug.jsp
- 3. https://github.com/dcwbrown/dwire-debug
- 4. https://ja.aliexpress.com/item/32647598702.html?spm=a2g0o.productlist.0.0.152b6089zLZFNm&algo_pvid=3c831ecc-3f09-4620-94a8-310aa9172b2c&algo_exp_id=3c831ecc-3f09-4620-94a8-310aa9172b2c-0&pdp_ext_f=%7B%22sku_id%22%3A%2210000001112312415%22%7D