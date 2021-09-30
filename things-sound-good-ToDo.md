「今すぐ実装できそうという感じでもないが，将来的にできるとよさそうなアイデア・機能」

## conceptのargs_typeのプレビュー表示

### what

args_type の内容を raw 文字列で表示せずに，いい感じにレンダリングする。（パワポの数式的な感じ）

![image of args_type preview](./img/args_type_preview_image.png)

### why

descriptionが同じ（あるいは似ている）で、args_typeのみが異なる場合などに、conceptの見分けが直観的につく。

## 添え字とargs_typeのcheck

### what

args_typeで添え字があることになっているのに、数式についていないような場合に警告を発する。
（しかし、実際に数式に添え字がついていてもargsとは限らないことがあるので、逆のチェックは難しい（でも、warning的なのはしつこくない範囲でだしてもいいかも？））

### why

あると簡単なミスを減らせる
