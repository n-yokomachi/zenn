---
title: "無ければ作ろう！ Macの音声をEven G2に字幕表示するアプリ（翻訳機能付）"
emoji: "🕶"
type: "tech"
topics: ["EvenG2", "smartglass", "swift", "個人開発"]
published: true
---
# はじめに

この記事はKDDIアジャイル開発センター Advent Calendar 2026の14日目の記事です。
[https://qiita.com/advent-calendar/2026/kag](https://qiita.com/advent-calendar/2026/kag)

以前スマートグラス「Even G2」の実機レビューやアプリ開発の記事を投稿しました。
[https://zenn.dev/yokomachi/articles/202606_eveng2_app](https://zenn.dev/yokomachi/articles/202606_eveng2_app)

Even G2には普段スマホの通知確認とか、打ち合わせの際の会話サポートや英語発表の翻訳サポート、さらには発表のプロンプターなどの用途で活躍してもらっていますが、日常的に使う上で一つだけ致命的な課題がありました。

それが「会話・翻訳サポート機能がグラスの音声入力じゃないといけないこと」！！！

自分は基本リモートワークですし、仕事でなくとも普段から家に引きこもって一日16時間はPCの前でイヤホンしている人間なのです。  
オフラインで人と会話する機会よりも圧倒的にオンラインミーティングだとかゲームだとか映画見ている時間の方が長いのです。  
で、そういったPC上の音声を文字起こししたり翻訳してグラスに表示するっていうのがEven G2の標準機能としてはなかったので今回自作することにしました。

# リポジトリ・デモ

リポジトリは公開しているのでよければご覧ください。

https://github.com/n-yokomachi/eg2-pc-transcriber

また、デモとして動画を作ってみました。
左がMacで再生している英語の動画、右がEven G2のシミュレーターです。
あくまで試作なので機能的に目立つところはありませんが、日本語の文字起こし表示、英語の原文・翻訳文の表示という基本的なことはできるようになっています。

https://youtu.be/WdKj-kUoITo

※グラスを掛けている場面は、G2の内側から撮った写真に背景と字幕を合成しています。


※動画の中で再生している英語の動画は、Wikimedia Commonsで公開されているNASAの[How Are We Made of Star Stuff - We Asked a NASA Expert](https://commons.wikimedia.org/wiki/File:How_Are_We_Made_of_Star_Stuff_-_We_Asked_a_NASA_Expert_(Horizontal).webm)（パブリックドメイン）です。。

（写真で実機も撮ったけど、全然わかんないっすねこれ…実機のいい感じが写真で全然伝わらないというもどかしさ…）
![](/images/202612_eg2-pc-transcriber/g2.jpg)

# PC上の音声を取り込んでSTT・翻訳

このアプリケーションはPC（Mac）上で動作するアプリケーションとEven Hub（Even G2のアプリプラットフォーム）で動作するアプリケーションで構成されています。

PC側のアプリケーションはCore Audio tapを使ってPC上で再生されている音声を取り込み、Apple標準APIのSpeechAnalyzer（SpeechTranscriber）で文字起こしして、その結果をEven Hub側のアプリケーションに送信します。
ちなみにWhisperを使っていないのは主に私のMacBookのストレージに余裕がないからですが、英語の読み上げで比べた範囲では、SpeechTranscriberとWhisper（large-v3-turbo）の文字起こしの精度はトントンといった具合でした。
また音声認識可能な言語として日本語・英語を選択できますが、英語の場合はTranslationSessionを使用した翻訳が可能です。

その他アプリのオプション機能として、音声を取り込む対象を「PC上のすべての音声」か「特定のアプリ」から選べるので、特定の会議アプリケーションとかを指定していれば、同時に複数のアプリから音声を流していても一つの音声に集中することが可能です。

また、画面表示としては文字起こし自体は認識された順に表示するストリーミング形式の表示をしており、一つのセンテンスが完了すると画面上の方に履歴としてスタックされていくようにしています。

# 構成

音声の取り込み、文字起こし、翻訳はすべてPC上で処理しています。
PC側で作られた字幕はWebSocketでスマホのEven Hubのアプリに送り、そこからBLEでグラスに表示しています。

```mermaid
flowchart LR
  subgraph Mac["Mac（G2 Captions.app）"]
    Tap["Core Audio tap<br/>（音声の取り込み）"]
    STT["SpeechAnalyzer<br/>（文字起こし）"]
    TR["Translation<br/>（翻訳）"]
    WS["WebSocketサーバー<br/>（127.0.0.1）"]
    Tap --> STT --> TR --> WS
  end
  Serve["tailscale serve<br/>（HTTPS・WSS）"]
  subgraph Phone["スマホ（Evenアプリ）"]
    App["Even Hubのアプリ<br/>（WebView）"]
  end
  G2["Even G2"]
  WS --> Serve -->|wss| App -->|BLE| G2
  App -->|タップで一時停止<br/>言語と表示の切り替え| Serve
```


| 項目                                | 用途                               |
| --------------------------------- | -------------------------------- |
| Swift / SwiftUI（macOS 26）         | 音声の取り込みから文字起こし、翻訳、送信までを担当する常駐アプリ |
| Core Audio tap                    | Macで流れる音声の取り込み                   |
| SpeechAnalyzer（SpeechTranscriber） | 文字起こし                            |
| Translationフレームワーク                | 翻訳                               |
| Network.framework                 | WebSocketサーバー                    |
| Tailscale（tailscale serve）        | スマホ・Mac間の接続                      |
| Even Hub SDK（Vite + TypeScript）   | Even G2用アプリ                      |


# おしまい

ということでPC上の音声をEven G2に文字表示するアプリを作ってみた話でした！


Even G2は日々アップデートが入っており、EvenAIの使い勝手が向上したり、ターミナルモードを標準メニューから使えるようになったりと、どんどん開発者的にも使いやすくなってプロダクトとしてめっちゃ好きです！


今後も公式のアップデートを楽しみにしつつ、自分用のアプリ開発も色々考えていきたいところですね。