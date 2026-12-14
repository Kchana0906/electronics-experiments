# Electronics Experiments

電子部品・電子回路・マイコンに関する実験記録をまとめるリポジトリです。

秋月電子などで購入した部品を中心に、Arduinoと組み合わせた簡単な回路製作や、電子部品の基本的な動作確認を行っています。

本格的な研究や詳細な実験レポートではなく、実際に部品を使ってみて、仕組みや使い方を学ぶことを目的としています。

## Objectives

- 購入した電子部品の基本的な使い方を理解する
- 簡単な回路を製作し、実際に動作させる
- Arduinoなどのマイコンと電子部品を組み合わせてみる
- 実験で気づいたことや疑問を記録する
- 電子回路に関する知識と製作経験を蓄積する

## Categories

実験内容に応じて、以下のようなカテゴリに分類します。

- `filter-circuits` : フィルタ回路
- `relay` : リレー

カテゴリは必要に応じて追加します。

## Directory Structure

```text
electronics-experiments/
├── README.md
├── AGENTS.md
├── docs/
│   └── experiment-template.md
└── experiments/
    └── <category>/
        └── <number>-<experiment-name>/
            ├── DEVELOPMENT_LOG.md
            ├── README.md
            ├── circuit/
            ├── photos/
            └── src/
```

## Experiment Records

各実験は `experiments/` 以下に保存します。

実験フォルダの命名規則は、3桁の連番と実験内容を表す名前を組み合わせます。

例：`001-led-switching`

実験記録(README.md,DEVELOPMENT_LOG.md)には、使用部品・試したこと・動作結果・気づいたことなどを簡潔に残します。

回路図、写真、ソースコードなども必要に応じて保存します。

詳細な計算や測定、考察は必須ではありません。

## Environment & Tools

主に以下の環境・ツールを使用します。

- Arduino Uno
- PlatformIO
- VS Code
- KiCad / Fritzing（回路図作成など）
- Markdown（実験記録）

## Build & Upload

Arduinoを使用する実験では、PlatformIOを使用してプログラムのビルド・書き込みを行います。

### Requirements

- Visual Studio Code
- PlatformIO IDE
- Arduino Uno（実験に応じて変更）

### Build

各実験フォルダにある `platformio.ini` を使用してビルドします。

リポジトリのルートディレクトリから、以下のコマンドを実行します。

```bash
pio run -d experiments/<category>/<experiment-name>
```

### Upload

Arduinoにプログラムを書き込む場合は、以下を実行します。

```bash
pio run -d experiments/<category>/<experiment-name> -t upload
```

### Serial Monitor

シリアルモニターを起動する場合は、以下を実行します。

```bash
pio device monitor -d experiments/<category>/<experiment-name>
```

各実験の使用ボードや設定は、それぞれの `platformio.ini` を確認してください。