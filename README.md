# grand-library-ndl-9

Public-domain Japanese works (published up to 1930) formatted for the VRChat world "Grand Library" (大図書館) (Shard repository 9 of 10).

## Source and Disclaimer
- 国立国会図書館の次世代デジタルライブラリーで公開されている著作権保護期間満了の資料の全文テキストをもとにしています。
- 国立国会図書館が大図書館の運営に関わっているわけではありません。
- 本文は機械で読み取ったものであり、読み取りの誤りを含みます。AI による本文の書き直しや誤りの修正は行っていません。
- 差別的な表現や、残酷な描写、性的な描写を含む作品があります。
- This repository contains 3,987 works in 400 bundles (`b3796`–`b4195`, part of 44,344 works total across repositories 1–10).

## Format
- `books/ndl1/b<NNNN>.bin` — `GLB1` vertical-text bundles (15x30 grid, up to 10 works per bundle).
- Each book's final page includes the source URL (`https://lab.ndl.go.jp/dl/book/<PID>`), public-domain notice, formatting notice, and deterministic character substitution summary.

## 束 b1096 から先の本
- 整形は、決まった手順のプログラムだけです: 表紙・見返しなどにある図書館の請求記号・バーコード・受け入れの印などの、決まった形に当たる行を外す／表示できない字を決まった表で置き換える／詩と戯曲は行の分け方を保つ。変えたことは、本ごとに最後のページに書いています。
- 機械で測った読み取りの質が低めの本（大図書館の目安で C）も含みます。その本には、最初と最後のページに断り書きがあります。
