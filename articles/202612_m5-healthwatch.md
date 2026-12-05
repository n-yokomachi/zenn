---
title: "M5Stack StopWatchとBedrock AgentCoreでトレーニングコーチデバイスを作ろう💪"
emoji: "🏋"
type: "tech"
topics: ["m5stack", "aws", "bedrock", "agentcore", "strandsagents"]
published: true
---

# はじめに

この記事はAWS Community Builders Advent Calendar 2026の5日目の記事です。
https://qiita.com/advent-calendar/2026/aws-community-builders

さて、少し前にM5Stack StopWatch（以降StopWatch）でClaude Codeと話せるアバターアプリを作りました。
https://zenn.dev/yokomachi/articles/202611_m5-stopwatch-avatar

今回はそのStopWatchを使って、毎日の運動をサポートするトレーニングコーチアプリを作ってみました。
トレーニングメニューを考えるエージェントはAmazon Bedrock AgentCoreにホストし、アプリケーションはStopWatchの上で動かしています。
トレーニングごとのカウントができたり、音声入力（STT）でエージェントとメニューを組んだり、音声合成（TTS）で画面を見ていなくてもカウントを把握できたりと、StopWatchのハードウェアを活かした機能を入れてみました。



というわけで早速デモです（音は出ません）。
「上半身と体幹を鍛えましょう」と提案されましたが、今回はデモ用に腕立てとスクワット、エアロバイクでメニューを組んでもらいました。

https://youtu.be/dsR4HmTKVQU



リポジトリも公開しているのでよければ使ってください。
https://github.com/n-yokomachi/m5-healthwatch


# 機能紹介

## 音声入力で今日のメニューを決める

![](/images/202612_m5-healthwatch/menu.png)

アプリケーションを開始するとAWS上のエージェントがDynamoDBに保存された前回のメニューを見て今日鍛える部位を提案します。
これに対して黄ボタンを押しながら音声入力をすると、その内容を汲み取ってエージェントがメニューを組んでくれます。
「エアロバイク追加して」とか「スクワットの回数2倍にして」みたいなリクエストができます。


## 画面と音声出力でカウント

StopWatchの物理ボタンでトレーニングをスタートするとメニューの順番でカウントが開始されます。
エアロバイクのような時間系のトレーニングは経過時間を表示し、「ややきつくして」「楽にして」と区間の切り替えを音声出力でお知らせします。

![](/images/202612_m5-healthwatch/training.png)


# 構成

## 全体の構成

StopWatchからWi-FiでAmazon Bedrock AgentCore Runtimeのエンドポイントに直接つないでいます。
ユーザーが送った音声入力はエージェントがTranscribeを使用して文字起こしした後にLLMに渡しています。
またエージェントからの返答はPollyで音声にしてStopWatchに送っています。

```mermaid
flowchart LR
  subgraph Device["M5Stack StopWatch"]
    Launcher["ランチャー<br/>（ota_0）"]
    App["HealthWatch<br/>（ota_1）"]
  end
  subgraph AWS["AWS（ap-northeast-1）"]
    Cognito["Amazon<br/>Cognito"]
    subgraph Runtime["AgentCore Runtime"]
      Agent["Strands Agentsの<br/>エージェント"]
    end
    Transcribe["Amazon<br/>Transcribe"]
    Bedrock["Amazon Bedrock<br/>（Nova 2 Lite）"]
    Polly["Amazon Polly"]
    DynamoDB["Amazon<br/>DynamoDB"]
    Obs["AgentCore<br/>Observability"]
  end
  Launcher -->|起動| App
  App -->|ユーザー名と<br/>パスワード| Cognito
  Cognito -->|アクセス<br/>トークン| App
  App -->|録音の音声<br/>（HTTPS、JWT）| Agent
  Agent -->|返事の<br/>テキストと音声| App
  Agent --> Transcribe
  Agent --> Bedrock
  Agent --> Polly
  Agent --> DynamoDB
  Runtime -.-> Obs
```

| 項目 | 用途 |
| --- | --- |
| Amazon Bedrock AgentCore Runtime | エージェントの実行環境 |
| Strands Agents（Python） | エージェントフレームワーク |
| Amazon Nova 2 Lite | LLM |
| Amazon Transcribe | 文字起こし |
| Amazon Polly | テキスト読み上げ |
| Amazon DynamoDB | トレーニングメニューの履歴保存 |
| Amazon Cognito | 認証 |
| AgentCore Observability | エージェントのトレース |
| M5Stack StopWatch（ESP32-S3、Arduino） | デバイス |

## エージェントとの会話フロー

StopWatchから送った音声は以下のシーケンス図の流れでLLMまで到達します。

```mermaid
sequenceDiagram
  participant W as StopWatch
  participant C as Cognito
  participant R as AgentCore Runtime
  participant T as Transcribe
  participant N as Nova 2 Lite
  participant P as Polly
  participant D as DynamoDB
  W->>C: InitiateAuth（USER_PASSWORD_AUTH）
  C-->>W: アクセストークン
  W->>R: POST {"type":"talk","audio":"..."}
  R->>T: 音声（16kHz PCM）
  T-->>R: 聞き取った言葉
  R->>N: 会話とツール
  N-->>R: get_historyの呼び出し
  R->>D: 部位ごとの前回のメニューを読む
  D-->>R: 前回のメニュー
  R->>N: ツールの結果
  N-->>R: 返事とset_menuのメニュー
  R->>P: 返事のテキスト
  P-->>R: 返事の音声（16kHz PCM）
  R-->>W: {"stage","heard","reply","menu","audio"}
```


# Tips

## StopWatchからAgentCore Runtimeを直接呼ぶ

AgentCore RuntimeはCognitoのJWTで認証できます。
StopWatchはCognitoのAPIでトークンを取ってAuthorizationヘッダーに付けてRuntimeを呼ぶだけのため、SigV4の署名をStopWatchの中で作らずIAMのアクセスキーなどをStopWatchに入れる必要もありません。

## トレーニング中はローカル動作

トレーニング中のカウント読み上げにリアルタイムにPollyを使うと、ネットワークのレイテンシーによって読み上げが画面と乖離していってしまいます。
そこで数字や「スタート」「ややきつくして」のような決まった言葉はあらかじめPollyで音声合成しファームウェアに埋め込むようにしています。

## トレーニング履歴から徐々に強度を上げていく

DynamoDBにトレーニングメニューの履歴を保存しています。
リクエストがあった場合には以前のメニューや値を参照して少し強度を上げたトレーニングを提案することでパーソナルトレーナー感を出しています。

# おしまい

ということでM5Stack StopWatchとBedrock AgentCoreで作ったトレーニングコーチデバイスの紹介でした。
正直完成度的にはまだまだ雑で、使用感も向上の余地があるんですが、逆にちゃんと作ったら実際日常的に使えそうかもと思っています。
M5Stack StopWatchは再起動やアプリの起動も早めなので、開発中の試行錯誤や実機確認もやりやすくていいですね。
M5 StackChanも楽しいですが、最初に触れるM5製品としてはStopWatchもかなりおすすめです。
