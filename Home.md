# これは何か？
日頃使っているbacklogのUIのユーザビリティが著しく低いため、ハックして使いやすくすることにしました。

# 具体的に何をしたか。
具体的にしたことをおおまかに以下に記述する。

## backlogの機能を削った
Backlogには機能が多すぎる。そのため画面上の情報量が多くなりすぎている。  
もちろん機能が多いのはいいことだ。だけども、高頻度で使われる機能と、底頻度で使われる機能とが同列で並べられている。  
なので、ほとんど使わないと思われる機能を使えないように削りました。  
そのため画面によっては、ほとんど違う画面になっています。  
  
使う機能が消されていて困った場合、[Issue](https://github.com/takuhito-h/backlog-style-fix/issues)に要望を上げてください。

## 文字を大きくした
Backlogの文字は全体的に小さすぎる。なぜあんなに小さいのか。読みづらい。  
たぶん１画面により多くの情報量、機能を詰め込みたいから小さくしているんだろうけど、あんなに詰め込んだら人間の頭では処理できない。  
なので、本文はスタンダードなサイズにしました。その他の見出しなどは極端に大きくしました。 

## wikiを見やすくした
wikiが見づらすぎて、情報を伝達する手段として成り立っていない。  
wikiは情報を伝達するものなのに、デザインが情報を伝えるものとして作られていない。狂気の沙汰だ。  
なので、[githubのスタイル](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)を参考にして調整しました。   
良いものはパクれ。それが短期的にパフォーマンスを出す最善の方法だと思う。  
話ずれるけど、githubのtableがスクロールできるのいいね。

# どう使えばいいか？
1. chrome extensionの[stylish](https://chrome.google.com/webstore/detail/stylish/fjnbnpbmkenffdnngjfgmeleoegfcffe?hl=ja&gl=JP)をインストールしてください。
2. backlogのサイトに行き、backlog用のスタイルを作ってください。 
3. そのスタイルに以下のcssを追加してください。
```css
@import url("https://takuhito-h.github.io/backlog-style-fix/dist/backlog.css");
```