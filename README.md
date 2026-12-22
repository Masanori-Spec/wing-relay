# WingRelay | 舞台袖の早替え担当を割り当てる

[配布ZIPをダウンロード](./WingRelay-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。
衣装替えが一度に二件までなら、担当者は二人で足りる？ 左右の袖を移動する時間を入れると、答えが変わることがあります。WingRelay は秒単位のキュー表から、必要な最少人数、各担当の進行表と移動後の余裕、指定人数で許容できる袖間移動時間を求めるオフラインの計画用 CLI です。

**30秒で試す**：ZIP を展開し、README のあるフォルダーで実行。Python 3.10 以降を推奨。追加ライブラリ・アカウント・ネット接続は不要。Windows では `python3` を `py -3` に置き換えられます。

```sh
python3 wingrelay.py --staff 2 --conflicts
python3 wingrelay.py --cross 6 --staff 2
python3 wingrelay.py examples/rehearsal.csv --staff 2 --json
```

架空の5件の例：同時作業は最大2件ですが、袖間移動が10秒なら最少3人。A・B は同時スタート、B・C は時間が重なり、A の終了から反対袖の C の開始までは6秒しかありません。よって、この3件はすべて別々の人が担当します。移動が6秒なら2人で可能で、7秒になると3人必要。6秒は計算上の限界で、急ぐことを推奨する値ではありません。実際に必要な余裕を加え、稽古で確認してください。

**入力**：UTF-8（BOM 可）の CSV で、列は下記4列と任意の note。開始・終了は公演開始からの整数秒（0〜86400、開始＜終了）。id は重複不可、wing は舞台上から客席を向いたときの左 L・右 R。時刻順でなくても可、180件まで。同じ袖の移動時間は0、反対の袖へは双方向同一の秒数。終わった瞬間の引き継ぎは可能です。

```csv
id,wing,start_s,end_s,note
A,L,0,20,マント
B,R,0,45,上着
C,R,26,38,帽子と帯
```

**結果の読み方**：「同じ人が兼任できないキュー」は、どの2件を取っても別の人を要する一組の例。その件数が進行表の担当数と一致するため、なぜこれ以上減らせないかをチェックできます。兼任不可の組は担当表のミスではありません。--conflicts は全組、--json は全組・余裕秒数・不足人数などを返します。指定人数を超えても、必要人数の配置表を表示します。先頭キューの移動・余裕は未定義（JSON の null）。所定人数で袖間移動0秒でも足りない場合と、袖をまたがない配置で十分な場合を区別します。翻訳は人が読むレポートに適用され、引数の説明と入力エラーは英語です。

**適用範囲**：各作業は1人が決まった時間・袖で中断せず担当。スタッフは同じ技能で最初の袖にあらかじめ待機できます。休憩、着替える本人の移動・重複、通路閉鎖、スタッフの技能差、二人がかりの作業、開始時刻の調整は扱いません。人数が最少の配置を一つ返します。余裕時間や移動回数の最適化は別問題です。実在の公演データ、現場導入、Windows 実機での検証はしていません。

## English
Given fixed costume-change cues at the left/right wings, compute the minimum number of interchangeable dressers and a track for each. See remaining slack after travel, all incompatible cue pairs, a checkable lower-bound witness, and the maximum crossing time compatible with a headcount. Use this as a rehearsal-planning aid, not a live cue controller. Each cue requires one dresser and each dresser may start in either wing. Travel is symmetric and constant between wings and zero within a wing. No availability, breaks, multiple simultaneous hands on one cue, personal skills, performer checks, routing obstacles or cue rescheduling are modeled. Use measured, comfortably padded times and review assignments in rehearsal.

```sh
python3 wingrelay.py --staff 2 --lang en --conflicts
python3 wingrelay.py examples/rehearsal.csv --cross 6 --staff 2 --lang en
python3 wingrelay.py --staff 2 --json > plan.json
python3 -m unittest discover -s tests -v
```

Extract the whole directory, including examples, before running. Python's standard library is sufficient; UTF-8 terminal advised. No path uses a network service. Omit the CSV to run the synthetic demo. The sample peaks at two overlapping cues but needs three people at 10 seconds per crossing; the two-person boundary is exactly 6 seconds. See example output（配布ZIP内: `examples/demo-output.txt`）. Extreme results are explicitly labeled: impossible even at zero travel or feasible without any crossing. A staffing shortage is a valid result (exit 0); input/argument errors exit 2.

Use a UTF-8 CSV with header fields id, wing (L/R, performer's perspective), start_s and end_s (0–86400, start strictly before end), and optional note. Headers may be reordered; IDs must be unique. Times are seconds from one show origin. Intervals are half-open. Up to 180 cues; no negative crossing times. Conflict gap is second cue start minus first cue end, so it may be negative; shortfall is required transition time minus this gap, not necessarily the amount of actual interval overlap. The JSON schema is versioned at 1. This version returns one minimum-headcount plan and does not minimize walking distance.

Model, comparison and tests / 設計・比較・検証（配布ZIP内: `docs/field-notes.md`） · [MIT license](LICENSE)
