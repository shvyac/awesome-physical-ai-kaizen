# Awesome Physical AI Kaizen（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | 日本語

**製造業のカメラ連動フィジカル AI** を **オントロジー・ナレッジグラフ** でつなぎ、現場のカメラが見たことを **ライン単位のカイゼン** に活かし、さらに **全社の経営管理**（KPI・品質・安全）まで積み上げる——そして経営の目標を各ラインまで落とし込む——ためのオープンソースツールの厳選リストです。

**発見・学習用のリストです。** この流れ全体を 1 つでカバーする OSS はまだありません。下のカテゴリは、組み合わせて使う「層」です。新しいプロジェクトや研究コードも多いため、ライセンス（AGPL や独自ライセンスもあります）と成熟度を確認してください。また、導入前にカメラ映像の使い方を作業者・労働者代表と合意してください。⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。fork バッジは GitHub のフォーク数をリアルタイム表示します(shields.io)。

## 目次

- [全体構成（層のつながり）](#全体構成層のつながり)
- [フィジカルAI・映像言語モデル](#フィジカルai映像言語モデル)
- [カメラ映像解析パイプライン](#カメラ映像解析パイプライン)
- [外観検査・異常検知](#外観検査異常検知)
- [作業分析（動作・手順・姿勢）](#作業分析動作手順姿勢)
- [安全・現場モニタリング](#安全現場モニタリング)
- [製造オントロジー・ナレッジグラフ](#製造オントロジーナレッジグラフ)
- [デジタルツイン・アセットモデル](#デジタルツインアセットモデル)
- [産業接続（OPC UA／MQTT）](#産業接続opc-uamqtt)
- [MES・OEE・現場記録](#mesoee現場記録)
- [産業AIエージェント・ナレッジ検索](#産業aiエージェントナレッジ検索)
- [リーン・カイゼン支援AI](#リーンカイゼン支援ai)
- [データセット・ベンチマーク](#データセットベンチマーク)
- [論文（オントロジー × 映像 × エージェント）](#論文オントロジー--映像--エージェント)
- [関連リスト](#関連リスト)
- [おすすめの組み合わせ](#おすすめの組み合わせ)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## 全体構成（層のつながり）

```text
全社の経営管理         KPI、OEE、品質、安全、A3／方針管理の目標
      ^ 積み上げ                       | 落とし込み
      |                                v
産業 AI エージェント   「3 号ラインの OEE はなぜ下がった？」に答え、A3 を下書きし、カイゼンを提案
      ^                                |
オントロジー／KG       ライン - 工程 - 設備 - 製品 - 役割 - 標準作業 - KPI
      ^            ^                   ^
カメラのイベント   設備の信号          MES／品質の記録
（VLM、動作、      （OPC UA／MQTT）    （OEE、不良、停止）
  欠陥、安全）
      ^
現場のカメラ
```

現時点の OSS に欠けているのは、**カメラのイベントをオントロジーに対応付ける部分**（どのラインの、標準作業のどの手順で、どの KPI に効くか）です。ここは自作する前提で計画してください。

---

## フィジカルAI・映像言語モデル

カメラ映像を見て、物理的に何が起きているかを言葉にするモデル。生の映像を、オントロジーやエージェントが扱えるイベントに変える層です。

- [nvidia-cosmos/cosmos-reason2](https://github.com/nvidia-cosmos/cosmos-reason2) ![GitHub stars](https://img.shields.io/github/stars/nvidia-cosmos/cosmos-reason2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F02%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/nvidia-cosmos/cosmos-reason2?style=flat) ![GitHub forks](https://img.shields.io/github/forks/nvidia-cosmos/cosmos-reason2?style=flat) - フィジカルAI向けのオープンな推論VLM。映像に対する物理的な常識と段階的な推論。NVIDIA VSS やエッジ検査エージェントで利用。
- [nvidia-cosmos/cosmos-reason1](https://github.com/nvidia-cosmos/cosmos-reason1) ![GitHub stars](https://img.shields.io/github/stars/nvidia-cosmos/cosmos-reason1?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F01%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/nvidia-cosmos/cosmos-reason1?style=flat) ![GitHub forks](https://img.shields.io/github/forks/nvidia-cosmos/cosmos-reason1?style=flat) - Cosmos-Reason の前世代。Reason2 が載らないハードウェアで選択肢になる。
- [OpenGVLab/InternVideo](https://github.com/OpenGVLab/InternVideo) ![GitHub stars](https://img.shields.io/github/stars/OpenGVLab/InternVideo?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/OpenGVLab/InternVideo?style=flat) ![GitHub forks](https://img.shields.io/github/forks/OpenGVLab/InternVideo?style=flat) - 映像理解・検索・キャプション生成のための映像基盤モデル。
- [QwenLM/Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/QwenLM/Qwen3-VL?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/QwenLM/Qwen3-VL?style=flat) ![GitHub forks](https://img.shields.io/github/forks/QwenLM/Qwen3-VL?style=flat) - オープンウェイトのマルチモーダル LLM シリーズ（Qwen3-VL）。長時間動画の理解と秒単位の時間グラウンディングに対応し、現場映像の説明・質問応答に使える汎用 VLM。

---

## カメラ映像解析パイプライン

多数のカメラ映像を受け取り、検出・追跡・VLM 処理を行い、時刻付きのイベントを出力するフレームワーク。現場カメラを他のシステムにつなぐ背骨です。

- [NVIDIA-AI-Blueprints/video-search-and-summarization](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA-AI-Blueprints/video-search-and-summarization?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA-AI-Blueprints/video-search-and-summarization?style=flat) ![GitHub forks](https://img.shields.io/github/forks/NVIDIA-AI-Blueprints/video-search-and-summarization?style=flat) - NVIDIA VSS ブループリント。ライブ映像・録画を自然言語で検索・要約・Q&A する映像エージェント（VLM + RAG）。カメラ連動 AI の最有力な出発点。
- [NVIDIA/metropolis-nim-workflows](https://github.com/NVIDIA/metropolis-nim-workflows) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/metropolis-nim-workflows?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/metropolis-nim-workflows?style=flat) ![GitHub forks](https://img.shields.io/github/forks/NVIDIA/metropolis-nim-workflows?style=flat) - NIM マイクロサービス（VLM・検出・検索）で映像エージェントを作る参照ワークフロー集。
- [NVIDIA/DeepStream](https://github.com/NVIDIA/DeepStream) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/DeepStream?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/DeepStream?style=flat) ![GitHub forks](https://img.shields.io/github/forks/NVIDIA/DeepStream?style=flat) - DeepStream SDK のモノレポ。GPU で多カメラ・多センサーのリアルタイム解析パイプラインを構築。
- [NVIDIA-AI-IOT/deepstream_python_apps](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA-AI-IOT/deepstream_python_apps?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F09%2F15-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA-AI-IOT/deepstream_python_apps?style=flat) ![GitHub forks](https://img.shields.io/github/forks/NVIDIA-AI-IOT/deepstream_python_apps?style=flat) - DeepStream の Python バインディングとサンプルアプリ。
- [insight-platform/Savant](https://github.com/insight-platform/Savant) ![GitHub stars](https://img.shields.io/github/stars/insight-platform/Savant?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/insight-platform/Savant?style=flat) ![GitHub forks](https://img.shields.io/github/forks/insight-platform/Savant?style=flat) - DeepStream の上に作られた、必要な機能がそろった Python 映像解析フレームワーク。
- [sherlockchou86/VideoPipe](https://github.com/sherlockchou86/VideoPipe) ![GitHub stars](https://img.shields.io/github/stars/sherlockchou86/VideoPipe?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F04%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sherlockchou86/VideoPipe?style=flat) ![GitHub forks](https://img.shields.io/github/forks/sherlockchou86/VideoPipe?style=flat) - CV モデルとマルチモーダル LLM を組み合わせるクロスプラットフォームの映像構造化フレームワーク。DeepStream より手軽に始められる。
- [cosmo-wander-ai/cosmo-edge](https://github.com/cosmo-wander-ai/cosmo-edge) ![GitHub stars](https://img.shields.io/github/stars/cosmo-wander-ai/cosmo-edge?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/cosmo-wander-ai/cosmo-edge?style=flat) ![GitHub forks](https://img.shields.io/github/forks/cosmo-wander-ai/cosmo-edge?style=flat) - Sophon・Rockchip RKNN・x86 で映像解析とオンデバイス VLM を動かす C++ エッジエンジン。ビジュアルな処理フロー編集付き。
- [roboflow/supervision](https://github.com/roboflow/supervision) ![GitHub stars](https://img.shields.io/github/stars/roboflow/supervision?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/roboflow/supervision?style=flat) ![GitHub forks](https://img.shields.io/github/forks/roboflow/supervision?style=flat) - 再利用できる CV 部品集（ゾーン、ライン通過カウント、追跡、滞留時間）。サイクルタイムや人・モノの流れの計測に便利。
- [roboflow/inference](https://github.com/roboflow/inference) ![GitHub stars](https://img.shields.io/github/stars/roboflow/inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/roboflow/inference?style=flat) ![GitHub forks](https://img.shields.io/github/forks/roboflow/inference?style=flat) - PC やエッジ機器を、カメラ映像向けワークフロー付きの推論サーバーにする。
- [dusty-nv/jetson-inference](https://github.com/dusty-nv/jetson-inference) ![GitHub stars](https://img.shields.io/github/stars/dusty-nv/jetson-inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2019%2F06%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/dusty-nv/jetson-inference?style=flat) ![GitHub forks](https://img.shields.io/github/forks/dusty-nv/jetson-inference?style=flat) - NVIDIA Jetson 上で TensorRT による画像認識を動かすためのガイドとライブラリ。

---

## 外観検査・異常検知

品質は工程で作り込む。不良を発生した場所で捉え、品質イベントとして上位に返すための道具です。

- [open-edge-platform/anomalib](https://github.com/open-edge-platform/anomalib) ![GitHub stars](https://img.shields.io/github/stars/open-edge-platform/anomalib?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-edge-platform/anomalib?style=flat) ![GitHub forks](https://img.shields.io/github/forks/open-edge-platform/anomalib?style=flat) - 外観異常検知の定番ライブラリ。良品画像だけで学習でき、エッジ向け（OpenVINO）に書き出せる。
- [open-edge-platform/edge-ai-suites](https://github.com/open-edge-platform/edge-ai-suites) ![GitHub stars](https://img.shields.io/github/stars/open-edge-platform/edge-ai-suites?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-edge-platform/edge-ai-suites?style=flat) ![GitHub forks](https://img.shields.io/github/forks/open-edge-platform/edge-ai-suites?style=flat) - Intel のエッジ AI サンプル集。Manufacturing AI Suite（溶接ポロシティ、パレット欠陥、PCB 異常、保護具検出など）を含む。
- [Yanhui-Lee/IAD-R1](https://github.com/Yanhui-Lee/IAD-R1) ![GitHub stars](https://img.shields.io/github/stars/Yanhui-Lee/IAD-R1?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Yanhui-Lee/IAD-R1?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Yanhui-Lee/IAD-R1?style=flat) - 産業異常検知に向けて VLM を後学習で強化するフレームワーク（研究コード）。
- [karakurai/visual_inspection](https://github.com/karakurai/visual_inspection) ![GitHub stars](https://img.shields.io/github/stars/karakurai/visual_inspection?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F02%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/karakurai/visual_inspection?style=flat) ![GitHub forks](https://img.shields.io/github/forks/karakurai/visual_inspection?style=flat) - GUI 付きのデスクトップ外観検査アプリ（Windows／Linux／macOS）。日本発。
- [DeepKnowledge1/AnomaVision](https://github.com/DeepKnowledge1/AnomaVision) ![GitHub stars](https://img.shields.io/github/stars/DeepKnowledge1/AnomaVision?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/DeepKnowledge1/AnomaVision?style=flat) ![GitHub forks](https://img.shields.io/github/forks/DeepKnowledge1/AnomaVision?style=flat) - 正常画像からの異常検知（PaDiM、軽量 PatchCore）。ONNX／OpenVINO でエッジに展開。
- [Robopipe/Studio](https://github.com/Robopipe/Studio) ![GitHub stars](https://img.shields.io/github/stars/Robopipe/Studio?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Robopipe/Studio?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Robopipe/Studio?style=flat) - エッジ演算カメラ（Luxonis）と PLC を連携させた欠陥検出。
- [ChrnyaevEK/open-aoi](https://github.com/ChrnyaevEK/open-aoi) ![GitHub stars](https://img.shields.io/github/stars/ChrnyaevEK/open-aoi?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F05%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ChrnyaevEK/open-aoi?style=flat) ![GitHub forks](https://img.shields.io/github/forks/ChrnyaevEK/open-aoi?style=flat) - GUI 付きの自動光学検査（AOI）。ROS ベース（最終更新 2024 年）。
- [roboflow/rf-detr](https://github.com/roboflow/rf-detr) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/roboflow/rf-detr?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/roboflow/rf-detr?style=flat) ![GitHub forks](https://img.shields.io/github/forks/roboflow/rf-detr?style=flat) - Roboflow のリアルタイム物体検出・セグメンテーションモデル（ICLR 2026）。部品・欠陥・工具など少量の独自データでのファインチューニング向けに設計。

---

## 作業分析（動作・手順・姿勢）

カメラによる現場カイゼンの中心。作業を要素作業に分け、サイクルタイムを測り、標準作業との違い（抜け・順序違い）を見つけ、作業姿勢を評価します。

- [open-mmlab/mmaction2](https://github.com/open-mmlab/mmaction2) ![GitHub stars](https://img.shields.io/github/stars/open-mmlab/mmaction2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F10%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-mmlab/mmaction2?style=flat) ![GitHub forks](https://img.shields.io/github/forks/open-mmlab/mmaction2?style=flat) - 映像理解ツールボックス。動作認識、時間方向の動作区間検出、時空間検出。
- [open-mmlab/mmpose](https://github.com/open-mmlab/mmpose) ![GitHub stars](https://img.shields.io/github/stars/open-mmlab/mmpose?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F07%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-mmlab/mmpose?style=flat) ![GitHub forks](https://img.shields.io/github/forks/open-mmlab/mmpose?style=flat) - 姿勢推定ツールボックス。エルゴノミクス評価や手・体の動作分析の土台。
- [Yuhan-Shen/ProTAS](https://github.com/Yuhan-Shen/ProTAS) ![GitHub stars](https://img.shields.io/github/stars/Yuhan-Shen/ProTAS?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Yuhan-Shen/ProTAS?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Yuhan-Shen/ProTAS?style=flat) - 手順作業映像のオンライン動作セグメンテーション。作業をリアルタイムに手順単位へ分割。
- [robert80203/EgoPER_official](https://github.com/robert80203/EgoPER_official) ![GitHub stars](https://img.shields.io/github/stars/robert80203/EgoPER_official?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/robert80203/EgoPER_official?style=flat) ![GitHub forks](https://img.shields.io/github/forks/robert80203/EgoPER_official?style=flat) - 手順作業映像のエラー検出。手順の誤り・抜けを見つける（AI によるポカヨケに近い）。
- [TimSchoonbeek/IndustReal](https://github.com/TimSchoonbeek/IndustReal) ![GitHub stars](https://img.shields.io/github/stars/TimSchoonbeek/IndustReal?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/TimSchoonbeek/IndustReal?style=flat) ![GitHub forks](https://img.shields.io/github/forks/TimSchoonbeek/IndustReal?style=flat) - IndustReal：組立作業の手順認識データセットとコード。実行ミスも含む（WACV 2024）。
- [alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN](https://github.com/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN) ![GitHub stars](https://img.shields.io/github/stars/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN?style=flat) ![GitHub forks](https://img.shields.io/github/forks/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN?style=flat) - グラフ畳み込みネットワークによる手作業組立の手動作認識。
- [z1oong/Building-Egocentric-Procedural-AI-Assistant](https://github.com/z1oong/Building-Egocentric-Procedural-AI-Assistant) ![GitHub stars](https://img.shields.io/github/stars/z1oong/Building-Egocentric-Procedural-AI-Assistant?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/z1oong/Building-Egocentric-Procedural-AI-Assistant?style=flat) ![GitHub forks](https://img.shields.io/github/forks/z1oong/Building-Egocentric-Procedural-AI-Assistant?style=flat) - 作業者視点の映像を見て手順を支援する AI アシスタントの手法・ベンチマーク・課題のまとめ。

---

## 安全・現場モニタリング

既存カメラを安全に活かす。保護具、立入禁止エリア、不安全行動、監視カメラ映像への質問応答。

- [securade/hub](https://github.com/securade/hub) ![GitHub stars](https://img.shields.io/github/stars/securade/hub?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/securade/hub?style=flat) ![GitHub forks](https://img.shields.io/github/forks/securade/hub?style=flat) - 既存の監視カメラにつなぐ生成 AI エッジ安全監視プラットフォーム（AGPL-3.0）。
- [securade/sentinel](https://github.com/securade/sentinel) ![GitHub stars](https://img.shields.io/github/stars/securade/sentinel?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/securade/sentinel?style=flat) ![GitHub forks](https://img.shields.io/github/forks/securade/sentinel?style=flat) - 既存の監視カメラ映像に対する質問応答と映像キャプション生成。
- [ZijianWang-ZW/PPE_detection](https://github.com/ZijianWang-ZW/PPE_detection) ![GitHub stars](https://img.shields.io/github/stars/ZijianWang-ZW/PPE_detection?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ZijianWang-ZW/PPE_detection?style=flat) ![GitHub forks](https://img.shields.io/github/forks/ZijianWang-ZW/PPE_detection?style=flat) - YOLO によるリアルタイム保護具検出と公開データセット。
- [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/blakeblackshear/frigate?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/blakeblackshear/frigate?style=flat) ![GitHub forks](https://img.shields.io/github/forks/blakeblackshear/frigate?style=flat) - IP カメラでリアルタイムのローカル物体検出・ゾーン設定・MQTT イベント通知ができるセルフホスト型 NVR。VLM を足す前に既存 CCTV の録画とタグ付けを始める実用的な手段。

---

## 製造オントロジー・ナレッジグラフ

カメラのイベントを、ライン・工程・設備・製品・作業者の役割・標準・KPI に結びつける共通語彙。これがないと映像の気づきが現場止まりになり、経営まで積み上がりません。

- [digitaltwinconsortium/ManufacturingOntologies](https://github.com/digitaltwinconsortium/ManufacturingOntologies) ![GitHub stars](https://img.shields.io/github/stars/digitaltwinconsortium/ManufacturingOntologies?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/digitaltwinconsortium/ManufacturingOntologies?style=flat) ![GitHub forks](https://img.shields.io/github/forks/digitaltwinconsortium/ManufacturingOntologies?style=flat) - Digital Twin Consortium による製造オントロジーの参照実装（OPC UA、ISA-95 系）。最初に見るべきもの。
- [kmanditereza/manufacturing-ontology-neo4j](https://github.com/kmanditereza/manufacturing-ontology-neo4j) ![GitHub stars](https://img.shields.io/github/stars/kmanditereza/manufacturing-ontology-neo4j?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kmanditereza/manufacturing-ontology-neo4j?style=flat) ![GitHub forks](https://img.shields.io/github/forks/kmanditereza/manufacturing-ontology-neo4j?style=flat) - Neo4j 用の製造オントロジー。共通部分と、生産・品質・保全・在庫・エネルギーの各ドメイン。小さく試しやすい。
- [DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin](https://github.com/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin) ![GitHub stars](https://img.shields.io/github/stars/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin?style=flat) ![GitHub forks](https://img.shields.io/github/forks/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin?style=flat) - 3D デジタルツインを支える製造オントロジーとナレッジグラフ。
- [sustainable-processes/KG4DT](https://github.com/sustainable-processes/KG4DT) ![GitHub stars](https://img.shields.io/github/stars/sustainable-processes/KG4DT?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sustainable-processes/KG4DT?style=flat) ![GitHub forks](https://img.shields.io/github/forks/sustainable-processes/KG4DT?style=flat) - デジタルツイン向けのナレッジグラフフレームワーク。ルール推論や LLM 利用のエージェント付き（プロセス産業向け）。
- [trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph) ![GitHub stars](https://img.shields.io/github/stars/trustgraph-ai/trustgraph?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/trustgraph-ai/trustgraph?style=flat) ![GitHub forks](https://img.shields.io/github/forks/trustgraph-ai/trustgraph?style=flat) - AI エージェントのためのオープンソースのオントロジー実行基盤（汎用）。
- [protegeproject/protege](https://github.com/protegeproject/protege) ![GitHub stars](https://img.shields.io/github/stars/protegeproject/protege?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F03%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/protegeproject/protege?style=flat) ![GitHub forks](https://img.shields.io/github/forks/protegeproject/protege?style=flat) - OWL オントロジー編集の定番デスクトップツール Protégé。
- [renjithk4/AssemAI](https://github.com/renjithk4/AssemAI) ![GitHub stars](https://img.shields.io/github/stars/renjithk4/AssemAI?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/renjithk4/AssemAI?style=flat) ![GitHub forks](https://img.shields.io/github/forks/renjithk4/AssemAI?style=flat) - プロセスオントロジーを使って結果を利用者に説明する、組立ラインの異常検知（論文コード）。

---

## デジタルツイン・アセットモデル

設備やラインの標準モデル。イベント・KPI・シミュレーションが同じアセットを指すようにします。

- [eclipse-basyx/basyx-python-sdk](https://github.com/eclipse-basyx/basyx-python-sdk) ![GitHub stars](https://img.shields.io/github/stars/eclipse-basyx/basyx-python-sdk?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/eclipse-basyx/basyx-python-sdk?style=flat) ![GitHub forks](https://img.shields.io/github/forks/eclipse-basyx/basyx-python-sdk?style=flat) - Industry 4.0 のデジタルツイン標準 Asset Administration Shell（AAS）の Python SDK。
- [eclipse-basyx/basyx-java-server-sdk](https://github.com/eclipse-basyx/basyx-java-server-sdk) ![GitHub stars](https://img.shields.io/github/stars/eclipse-basyx/basyx-java-server-sdk?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/eclipse-basyx/basyx-java-server-sdk?style=flat) ![GitHub forks](https://img.shields.io/github/forks/eclipse-basyx/basyx-java-server-sdk?style=flat) - AAS のリポジトリやレジストリを動かす Java サーバー群。
- [Jayaragul/twinops](https://github.com/Jayaragul/twinops) ![GitHub stars](https://img.shields.io/github/stars/Jayaragul/twinops?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Jayaragul/twinops?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Jayaragul/twinops?style=flat) - ブラウザで動くデジタルツインスタジオ。ラインを描いて再生するとボトルネックが見える。

---

## 産業接続（OPC UA／MQTT）

設備の信号（サイクル開始・停止、アラーム、カウント）を取り込み、カメラのイベントと同じ時間軸でそろえるための接続層です。

- [node-opcua/node-opcua](https://github.com/node-opcua/node-opcua) ![GitHub stars](https://img.shields.io/github/stars/node-opcua/node-opcua?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/node-opcua/node-opcua?style=flat) ![GitHub forks](https://img.shields.io/github/forks/node-opcua/node-opcua?style=flat) - TypeScript／Node.js による OPC UA クライアントとサーバー。
- [FreeOpcUa/opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) ![GitHub stars](https://img.shields.io/github/stars/FreeOpcUa/opcua-asyncio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/FreeOpcUa/opcua-asyncio?style=flat) ![GitHub forks](https://img.shields.io/github/forks/FreeOpcUa/opcua-asyncio?style=flat) - Python（asyncio）用の OPC UA ライブラリ。
- [emqx/neuron](https://github.com/emqx/neuron) ![GitHub stars](https://img.shields.io/github/stars/emqx/neuron?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/emqx/neuron?style=flat) ![GitHub forks](https://img.shields.io/github/forks/emqx/neuron?style=flat) - 産業用接続サーバー。PLC やフィールドバスのプロトコルを MQTT に変換。

---

## MES・OEE・現場記録

生産・品質・停止の記録の置き場所。カメラで見つけたことを書き戻す先です。

- [crbnos/carbon](https://github.com/crbnos/carbon) ![GitHub stars](https://img.shields.io/github/stars/crbnos/carbon?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/crbnos/carbon?style=flat) ![GitHub forks](https://img.shields.io/github/forks/crbnos/carbon?style=flat) - オープンソースの製造業向け ERP・MES・QMS。現場実績、品質、ロット／シリアル追跡。
- [Mes-Open/OpenMes](https://github.com/Mes-Open/OpenMes) ![GitHub stars](https://img.shields.io/github/stars/Mes-Open/OpenMes?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Mes-Open/OpenMes?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Mes-Open/OpenMes?style=flat) - 中小製造業向けのオープンソース MES。生産計画、現場実績、OEE（AGPL-3.0）。
- [sharp-007/ChatBI_OEE](https://github.com/sharp-007/ChatBI_OEE) ![GitHub stars](https://img.shields.io/github/stars/sharp-007/ChatBI_OEE?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sharp-007/ChatBI_OEE?style=flat) ![GitHub forks](https://img.shields.io/github/forks/sharp-007/ChatBI_OEE?style=flat) - 対話型 AI 分析付きの OEE ダッシュボード（中国語）。

---

## 産業AIエージェント・ナレッジ検索

オントロジー・イベント履歴・文書を読み、経営と現場の両方の問いに答えるエージェント。

- [aitomatic/openssa](https://github.com/aitomatic/openssa) ![GitHub stars](https://img.shields.io/github/stars/aitomatic/openssa?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F01%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/aitomatic/openssa?style=flat) ![GitHub forks](https://img.shields.io/github/forks/aitomatic/openssa?style=flat) - 産業の問題解決のための、ドメイン知識を使うニューロシンボリックな小型専門エージェント。
- [iduyuhe/zhiyan-evolviq](https://github.com/iduyuhe/zhiyan-evolviq) ![GitHub stars](https://img.shields.io/github/stars/iduyuhe/zhiyan-evolviq?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/iduyuhe/zhiyan-evolviq?style=flat) ![GitHub forks](https://img.shields.io/github/forks/iduyuhe/zhiyan-evolviq?style=flat) - ライン・管理・サプライチェーンの 3 層に 25 のエージェントを持つ産業エージェント基盤（OEE、品質追跡、予知保全など）。MCP、OPC UA／Modbus／MQTT、Neo4j ナレッジグラフ（中国語）。
- [microsoft/PIKE-RAG](https://github.com/microsoft/PIKE-RAG) ![GitHub stars](https://img.shields.io/github/stars/microsoft/PIKE-RAG?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F01%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/microsoft/PIKE-RAG?style=flat) ![GitHub forks](https://img.shields.io/github/forks/microsoft/PIKE-RAG?style=flat) - 産業ドメイン向けの専門知識・推論拡張型 RAG（アーカイブ済み）。

---

## リーン・カイゼン支援AI

気づきを問題解決につなげるエージェントやスキル。なぜなぜ分析、A3 報告書、TBP（トヨタ式問題解決）のコーチング。

- [awesome-skills/5-whys-skill](https://github.com/awesome-skills/5-whys-skill) ![GitHub stars](https://img.shields.io/github/stars/awesome-skills/5-whys-skill?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/awesome-skills/5-whys-skill?style=flat) ![GitHub forks](https://img.shields.io/github/forks/awesome-skills/5-whys-skill?style=flat) - トヨタ生産方式に基づくなぜなぜ分析の Claude Code スキル。
- [artsmalley/skills](https://github.com/artsmalley/skills) ![GitHub stars](https://img.shields.io/github/stars/artsmalley/skills?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/artsmalley/skills?style=flat) ![GitHub forks](https://img.shields.io/github/forks/artsmalley/skills?style=flat) - Art Smalley によるリーン思考・TPS 手法のエージェントスキル。まず TBP 問題解決コーチングから。
- [manojsurapaneni/manufacturing-ops-skills](https://github.com/manojsurapaneni/manufacturing-ops-skills) ![GitHub stars](https://img.shields.io/github/stars/manojsurapaneni/manufacturing-ops-skills?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/manojsurapaneni/manufacturing-ops-skills?style=flat) ![GitHub forks](https://img.shields.io/github/forks/manojsurapaneni/manufacturing-ops-skills?style=flat) - トヨタ式 A3 報告書を数秒で下書きする AI ツール。製造部門の責任者が作成。
- [hypergraphdev/abs-skills](https://github.com/hypergraphdev/abs-skills) ![GitHub stars](https://img.shields.io/github/stars/hypergraphdev/abs-skills?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/hypergraphdev/abs-skills?style=flat) ![GitHub forks](https://img.shields.io/github/forks/hypergraphdev/abs-skills?style=flat) - リーン・オペレーショナルエクセレンスの手法を出典付きで扱い、業務診断を行うエージェントスキル。
- [nealwidener/monozukuri](https://github.com/nealwidener/monozukuri) ![GitHub stars](https://img.shields.io/github/stars/nealwidener/monozukuri?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/nealwidener/monozukuri?style=flat) ![GitHub forks](https://img.shields.io/github/forks/nealwidener/monozukuri?style=flat) - デミング・大野耐一・新郷重夫・ジュランなど 13 人のリーン・品質の視点から助言する AI。

---

## データセット・ベンチマーク

- [Egocentric-10K (Hugging Face)](https://huggingface.co/datasets/builddotai/Egocentric-10K) - 実際の工場だけで撮影された大規模な作業者視点映像データセット。作業分析や VLM の評価に使える（Apache-2.0、利用申請あり）。
- [jam-cc/MMAD](https://github.com/jam-cc/MMAD) ![GitHub stars](https://img.shields.io/github/stars/jam-cc/MMAD?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/jam-cc/MMAD?style=flat) ![GitHub forks](https://img.shields.io/github/forks/jam-cc/MMAD?style=flat) - 産業異常検知におけるマルチモーダル LLM のベンチマーク（ICLR 2025）。
- [MVTec AD](https://www.mvtec.com/company/research/datasets/mvtec-ad) - 教師なし産業異常検知の標準ベンチマークデータセット。

---

## 論文（オントロジー × 映像 × エージェント）

このリストの各層をつなぐ研究です。上で記載したもの以外は、コードは見つかっていません。

- [The Semantic Training Gap: Ontology-Grounded Tool Architectures for Industrial AI Agent Systems](https://arxiv.org/abs/2605.11234) - オントロジーに基づく産業 AI エージェントのツール設計。
- [Template-as-Ontology: Configurable Synthetic Data Infrastructure for Cross-Domain Manufacturing AI Validation](https://arxiv.org/abs/2605.11259) - オントロジーのテンプレートから製造業の合成データを作り、AI を検証する。
- [FacProcessTwin: An LLM-Based System for Process Twin Development](https://arxiv.org/abs/2606.17666) - LLM でプラント文書からプロセスツインを作り、稼働中の OPC UA サーバーに結びつける。
- [Towards cognitive manufacturing: integrating ontologies, digital twins, and large language models for industrial systems](https://research.aalto.fi/en/publications/towards-cognitive-manufacturing-integrating-ontologies-digital-tw/) - オントロジー・デジタルツイン・LLM の統合に関する博士論文（アールト大学）。
- [AssemAI: Interpretable Image-Based Anomaly Detection for Manufacturing Pipelines](https://arxiv.org/abs/2408.02181) - プロセスオントロジーで説明を付ける組立ラインの異常検知。コードは上の AssemAI。

---

## 関連リスト

- [M-3LAB/awesome-industrial-anomaly-detection](https://github.com/M-3LAB/awesome-industrial-anomaly-detection) ![GitHub stars](https://img.shields.io/github/stars/M-3LAB/awesome-industrial-anomaly-detection?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/M-3LAB/awesome-industrial-anomaly-detection?style=flat) ![GitHub forks](https://img.shields.io/github/forks/M-3LAB/awesome-industrial-anomaly-detection?style=flat) - 産業画像の異常・欠陥検知の論文とデータセット。
- [jonathanwvd/awesome-industrial-datasets](https://github.com/jonathanwvd/awesome-industrial-datasets) ![GitHub stars](https://img.shields.io/github/stars/jonathanwvd/awesome-industrial-datasets?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/jonathanwvd/awesome-industrial-datasets?style=flat) ![GitHub forks](https://img.shields.io/github/forks/jonathanwvd/awesome-industrial-datasets?style=flat) - 公開されている産業データセット。
- [jinwchoi/awesome-action-recognition](https://github.com/jinwchoi/awesome-action-recognition) ![GitHub stars](https://img.shields.io/github/stars/jinwchoi/awesome-action-recognition?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/jinwchoi/awesome-action-recognition?style=flat) ![GitHub forks](https://img.shields.io/github/forks/jinwchoi/awesome-action-recognition?style=flat) - 動作認識のリソース。
- [HighFiveDetroit/awesome-industrial](https://github.com/HighFiveDetroit/awesome-industrial) ![GitHub stars](https://img.shields.io/github/stars/HighFiveDetroit/awesome-industrial?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/HighFiveDetroit/awesome-industrial?style=flat) ![GitHub forks](https://img.shields.io/github/forks/HighFiveDetroit/awesome-industrial?style=flat) - Industry 4.0 の研究・イベント・OSS（2021 年以降更新なし）。
- [fendouai/awesome-embodied-ai](https://github.com/fendouai/awesome-embodied-ai) ![GitHub stars](https://img.shields.io/github/stars/fendouai/awesome-embodied-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/fendouai/awesome-embodied-ai?style=flat) ![GitHub forks](https://img.shields.io/github/forks/fendouai/awesome-embodied-ai?style=flat) - ロボットハードウェア、シミュレーション、学習用データセット、マニピュレーションのベンチマークをまとめたリソース集。

---

## おすすめの組み合わせ

| 目的 | カメラと AI | 意味付け（オントロジー） | アクション |
|---|---|---|---|
| 1 工程から小さく始める | supervision + anomalib または mmaction2 | kmanditereza/manufacturing-ontology-neo4j | 5-whys-skill／A3 下書き |
| ライン単位のカイゼン（サイクルタイム、手順ミス） | DeepStream または Savant + ProTAS／EgoPER + mmpose | ManufacturingOntologies、標準作業を手順として定義 | OpenMES／carbon で OEE 管理 |
| どのカメラにも言葉で質問する | NVIDIA VSS + Cosmos-Reason2 | ManufacturingOntologies + AAS（BaSyx） | エージェントが映像クリップへのリンク付きで回答 |
| 全社への積み上げ | 上記すべて + OPC UA の設備信号 | 工場をまたぐ共通オントロジー | 産業エージェントが KPI とカイゼン状況を経営に報告 |

---

## コントリビューション

リソースの追加、リンク切れの修正、カテゴリの提案など、プルリクエストを歓迎します。

できるだけ **公式／プロジェクトの耐久性のある URL**、短い説明、活発にメンテナンスされているプロジェクトを優先してください。GitHub プロジェクトには ⭐ スターバッジを付け、寛容でないライセンスの場合はその旨を記載してください。可能であれば `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) がメンテナンスしている厳選リスト：

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
