Device Tree Source（.dts） — 組み込み向け（Linux）
意味：Linuxカーネルなどで使う「デバイスツリー」をテキストで表す記述言語（構造化データ形式）。ハードウェア構成（デバイスのツリー構造、各種プロパティ）を記述します。
使いどころ：ARMなどの組み込みボードでブート時にハードウェア情報をカーネルに渡すとき。コンパイルしてバイナリ（.dtb）にする。
例（簡単）：
Code
/dts-v1/;
/ {
    model = "MyBoard";
    leds {
        compatible = "gpio-leds";
        led0 {
            gpios = <&gpio1 5 1>;
            label = "status";
        };
    };
};