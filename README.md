# BuildPinReceipt

[配布ZIPをダウンロード](./BuildPinReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 比較・検証（配布ZIP内: `verification/README.md`）

**Python パッケージの公開版ピンが変わらなくても、私設の配布候補から別ローカルビルドが選ばれる問題を確認する無料オフラインCLI。**

たとえば配布庫に 1.2+cpu と 1.2+gpu がある場合、PEP 440 の ==1.2 は両方とも許容します。ローカル版の並び順によって後者が優先されることがあり、公開版の番号が変わらなくてもビルドが変わります。==1.2+cpu に限定しても、同じ版表記の成果物が別バイト列に差し替われば、指定版だけでは固定できません。

BuildPinReceipt は改訂前後の明示的な候補集合とバージョン条件を比較し、個別条項の一致、最高順位候補（同順位はすべて）、想定ローカルラベルとの違い、SHA-256 の差を記録します。本体がパッケージをインストールしたり配布庫に接続したりすることはありません。

## 試す

Python 3.10+ 標準ライブラリのみ（3.12.16、3.13.5で実測）。Windowsは python3 を py -3 に置換。インストール・認証・ネット接続不要です。

~~~sh
# 架空のローカルビルド候補。終了1はレビューが必要という意味
python3 build_pin_receipt.py examples/public-pin.json --gate --out receipt.json
python3 build_pin_receipt.py examples/same-version.json --gate
python3 build_pin_receipt.py examples/equivalent.json --gate
python3 build_pin_receipt.py examples/range.json --gate
# CPUビルド明示ピンに無関係な候補が追加された例。終了0
python3 build_pin_receipt.py examples/clean.json --gate
~~~

監査完了0。--gate では適合候補・最高順位候補・選択状態の変更、改訂後の候補欠落／同順位、または許容外ラベルの適合候補が1件でもあれば1。最高順位でなくても許容外候補が適合していれば保留する厳しめの判定です。仕様・I/Oエラー2。--out は新規JSON、なければ標準出力、既存ファイルは上書きしません。書き込み失敗で新規部分ファイルが残ることがあります。

## 契約

~~~json
{
  "version":1,
  "before":[
    {"id":"cpu","version":"1.2+cpu","sha256":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"}
  ],
  "after":[
    {"id":"cpu","version":"1.2+cpu","sha256":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"},
    {"id":"gpu","version":"1.2+gpu","sha256":"bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"}
  ],
  "queries":[
    {"id":"public","before":"==1.2","after":"==1.2","allowed_local":["cpu"]},
    {"id":"pinned","before":"==1.2+cpu","after":"==1.2+cpu","allowed_local":["cpu"]}
  ]
}
~~~

SHA-256 は説明用の架空値です。前後候補の id は明示的に同じ成果物識別子を使い、sha256 は候補の内容ハッシュを入力します。候補の存在・適格性・ハッシュの真実性は入力者が確認する前提です。自身でwheelを開いたりハッシュを計算したりはしません。

allowed_local は照会ごとに明示し、null はローカルラベルなし（上流版）を許容する意味。配列中のラベルはバージョンと同様に正規化。許容ラベルは監査上の意図であり、PEP 440 条件への暗黙追加ではありません。許容外候補も実際に条件を満たすなら、候補集合・最高順位計算に含めます。

- 1〜4個の数字成分（各1〜6桁）の最終リリース、任意の +local（1〜5成分、ASCII英数字各24文字以下、区切り . / - / _）。大小文字、数字成分の先頭ゼロ、区切りをPEP 440の限定範囲で正規化。公開版比較は末尾ゼロ補完、ローカルなし＜ローカル付き、数値成分は英字混在成分より上位、共通接頭辞の後は長い方が上位。
- ==、!=（公開版／ローカル版、公開版接頭辞 .*）、>=、<=、>、<（公開版のみ）、~=（公開版2成分以上）、コンマ論理積の最大8条項。空条件は全候補。任意等価 ===、pre/dev/post、epoch、マーカー、依存URL、依存関係は対象外。
- 前後各0〜128候補、1〜32照会、条件1,024文字以下、許容ラベル1〜12個、UTF-8 JSON 256 KiB以下。候補・照会IDは英字始まりの英数字、_、-、48文字以下。重複ID、重複JSONキー、許容ラベル正規化重複、同一SHAによる異なる意味版の主張、不明フィールドを拒否。

## 結果

rows は各候補の原表記・正規版・公開版比較キー・ローカルラベル・SHA・条項別結果とポリシー適合。accepted_ids はPEP条件適合候補。top は最高の正規化バージョンに同順位のすべての候補です。missing/unique/tie を区別。同じSHAの同順位も記録し、どのファイルを実際に選ぶかは決めません。

public_variant_groups は同じ公開版に複数のローカルラベルが適合したグループです。disallowed_accepted_ids と disallowed_top_ids は意図外ラベル。accepted_changed / top_changed は適合候補・選択候補のID、原版表記、SHAの差。same_public_local_change は両側で最高順位が一意、同公開版なのに正規化ローカルラベルが違う場合。same_version_digest_change は両側で最高順位が一意、意味版が同じでもSHAが違う場合です。条件表記のみ変わり候補に差がない場合は、単独でゲートを失敗させません。

## 限界

同一の架空パッケージ・明示した適格成果物集合に限定。一般的なpipリゾルバー、依存解決、環境マーカー、wheel互換タグ、Requires-Python、yanked版、優先リンク、index設定、キャッシュ、インストール済み版、同順位の実選択、ローカルラベルの業務上の意味は対象外です。ハッシュは申告値であり、真正性や安全性の証明ではありません。実配布庫・顧客・認証情報・個人情報を使わず合成データで試してください。MITライセンス。

## 再現

~~~sh
python3 tests/oracle.py
python3 tests/guards.py
python3 tests/pip_consumer.py
~~~

oracle.py は既存の packaging が必要（26.4 / 25.0で実測）。pip_consumer.py は既存pipとpackagingが必要（pip26.3、主Pythonのみ）。自己作成した内容のない合成wheelだけを一時フォルダーで --dry-run --no-index --no-deps --only-binary=:all: で解決し、実インストール・取得・実パッケージ実行は行いません。本体はどちらも不要。新規作業コピーで examples を退避して python3 tests/fixtures.py で合成例再生成できます。詳細な検証結果は verification/ に同梱。
