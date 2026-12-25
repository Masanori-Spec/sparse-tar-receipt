# SparseTarReceipt | TAR疎ファイル配置の引継ぎ監査

[配布ZIPをダウンロード](./SparseTarReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**論理データとSHA-256は同じなのに、バックアップの疎ファイルの穴が格納ゼロに変わり、無圧縮TARや復元後の容量が増える。** GNU PAX sparse 1.0 と通常 USTAR の限定した比較・再梱包を行う無料オフライン CLI です。

論理内容をゼロ埋めしてバイト単位で照合し、TAR が宣言したデータ範囲と穴・マップ格納量・アーカイブ内範囲を分けて比較。選択メンバーの旧新論理内容が完全一致するときだけ、旧の dense/sparse 形式と宣言データ範囲を候補に戻します。候補のファイルメタデータと非選択メンバーの生TARバイトは維持します。

## 試す

ZIP を展開し SparseTarReceipt フォルダで実行。Python 3.10 以降、標準ライブラリのみ（3.12.16、3.13.5で確認）。

~~~sh
python sparse_tar_receipt.py examples/dense_repack/old.tar examples/dense_repack/candidate.tar examples/dense_repack/selection.json
python sparse_tar_receipt.py examples/dense_repack/old.tar examples/dense_repack/candidate.tar examples/dense_repack/selection.json --output repaired.tar
python sparse_tar_receipt.py examples/all_or_nothing/old.tar examples/all_or_nothing/candidate.tar examples/all_or_nothing/selection.json
~~~

Windows は py -3、macOS/Linux は python3 でも可。出力指定なしは監査のみ、--output は未存在の新規TARファイル名。正常適格は0、入力/出力拒否は2、選択保留は報告出力後に3。出力は同一ディレクトリ内の一時ファイル完成後、ハードリンクで新規名を作るため既存ファイルを上書きしません（ハードリンク対応ファイルシステムが必要）。アーカイブを展開したり実ファイルを上書きしたりする機能ではありません。

## 合成例

dense_repack では旧の論理4,096 B に対し宣言データ1,024 B、穴3,072 B。新版は全4,096 Bを格納していて、論理SHA-256は同じ。選択したファイルは旧の疎配置へ戻り、候補側のmode/uid/gid/mtime等メタデータは維持。出力はPAXマップ・ヘッダ・パディングの費用も含むので、格納データ差と実アーカイブサイズ差は別々に報告します。

- different_sparse_coverage：疎形式同士でも穴・格納範囲が異なる
- restore_dense：旧denseを選択復元する例。容量が増える可能性があるため比較報告で確認
- all_holes / partial_final_region / zero_length：全穴、末尾の非512 Bデータ、空ファイル
- adjacent_map_normalized / encoding_only / multi_block_map：隣接範囲の正規化、同じ範囲で形式差、複数ブロックに及ぶマップ
- mixed_unselected / nested_path / metadata_candidate_wins / already_same：非選択保護、限定相対パス、候補メタデータ維持、無変更
- changed_payload / missing_candidate / missing_old / all_or_nothing：保留で部分出力なし

17例に旧新TAR、選択JSON、実CLI報告、適格時の再梱包TARを収録。全て架空のバイナリです。

## 入力

非圧縮のPOSIX USTARヘッダ付き通常ファイル、またはローカルPAX GNU sparse 1.0。選択JSONは論理メンバー名を指定します。物理ヘッダ名（GNUSparseFile...）ではありません。選択は明示、空リスト不可。

~~~json
{"version":1,"selected":["demo.bin"]}
~~~

同じ論理名を照合し、内容は実バイト比較（ハッシュだけに依存しない）。選択メンバーが旧新に存在し、論理内容が一致するときのみ再梱包。サイズや内容の変更があり、別の選択メンバーが適格であっても、全選択を保留します。旧denseを復元することも可能で、意図した容量変更か確認してください。

## 報告

rows の before/after:
- kind（dense/sparse_1_0）、logical_size、logical_sha256
- declared_data_ranges（隣接範囲を統合したoffset/size）、declared_data_bytes、declared_hole_bytes
- map_entries（入力のゼロ長終端マーカーを含む）、map_bytes（512 B境界パディング含む）、archive_member_span_bytes（ローカルPAX・ヘッダ・ペイロード・パディング込み）
- metadata_sha256（論理ファイルのlayout以外の主ヘッダ欄と許可PAX時刻属性）

changes は同一論理内容で配置が変わった場合を区別し、同じ論理サイズ同士では hole_to_data_bytes / data_to_hole_bytes を宣言範囲の集合差で算出。論理内容が異なる場合の集合差は「ゼロ領域差」とは限りません。

plan.ready の edits は候補アーカイブの置換バイト範囲・置換長・ハッシュ。旧の疎形式と宣言データ範囲（隣接範囲統合後）を候補と同じデータで再構成します。元PAXマップ文字列や断片の分割、物理合成ヘッダ名の完全一致までは要求しません。候補の論理名・内容・layout以外の主ヘッダメタデータと mtime/atime/ctime PAX 値は維持。非選択メンバー・末尾ゼロ・その他未編集バイトを保存し、結果を再解析して確認します。plan.held は理由のみ、部分TARは出力しません。出力アーカイブの上限超過も保留。

### ディスク割当との違い

TAR上の「穴」はゼロを格納しない宣言範囲。実際のファイルシステムのブロック割当、圧縮後サイズ、クラウド容量請求、転送量は別です。実験ではGNU tar 1.35による合成41ファイルの復元後割当が旧疎版と同じ、dense版より小さいことをLinuxの同一検証FSで観測しました。他のファイルシステム・抽出実装・データの成果を保証しません。

## 対象外・安全性

アーカイブ32 MiB、論理メンバー8 MiB、論理全体32 MiB、最大200メンバー、疎データ範囲最大1,024件、PAX32 KiB。ASCIIの安全な相対名（最大76文字、1成分60文字）、重複名・通常ファイル同士のパス接頭辞衝突は禁止。512 B境界の疎範囲（論理末尾を終える最終データ範囲のみ端数可）、正しく整列したmapとゼロ長終端マーカー（論理末尾までデータがない場合必須）。ローカルPAXはGNU sparse 1.0の4キーワードとmtime/atime/ctimeだけ。USTARオクタル・チェックサム・終端ゼロ・パディングを厳格検査。

gzip/他圧縮、古いGNU sparse 0.x/GNU独自ヘッダ、base-256数値、長い名前/PAX path、USTAR prefix、グローバルPAX、重複名、ハードリンク/シンボリックリンク/ディレクトリ/デバイス、特殊モード、xattr/ACL/その他PAX、アーカイブ連結、壊れたマップや論理パスは拒否。あらゆるtarの完全一般検証器ではありません。アプリはファイルを抽出せず、通信や外部ツール起動不要。疎形式を理解しない抽出器では凝縮データが物理合成名で出る可能性があるため、復元には対応抽出器を用いてください。

English（配布ZIP内: `README.en.md`） | 検証・既存差分（配布ZIP内: `VERIFICATION.md`） | [MIT](LICENSE)
