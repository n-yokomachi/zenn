# Proofread findings: articles/202612_eg2-pc-transcriber.md

- Audit date: 2026-11-28
- Article language: ja
- Voice profile in use: no
- Sources consulted: リポジトリ eg2-pc-transcriber（mac/Sources、g2/src/glasses、g2/package.json）、zenn/articles のファイル名、WWDC25 セッション277と第三者のベンチマーク（同日の調査）

## Summary

- Technical: 5（[WRONG]: 3 / [UNVERIFIED]: 2）
- Language: 6

## Technical accuracy

### [WRONG] L43 — 音声の取り込みはSpeechAnalyzerではなくCore Audio tap

- Claim: "Apple標準APIのSpeechAnalyzer, SpeechTranscriberを使用してPC上で再生されている音声を取り込んで文字起こしし"
- Ground checked: mac/Sources（音声の取り込みは CoreAudio の process tap、SpeechAnalyzer は文字起こしだけ）。記事の L59〜60 と L77 の表も同じ分担
- Discrepancy: SpeechAnalyzer と SpeechTranscriber は音声を取り込まない
- Suggested fix: "Core Audio tapでPC上で再生されている音声を取り込み、Apple標準APIのSpeechAnalyzer（SpeechTranscriber）で文字起こしして"

### [WRONG] L16 — 以前の記事のURLの大文字

- Claim: "https://zenn.dev/yokomachi/articles/202606_EvenG2_app"
- Ground checked: zenn/articles のファイル名は 202606_eveng2_app.md。Zennのslugは小文字の英数字・ハイフン・アンダースコアだけ
- Discrepancy: URLのslugがファイル名と大文字小文字で異なり、リンク切れになる可能性が高い
- Suggested fix: "https://zenn.dev/yokomachi/articles/202606_eveng2_app"

### [WRONG] L41 — Even Hubはスマホアプリの名前ではない

- Claim: "Even Hub(EvengG2を管理するスマホアプリ)"
- Ground checked: 記事の L66 の図は「スマホ（Evenアプリ）」の中に「Even Hubのアプリ」。Even Hub は Even アプリの中で動くアプリの仕組み（SDK も Even Hub SDK）
- Discrepancy: 括弧の説明が図と食い違う
- Suggested fix: "Even Hub（Even G2を管理するスマホアプリ「Even」の中で動くアプリの仕組み）"

### [UNVERIFIED] L44 — WhisperとSpeechTranscriberの精度が「トントン」

- Claim: "基本的な文字起こしの精度で言えばSpeechTranscriberとWhisper（large-v3-turbo）はトントンといった具合でした"
- Searched: 開発中に英語の読み上げ1本で比べた結果が根拠。第三者の比較（9to5Mac、2025年7月、ポッドキャスト1本）では単語の誤り率が Whisper Large V3 Turbo 1.5%、Apple 10.3% で差がある
- Suggested action: 比べた条件を添える（例: "英語の読み上げで比べた範囲では"）

### [UNVERIFIED] L29〜36 — 動画が合成を含むことの断りが消えている

- Claim: L30 "左がMacで再生している英語の動画、右がEven G2のエミュレータです。"
- Searched: デモ動画（final_v7）には、G2の内側から撮った写真に背景と字幕を合成した装着時の場面がある。以前の版にあった断りの :::message が今の版にない
- Suggested action: 動画の説明かXの投稿に、装着時の場面が合成であることを一言書く

## Language quality

### L41 — 誤字

- Quote: "EvengG2"
- Issue: g が1つ多い
- Suggested fix: "Even G2"

### L41・L43 — 表記ゆれ

- Quote: "Even Hub(" / "EvenHub側"
- Issue: ほかの箇所は「Even Hub」（空白あり）と全角の括弧。L41 は括弧が半角、L43 は空白がない
- Suggested fix: "Even Hub（" / "Even Hub側"

### L30 — 表記ゆれ

- Quote: "エミュレータ"
- Issue: 公式の名前は Even Hub Simulator（パッケージ名 @evenrealities/evenhub-simulator）。以前の版の記事も「シミュレーター」
- Suggested fix: "シミュレーター"

### L44 — 製品名の表記

- Quote: "Macbook"
- Suggested fix: "MacBook"

### L43 — 英文の読点

- Quote: "SpeechAnalyzer, SpeechTranscriber"
- Issue: 和文の中で半角カンマを使っている。L78 の表は「SpeechAnalyzer（SpeechTranscriber）」
- Suggested fix: "SpeechAnalyzer（SpeechTranscriber）"

### L88 — 文末の句点

- Quote: "自分用のアプリ開発も色々考えていきたいところですね"
- Issue: 最後の文だけ句点がない
- Suggested fix: "…考えていきたいところですね。"

## 補足（指摘ではない）

- L12 の上に、案内を書いたあとの `<!-- アドベントカレンダーの案内… -->` のコメントが残っている。表示されないので害はない
- L76 の表の「音声の取り込みから文字起こしまで」は、このアプリが翻訳とWebSocketでの送信もしているので「翻訳と送信まで」のほうが正確
