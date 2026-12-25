# FindTraversalReceipt | find の走査・出力条件を守る移行レシート

[配布ZIPをダウンロード](./FindTraversalReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


バックアップや配布ファイル一覧を作る GNU find で、cacheを除外する条件を変更したところ、別階層の同名フォルダまで除外されることがあります。-prune は出力を止める条件ではなく、ディレクトリ配下を走査しない作用です。-depth を指定すると prune による走査停止が効かなくても、-prune の真偽は true のまま。短絡・否定・comma と明示printの有無が組み合わさると、最終真偽と出力が違ったり、同じ経路を複数回出力したりします。

FindTraversalReceipt は、同じ閉じたファイル木の旧レシピ・候補レシピについて、選択した経路・サブツリーの旧挙動を復元し、それ以外の全経路の候補挙動を維持する有限の許可編集を探索します。評価可否・式全体の真偽・出力回数・prune実行回数・先行走査時の停止指示を個別に照合。単純なファイル一覧差分で見えない違いも保護します。削除・実行・ファイル内容読込は行わない、無料オフラインCLIです。

## まず試す

ZIP展開後、FindTraversalReceipt ディレクトリで実行。計画は Python 3.10+ 標準ライブラリだけで動作、実走査の検証には Linux の GNU findutils が必要（実測4.10.0）。

    python findreceipt.py inspect examples/01-prune-gate/old.json examples/01-prune-gate/manifest.json
    python findreceipt.py inspect examples/01-prune-gate/candidate.json examples/01-prune-gate/manifest.json
    python findreceipt.py policy examples/01-prune-gate/old.json examples/01-prune-gate/candidate.json examples/01-prune-gate/manifest.json examples/01-prune-gate/intent.json > policy.json
    python findreceipt.py plan examples/01-prune-gate/old.json examples/01-prune-gate/candidate.json examples/01-prune-gate/manifest.json policy.json > receipt.json
    python findreceipt.py apply examples/01-prune-gate/old.json examples/01-prune-gate/candidate.json examples/01-prune-gate/manifest.json policy.json receipt.json restored.json
    python findreceipt.py undo restored.json receipt.json candidate-back.json

実際の GNU find で確認する場合、同梱の架空ツリーを新規ディレクトリに再構成します（空でない・既存出力は拒否）。

    python tests/materialize.py examples/01-prune-gate/manifest.json demo-tree
    python findreceipt.py scan demo-tree
    python findreceipt.py run restored.json examples/01-prune-gate/manifest.json demo-tree

scan は名前と種類のみ収集、run は manifest と実際の木を前後照合し、実 find のNUL区切り出力、別の計測走査、モデル予測が揃ったときだけ成功。レシートの argv はシェル文字列でなく安全な引数配列です。

## 入力と復元

manifest.json は "." を根とする d（ディレクトリ）/f（通常ファイル）/l（シンボリックリンク）の経路・種類表です。シンボリックリンクは追跡しません。recipe はAST（括弧を明示した式木）で、葉IDは前後で安定させます。例えば:

    {
      "format": "FindTraversalReceipt/recipe-1",
      "depth": false, "mindepth": 0, "maxdepth": null,
      "expr": {"op":"or","args":[
        {"op":"and","args":[
          {"id":"gate","kind":"path","value":"./cache"},
          {"id":"pr","kind":"prune"}]},
        {"op":"and","args":[
          {"id":"typ","kind":"type","value":"f"},
          {"id":"out","kind":"print"}]}
      ]}
    }

intent.json の select で保護する経路、subtree:true でディレクトリと配下全部、editable で候補レシピの葉IDと具体的な許可代替、depth_options で許可する全体 depth 値を指定します。

    {
      "select":[{"path":"./build/cache","subtree":true}],
      "editable":[{"id":"gate","options":[{"kind":"path","value":"./cache"}]}],
      "depth_options":[]
    }

policy はファイル3つのSHA-256、選択経路の旧・候補観察値、編集可能な候補葉のSHA-256を固定します。plan では現候補の葉/深さも含めて許可集合を総当たりし、変更葉数+depth変更数を最小化。同数なら完成レシピバイト辞書順。mindepth/maxdepth とASTの構造、許可以外の葉は変更しません。非選択経路の観察5項目が変わる計画はHOLD。cut は削除ではなく「先行走査でディレクトリに prune が要求された」こと、not_evaluated_because は診断用で原因文字列自体は制約外です。出力の順序・走査の内部順序ではなく経路ごとの出力**回数**を比較します。

READY では修復済みレシピと、選択・非選択経路の before/after、argv、SHA-256、原候補の元バイトescrowを記録します。apply は再計算したレシート全体の一致を確認し、新しい出力だけを作成。変更がある場合JSONを標準書式で再生成しますが、変更なしは元候補バイト完全維持。undo は元候補をバイト完全復元。終了コード0=成功、3=plan HOLD、2=対象外/不正/適用拒否。

## 例（すべて架空、24件）

- 01: ./cache のみ除外すべき条件を同名 cache 全体に拡張してしまった場合
- 02/20: depth によって prune 実行の真偽と走査停止の差が出る
- 05/17: 到達しない明示printでも暗黙printを抑える
- 06/07: commaの重複出力、否定で式が偽でも出力が発生する
- 13/14/16: 深さ範囲や他のサブツリーへの副作用が理由で保留
- 18: 複数条件の合同復元
- 19/23: ファイル上のprune、最終偽の式でもディレクトリを走査しない

全例に実 GNU find で取得した old-native.json、candidate-native.json、READY時のrestored-native.json を同梱。

## 制約

- 同一の静的・信頼された合成/非機密木、根 "."、Cロケール、GNU find -P。ASCII印字可能文字のみ、経路256文字/深さ16/各部品64文字、最大512経路。ディレクトリ/通常ファイル/シンボリックリンクのみ。実木は同一デバイス、外部マウントや特殊ファイルを拒否。
- 式ノード48、入れ子12、and/or/not/comma、name/iname/path/ipath、type d/f/l、true/false、prune/print。printは出力のみの-print0へ変換。明示printのない式は暗黙printをNUL版に正規化し、runで元のデフォルト出力も比較します。パターンは最大128文字、*、?、ASCIIエスケープ、単純な角括弧列挙・同種昇順範囲・!否定。拡張文字クラス、ロケール、複雑な角括弧、basenameの"/"、末尾"/"のpathパターンは対象外。
- -delete、-exec、-execdir、-quit、-fprint、所有者/時刻/権限/ファイル内容等を評価しません。編集可能6葉/追加候補4個、探索上界800万ノード経路組合せ。任意シェルコマンドは受け取りません。
- 実木は読み取り専用確認。スナップショットの完全一致を前後で確認しますが、並行して変化する木・悪意のある競合・アクセス不能・他のGNU版/非GNU処理系・実運用への適合は保証しません。根は新規のデモ/信頼された隔離木を指定し、個人情報、資格情報、秘密、実本番のファイル構成を入力しないでください。名前自体もレシートに記録されます。ネット送信はありません。

## 検証

両Python環境で合成24例（19 READY / 5 HOLD）、独立218契約・1,421経路選択、173 READY / 45 HOLD、141変更（120葉、21 depth）、904の旧経路漂移復元、3,366非選択経路維持、173完全逆復元。独立GNU find実プロセス16,884回、100,148経路観測、4,371有限候補、libc fnmatch照合5,810、実CLI345回。364選択は出力回数が等しいのに他の経路挙動が変化。詳細は METHODS.md / VERIFICATION.md と verification/*.json。市場需要は未検証。

MIT。README.en.md 英語版。
