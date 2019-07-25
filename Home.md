マークダウンのファイル.mdをbuild.shと同じディレクトリにおいて、
build.shを実行すると同じ名前のhtmlファイルを生成します。
github-markdown.cssファイルと生成されたhtmlファイルをセットで使ってください。
```
md2html
├── build.sh                    : 実行ファイルです。
├── create                      : html生成に使用します。
│   ├── config.toml
│   ├── hugo.exe                : htmlファイルを生成するhugoの実行ファイルです。
│   │                             windows用のを入れています。他のOSで使用する場合同じようにおいてください。
│   │                             もちろんhugoにパスが通っていれば
│   └── themes                  : htmlファイルに適応されるテーマを入れています
└── github-markdown.css
```
hugoと編集したgithub-markdown.cssを使用しています。
私の作業分はbuild.shとフォルダ構成、github-markdown.cssに加えたわずかな編集です。