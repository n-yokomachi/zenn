# Proofread findings: articles/202612_m5-healthwatch.md

- Audit date: 2026-11-26
- Article language: ja
- Voice profile in use: no
- Sources consulted: m5-stopwatch--feature-health-watch（agent/app/agent/main.py, voice.py, prompt.md, catalog.json, agent/agentcore/agentcore.json, aws-targets.json, agent-policy.json, firmware/src/hw/client.cpp, health.cpp）、m5-healthwatch（agent/app/agent/catalog.example.json）

## Summary

- Technical: 6件（[WRONG]: 2 / [UNVERIFIED]: 4）
- Language: 9件
- Voice profile: 0件

照合して合っていたもの: リージョンap-northeast-1、モデルID`jp.amazon.nova-2-lite-v1:0`、Transcribe・Pollyの16kHz PCM、`USER_PASSWORD_AUTH`、`Authorization: Bearer`、`{"type":"talk","audio":...}`のリクエスト、`stage`・`heard`・`reply`・`menu`・`audio`のレスポンス、Observability（aws-opentelemetry-distro）、黄ボタンを押しながら話す操作、`get_history`を会話の最初と毎回呼ぶ流れ。

## Technical accuracy

### [WRONG] L43 — プランクは時間系の種目にない

- Claim: "プランクのような時間系のトレーニングは経過時間を出したり"
- Ground checked: catalog.json と catalog.example.json の種目一覧。時間系（`kind: time`）はエアロバイクだけで、プランクはどちらにもない
- Discrepancy: 公開リポジトリの例の一覧にもプランクがないので、読者はプランクを使えると誤解する
- Suggested fix: "エアロバイクのような時間系のトレーニングは経過時間を表示し、「ややきつくして」「楽にして」と区間の切り替えを音声でお知らせします。"

### [WRONG] L140 — 前回のメニューを参照するのはリクエストがあったときだけではない

- Claim: "リクエストがあった場合には以前のメニューや値を参照して、少し強度を上げたトレーニングを提案できるようにする"
- Ground checked: prompt.md の4行目（会話の最初と毎回 get_history で前回のメニューを見る）、8行目（前回に同じ種目があればその数字をそのまま使う）、9行目（「もっといける」と言われたら少しだけ数字を増やす）
- Discrepancy: 前回のメニューは毎回参照していて、リクエストで変わるのは数字を増やすかどうかだけ
- Suggested fix: "DynamoDBに部位ごとのトレーニングの履歴を保存していて、エージェントは前回と同じ回数でメニューを組みます。「もっといける」と伝えると少しだけ回数を増やしてくれるので、パーソナルトレーナーのように少しずつ強度を上げていけます。"

### [UNVERIFIED] L11 — アドベントカレンダーの日付とURL

- Claim: "AWS Community Builders Advent Calendar 2026の5日目" / "https://qiita.com/advent-calendar/2026/aws-community-builders"
- Searched: リポジトリには根拠がない
- Suggested action: 登録した日とカレンダーのURLを確認する

### [UNVERIFIED] L22 — デモで提案された部位の文言

- Claim: "「上半身と体幹を鍛えましょう」と提案されましたが"
- Searched: デモの動画がまだない。エージェントの返事は毎回変わる
- Suggested action: 動画を入れたら、実際に出た返事の文言と合わせる

### [UNVERIFIED] L146 — 再起動とアプリの起動の速さ

- Claim: "M5Stack StopWatchは再起動やアプリの起動も早めなので"
- Searched: 起動時間を計測したログはない
- Suggested action: 体感の感想として書くならこのままでよい

### [UNVERIFIED] L147 — 「M5 Stackchan」の表記

- Claim: "M5 Stackchanも楽しいですが"
- Searched: 公式の製品名の表記を確認していない。一般には「スタックチャン」「ｽﾀｯｸﾁｬﾝ」「Stack-chan」と書かれる
- Suggested action: M5Stackの製品ページの表記に合わせる

## Language quality

### L2・L17・L144 — 表記ゆれ

- Quote: "トレーニングコーチデバイス"（L2）、"トレーニングコーチアプリ"（L17）、"筋トレコーチ"（L144）
- Issue: 同じものを3通りに呼んでいる
- Suggested fix: タイトルに合わせて「トレーニングコーチ」に揃える（L144は"…で作ったトレーニングコーチの紹介でした。"）

### L18 — 語の重複

- Quote: "アプリケーションはStopWatchのアプリケーションとして構築します"
- Issue: 「アプリケーション」が1文に2回出て、何を言いたいかがぼやける
- Suggested fix: "アプリはStopWatchの上で動かします。"

### L43 — 「〜たり」が対になっていない

- Quote: "経過時間を出したり、エアロバイクであれば「ややきつくして」「楽にして」と区間の切り替えを音声出力でお知らせします"
- Issue: 「〜たり」の後に2つ目の「〜たり」がない
- Suggested fix: L43の[WRONG]の修正案と同じ

### L53 — 助詞

- Quote: "ユーザーから送った音声入力は"
- Issue: 送ったのはユーザーなので「から」ではなく「が」
- Suggested fix: "ユーザーが送った音声は"

### L99 — 助詞と重言

- Quote: "LLMにまで到達し、返答が返ってくるようになっています"
- Issue: 「にまで」は「まで」で足りる。「返答が返ってくる」は重言
- Suggested fix: "StopWatchから送った音声は次のシーケンス図の流れでLLMまで届き、返事がStopWatchに返ってきます。"

### L132 — 理由が2重につながっている

- Quote: "Runtimeを呼ぶだけなので、SigV4の署名をStopWatchの中で作らずに済むためアクセスキーなども不要となります"
- Issue: 「ので」と「ため」が続き、何が何の理由かが追いにくい
- Suggested fix: "StopWatchはCognitoのAPIでトークンを取り、Authorizationヘッダーに付けてRuntimeを呼ぶだけです。SigV4の署名を作らないので、IAMのアクセスキーをStopWatchに入れる必要もありません。"

### L136 — 1文が長い

- Quote: "トレーニング中のカウント読み上げにPollyを使おうとすると…あらかじめファームウェアに埋め込んであります。"
- Issue: 約120字の1文に理由と対策が入っている
- Suggested fix: "トレーニング中のカウントをその場でPollyに読ませると、ネットワークの遅れで読み上げが画面からずれていきます。そこで1〜50の数字や「スタート」「ややきつくして」のような決まった言葉は、あらかじめPollyで音声にしてファームウェアに埋め込んであります。"

### L140 — 1文が長い

- Quote: "DynamoDBにトレーニングメニューの履歴を保存しているため、…パーソナルトレーナー感を出しています。"
- Issue: 「ため」「場合には」「して」「ことで」が1文に続く
- Suggested fix: L140の[WRONG]の修正案と同じ

### L145・L147 — 同じ語の繰り返し

- Quote: "まだ結構雑で使用感はまだまだ"、"本当に結構使えそうかも"、"結構おすすめかもです"
- Issue: 「まだ」が2回、「結構」が3回続く
- Suggested fix: "正直なところ完成度はまだ低く使い勝手も改善の余地がありますが、ちゃんと作り込めば本当に使えそうだと思っています。"（L147は"最初に触るM5製品としてStopWatchはかなりおすすめです。"）
