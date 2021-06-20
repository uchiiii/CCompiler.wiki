### メモ
- 関数の返り値は`rax`にいれる.（つまりregisterで値の受け渡し）一方, ブロック内では値はスタックでやりとり.
- Assemblyの記法は主に2つあり, Intel syntaxとAT&T syntax. 今回はIntel syntaxを用いている.
- registerの名称の違いは, 64-bitなら`r`から始まり, 32-bitなら`e`から始まる. (e.g. `rbp` vs `ebp`)
- calling conventionがあり, [ここ](https://en.wikipedia.org/wiki/X86_calling_conventions)に詳細が記載されている. (e.g. `rsp`を16byteにアラインしないとだめ)