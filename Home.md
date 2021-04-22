* Action cable
websockets


1. rails g scaffold Chat  message:string
2. rails db:migrate
3. 



## command
`ls |  grep -v -E 'sample01.tsv' | xargs rm -rf`
* lsでカレントディレクトリ内のファイル・ディレクトリを取得しパイプでgrepに渡す
* -E で正規表現を使い、厳格に文字列を指定し、-v でその文字列以外のファイル・ディレクトリを抽出しパイプでxargsに渡す
* 受け取ったgrepの結果をrm -rf の引数に渡して、それらのファイルを削除する

`rails db:drop`
`rails destroy controller <name>`
`rails destroy model <name>`