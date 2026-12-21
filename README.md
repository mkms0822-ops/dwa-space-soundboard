# dwa-space-soundboard

DWA防災情報センターのXスペース配信で使う音声ボードです。スマホのブラウザで開き、ボタンを押すと音が流れます。

## 使い方

- `index.html` を開くだけで動きます。音声はすべてファイルの中に入っているので、ネットにつながっていなくても使えます。
- GitHub Pages を有効にすると、`https://mkms0822-ops.github.io/dwa-space-soundboard/` で開けます。

## できること

- **台本**：「2026年の総ざらえ」のサブのセリフ23本を順番に再生します。「次のセリフ」ボタンで進みます。
- **相槌・リアクション**：「へぇ〜」「なるほど！」など20種類
- **効果音・BGM**：拍手、チャイム、正解・不正解、ドラムロール、ジングル、黙とう用の鐘、休憩BGMなど23種類
- **進行セリフ**：今後のスペースでも使える10本
- **マイ音声**：スマホにある音声ファイルを追加できます（そのブラウザだけに保存）
- 声は F1／F2 の2種類から選べます

## クレジット

- 音声：[Style-Bert-VITS2](https://github.com/litagin02/Style-Bert-VITS2) の [JVNVコーパスモデル](https://huggingface.co/litagin/style_bert_vits2_jvnv)（jvnv-F1-jp／jvnv-F2-jp）で生成した合成音声です。ライセンスは [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ja) です。
- 効果音・BGM：このアプリ用に作ったオリジナルです。
