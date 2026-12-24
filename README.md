# LiteralLedger｜品番を文字どおり集計する

[配布ZIPをダウンロード](./LiteralLedger-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


品番 KIT* の数量は12。別の入荷 KIT-A が+7、取消 KIT-B が-7。SUMIFの合計値も12ですが、本来対象外の2行が混ざって相殺されています。この種の数式を、品番の大文字・小文字と記号まで区別する完全一致へ直します。

合成例の説明図（配布ZIP内: `examples/explainer.ja.pdf`） ｜ 日文の確認画面（配布ZIP内: `examples/review/review.ja.html`） ｜ 実際にCalcで再計算した照合表（配布ZIP内: `examples/calc-probe.xlsx`） ｜ English（配布ZIP内: `README.en.md`）

## 試す
ZIPを全展開してください。確認画面と同梱の表計算ファイルはそのまま開けます。自分の台帳を調べる場合は Python 3.10以上、openpyxl / lxml が必要です。必要なら初回のみ python -m pip install -r requirements.txt で導入します。

~~~sh
python literalledger.py examples/movements.xlsx my-review --data Movements --summary Totals --codes A2:A16 --amounts B2:B16 --queries A2:A9 --sums B2:B9
~~~

my-reviewはまだないフォルダ名。dataは明細シート、summaryは集計シート。codes/amountsは明細の品番・数量列、queries/sumsは集計側の品番・SUMIF列です。範囲が同じ件数・行番号で揃っていることを確認してください。

- review.ja.html：旧式の想定合計、完全一致合計、余分な行と不足の行。合計が同じでも照合対象の違うケースを表示。旧式の想定結果はASCIIのワイルドカードモデルによるもの
- probe.xlsx：Checkシートで実際の旧式・新式の合計と不一致数を比較し、Rowsシートで各元行が対象かどうかを1または0で実証。必ず開いて再計算する（同梱calc-probe.xlsxは見本の実測結果入り）
- patched.xlsx：選択したSUMIFだけをSUMPRODUCTとEXACTで置き換えた新しい台帳。開いて再計算し、上の確認と一致するか点検。元ファイルは変更しない
- audit.json：元の数式、新しい数式、対象行、明細などの記録

## 利用条件
文字どおりの品番照合（大文字・小文字も区別）が本当に意図した仕様であることを確認して使ってください。パターン検索が目的のSUMIFには使用しないでください。

品番は英字から始まるASCII（英数字と _ . * ? ~ / -）40文字まで、数量は±1,000,000の整数。別々の可視・非保護シート、指定した2組の縦範囲（元明細最大500行、照会最大100行、全組合せ20,000件以下）が対象。単純な3引数SUMIFを想定し、指定範囲以外を参照したり別の計算を混ぜたりした数式は拒否します。12 MBまでの通常のTransitional XLSX。署名、マクロ、外部リンク、埋込みオブジェクト、共有・配列数式、calcChainは対象外。

モデルは旧SUMIFの大文字小文字を区別しない照合と * ? ~ の文書化された解釈を表します。曖昧なチルダ（例 MIX~）の旧式判定は出さず実ファイルで再計算。新式ではその記号も文字どおりです。非表示行・絞り込み状態に関わらず指定範囲の全行を対象に、元のSUMIFと同じ数量列を合計します。新規ファイルは自動・完全再計算設定で保存されるため、他の数式の再計算結果も変わり得ます。実際の使用前に確認してください。帳票全体の正しさを保証するものではありません。

合成台帳でCalcの実演算確認済み。Microsoft Excel実機、実務利用は未検証。 検証（配布ZIP内: `docs/evidence.md`） ｜ [MIT](LICENSE)
