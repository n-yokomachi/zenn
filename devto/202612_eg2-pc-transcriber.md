---
title: "I Built an App That Turns Mac Audio into Captions on Even G2 🕶"
emoji: "🕶"
type: "tech"
topics: [eveng2, smartglasses, swift, macos]
published: false
---

## Introduction

This post is the English version of my entry for Day 14 of the KDDI Agile Development Center Advent Calendar 2026 (Japanese).
https://qiita.com/advent-calendar/2026/kag

A while ago, I wrote about the Even G2 smart glasses, with a hands-on review and the apps I built for them (article in Japanese).
https://zenn.dev/yokomachi/articles/202606_eveng2_app

I use my Even G2 every day: checking phone notifications, getting conversation support in meetings, getting translation support when I give talks in English, and even as a teleprompter for presentations. But for daily use, there was one fatal problem.

The conversation and translation features only work with the glasses' own microphone!!!

I mostly work remotely, and even outside of work I'm the kind of person who stays home and sits in front of a PC with earphones in for 16 hours a day.
I spend far more time in online meetings, playing games, and watching movies than talking to people face to face.
Even G2 has no built-in way to transcribe or translate audio playing on a PC and show it on the glasses, so I decided to build one myself.

## Repository and demo

The repository is public, so feel free to take a look.
https://github.com/n-yokomachi/eg2-pc-transcriber

I also made a demo video.
On the left is an English video playing on the Mac, and on the right is the Even G2 simulator.
It's just a prototype, so there's nothing flashy feature-wise, but the basics work: showing Japanese transcriptions, and showing English source text along with its translation.

[https://youtu.be/XuopvhMo5sM](https://youtu.be/XuopvhMo5sM)

Note: The scenes with the glasses on were made by compositing a background and captions onto a photo taken from inside the G2.

Note: The English video playing in the demo is NASA's [How Are We Made of Star Stuff - We Asked a NASA Expert](https://commons.wikimedia.org/wiki/File:How_Are_We_Made_of_Star_Stuff_-_We_Asked_a_NASA_Expert_(Horizontal).webm) (public domain), available on Wikimedia Commons.

(I also took a photo of the real device, but you really can't tell anything from it... It's frustrating that photos just don't capture how good it looks on the actual glasses.)
![](/images/202612_eg2-pc-transcriber/g2.jpg)

## Capturing PC audio for STT and translation

The app consists of two parts: an app that runs on the PC (Mac), and an app that runs on Even Hub, the app platform for Even G2.

The PC app captures the audio playing on the Mac with a Core Audio tap, transcribes it with Apple's built-in SpeechAnalyzer API (SpeechTranscriber), and sends the result to the Even Hub app.
The main reason I didn't use Whisper is that my MacBook is short on storage. That said, in my comparison on English speech, SpeechTranscriber and Whisper (large-v3-turbo) were about even in transcription accuracy.
You can choose Japanese or English as the recognition language, and for English, the app can also translate the text with TranslationSession.

As an option, you can choose the audio source: either all audio on the PC or a specific app. If you pick your meeting app, you can focus on that one audio stream even when several apps are playing sound at the same time.

On screen, the transcription streams in as it's recognized, and each completed sentence is stacked as history toward the top of the screen.

## Architecture

Audio capture, transcription, and translation all happen on the PC.
The captions generated on the PC are sent over WebSocket to the Even Hub app on the phone, which then displays them on the glasses over BLE.

```mermaid
flowchart LR
  subgraph Mac["Mac (G2 Captions.app)"]
    Tap["Core Audio tap<br/>(audio capture)"]
    STT["SpeechAnalyzer<br/>(transcription)"]
    TR["Translation<br/>(translation)"]
    WS["WebSocket server<br/>(127.0.0.1)"]
    Tap --> STT --> TR --> WS
  end
  Serve["tailscale serve<br/>(HTTPS / WSS)"]
  subgraph Phone["Phone (Even app)"]
    App["Even Hub app<br/>(WebView)"]
  end
  G2["Even G2"]
  WS --> Serve -->|wss| App -->|BLE| G2
  App -->|Tap to pause<br/>Switch language and display| Serve
```

| Component | Purpose |
| --- | --- |
| Swift / SwiftUI (macOS 26) | Background app that handles everything from audio capture to transcription, translation, and sending |
| Core Audio tap | Capturing audio playing on the Mac |
| SpeechAnalyzer (SpeechTranscriber) | Transcription |
| Translation framework | Translation |
| Network.framework | WebSocket server |
| Tailscale (tailscale serve) | Connection between the phone and the Mac |
| Even Hub SDK (Vite + TypeScript) | Even G2 app |

## Wrapping up

So that's the story of how I built an app that shows PC audio as text on the Even G2!

Even G2 gets updates all the time. EvenAI keeps getting easier to use, and terminal mode is now available from the standard menu. It keeps getting more developer-friendly, and I really love it as a product!

I'm looking forward to more official updates, and I want to keep thinking up more apps for my own use.
