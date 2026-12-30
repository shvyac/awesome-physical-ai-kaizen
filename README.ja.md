# Awesome Physical AI Kaizen（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | 日本語

**製造業のカメラ連動フィジカル AI** を **オントロジー・ナレッジグラフ** でつなぎ、現場のカメラが見たことを **ライン単位のカイゼン** に活かし、さらに **全社の経営管理**（KPI・品質・安全）まで積み上げる——そして経営の目標を各ラインまで落とし込む——ためのオープンソースツールの厳選リストです。

**発見・学習用のリストです。** この流れ全体を 1 つでカバーする OSS はまだありません。下のカテゴリは、組み合わせて使う「層」です。新しいプロジェクトや研究コードも多いため、ライセンス（AGPL や独自ライセンスもあります）と成熟度を確認してください。また、導入前にカメラ映像の使い方を作業者・労働者代表と合意してください。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。fork バッジは GitHub のフォーク数をリアルタイム表示します(shields.io)。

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

- [nvidia-cosmos/cosmos-reason2](https://github.com/nvidia-cosmos/cosmos-reason2) ![](https://shvyac.github.io/b/nvidia-cosmos/cosmos-reason2.svg) - フィジカルAI向けのオープンな推論VLM。映像に対する物理的な常識と段階的な推論。NVIDIA VSS やエッジ検査エージェントで利用。
- [nvidia-cosmos/cosmos-reason1](https://github.com/nvidia-cosmos/cosmos-reason1) ![](https://shvyac.github.io/b/nvidia-cosmos/cosmos-reason1.svg) - Cosmos-Reason の前世代。Reason2 が載らないハードウェアで選択肢になる。
- [OpenGVLab/InternVideo](https://github.com/OpenGVLab/InternVideo) ![](https://shvyac.github.io/b/OpenGVLab/InternVideo.svg) - 映像理解・検索・キャプション生成のための映像基盤モデル。
- [QwenLM/Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) ![](https://shvyac.github.io/b/QwenLM/Qwen3-VL.svg) - オープンウェイトのマルチモーダル LLM シリーズ（Qwen3-VL）。長時間動画の理解と秒単位の時間グラウンディングに対応し、現場映像の説明・質問応答に使える汎用 VLM。

---

## カメラ映像解析パイプライン

多数のカメラ映像を受け取り、検出・追跡・VLM 処理を行い、時刻付きのイベントを出力するフレームワーク。現場カメラを他のシステムにつなぐ背骨です。

- [NVIDIA-AI-Blueprints/video-search-and-summarization](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization) ![](https://shvyac.github.io/b/NVIDIA-AI-Blueprints/video-search-and-summarization.svg) - NVIDIA VSS ブループリント。ライブ映像・録画を自然言語で検索・要約・Q&A する映像エージェント（VLM + RAG）。カメラ連動 AI の最有力な出発点。
- [NVIDIA/metropolis-nim-workflows](https://github.com/NVIDIA/metropolis-nim-workflows) ![](https://shvyac.github.io/b/NVIDIA/metropolis-nim-workflows.svg) - NIM マイクロサービス（VLM・検出・検索）で映像エージェントを作る参照ワークフロー集。
- [NVIDIA/DeepStream](https://github.com/NVIDIA/DeepStream) ![](https://shvyac.github.io/b/NVIDIA/DeepStream.svg) - DeepStream SDK のモノレポ。GPU で多カメラ・多センサーのリアルタイム解析パイプラインを構築。
- [NVIDIA-AI-IOT/deepstream_python_apps](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps) ![](https://shvyac.github.io/b/NVIDIA-AI-IOT/deepstream_python_apps.svg) - DeepStream の Python バインディングとサンプルアプリ。
- [insight-platform/Savant](https://github.com/insight-platform/Savant) ![](https://shvyac.github.io/b/insight-platform/Savant.svg) - DeepStream の上に作られた、必要な機能がそろった Python 映像解析フレームワーク。
- [sherlockchou86/VideoPipe](https://github.com/sherlockchou86/VideoPipe) ![](https://shvyac.github.io/b/sherlockchou86/VideoPipe.svg) - CV モデルとマルチモーダル LLM を組み合わせるクロスプラットフォームの映像構造化フレームワーク。DeepStream より手軽に始められる。
- [cosmo-wander-ai/cosmo-edge](https://github.com/cosmo-wander-ai/cosmo-edge) ![](https://shvyac.github.io/b/cosmo-wander-ai/cosmo-edge.svg) - Sophon・Rockchip RKNN・x86 で映像解析とオンデバイス VLM を動かす C++ エッジエンジン。ビジュアルな処理フロー編集付き。
- [roboflow/supervision](https://github.com/roboflow/supervision) ![](https://shvyac.github.io/b/roboflow/supervision.svg) - 再利用できる CV 部品集（ゾーン、ライン通過カウント、追跡、滞留時間）。サイクルタイムや人・モノの流れの計測に便利。
- [roboflow/inference](https://github.com/roboflow/inference) ![](https://shvyac.github.io/b/roboflow/inference.svg) - PC やエッジ機器を、カメラ映像向けワークフロー付きの推論サーバーにする。
- [dusty-nv/jetson-inference](https://github.com/dusty-nv/jetson-inference) ![](https://shvyac.github.io/b/dusty-nv/jetson-inference.svg) - NVIDIA Jetson 上で TensorRT による画像認識を動かすためのガイドとライブラリ。

---

## 外観検査・異常検知

品質は工程で作り込む。不良を発生した場所で捉え、品質イベントとして上位に返すための道具です。

- [open-edge-platform/anomalib](https://github.com/open-edge-platform/anomalib) ![](https://shvyac.github.io/b/open-edge-platform/anomalib.svg) - 外観異常検知の定番ライブラリ。良品画像だけで学習でき、エッジ向け（OpenVINO）に書き出せる。
- [open-edge-platform/edge-ai-suites](https://github.com/open-edge-platform/edge-ai-suites) ![](https://shvyac.github.io/b/open-edge-platform/edge-ai-suites.svg) - Intel のエッジ AI サンプル集。Manufacturing AI Suite（溶接ポロシティ、パレット欠陥、PCB 異常、保護具検出など）を含む。
- [Yanhui-Lee/IAD-R1](https://github.com/Yanhui-Lee/IAD-R1) ![](https://shvyac.github.io/b/Yanhui-Lee/IAD-R1.svg) - 産業異常検知に向けて VLM を後学習で強化するフレームワーク（研究コード）。
- [karakurai/visual_inspection](https://github.com/karakurai/visual_inspection) ![](https://shvyac.github.io/b/karakurai/visual_inspection.svg) - GUI 付きのデスクトップ外観検査アプリ（Windows／Linux／macOS）。日本発。
- [DeepKnowledge1/AnomaVision](https://github.com/DeepKnowledge1/AnomaVision) ![](https://shvyac.github.io/b/DeepKnowledge1/AnomaVision.svg) - 正常画像からの異常検知（PaDiM、軽量 PatchCore）。ONNX／OpenVINO でエッジに展開。
- [Robopipe/Studio](https://github.com/Robopipe/Studio) ![](https://shvyac.github.io/b/Robopipe/Studio.svg) - エッジ演算カメラ（Luxonis）と PLC を連携させた欠陥検出。
- [ChrnyaevEK/open-aoi](https://github.com/ChrnyaevEK/open-aoi) ![](https://shvyac.github.io/b/ChrnyaevEK/open-aoi.svg) - GUI 付きの自動光学検査（AOI）。ROS ベース（最終更新 2024 年）。
- [roboflow/rf-detr](https://github.com/roboflow/rf-detr) ![](https://shvyac.github.io/b/roboflow/rf-detr.svg) - Roboflow のリアルタイム物体検出・セグメンテーションモデル（ICLR 2026）。部品・欠陥・工具など少量の独自データでのファインチューニング向けに設計。

---

## 作業分析（動作・手順・姿勢）

カメラによる現場カイゼンの中心。作業を要素作業に分け、サイクルタイムを測り、標準作業との違い（抜け・順序違い）を見つけ、作業姿勢を評価します。

- [open-mmlab/mmaction2](https://github.com/open-mmlab/mmaction2) ![](https://shvyac.github.io/b/open-mmlab/mmaction2.svg) - 映像理解ツールボックス。動作認識、時間方向の動作区間検出、時空間検出。
- [open-mmlab/mmpose](https://github.com/open-mmlab/mmpose) ![](https://shvyac.github.io/b/open-mmlab/mmpose.svg) - 姿勢推定ツールボックス。エルゴノミクス評価や手・体の動作分析の土台。
- [Yuhan-Shen/ProTAS](https://github.com/Yuhan-Shen/ProTAS) ![](https://shvyac.github.io/b/Yuhan-Shen/ProTAS.svg) - 手順作業映像のオンライン動作セグメンテーション。作業をリアルタイムに手順単位へ分割。
- [robert80203/EgoPER_official](https://github.com/robert80203/EgoPER_official) ![](https://shvyac.github.io/b/robert80203/EgoPER_official.svg) - 手順作業映像のエラー検出。手順の誤り・抜けを見つける（AI によるポカヨケに近い）。
- [TimSchoonbeek/IndustReal](https://github.com/TimSchoonbeek/IndustReal) ![](https://shvyac.github.io/b/TimSchoonbeek/IndustReal.svg) - IndustReal：組立作業の手順認識データセットとコード。実行ミスも含む（WACV 2024）。
- [alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN](https://github.com/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN) ![](https://shvyac.github.io/b/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN.svg) - グラフ畳み込みネットワークによる手作業組立の手動作認識。
- [z1oong/Building-Egocentric-Procedural-AI-Assistant](https://github.com/z1oong/Building-Egocentric-Procedural-AI-Assistant) ![](https://shvyac.github.io/b/z1oong/Building-Egocentric-Procedural-AI-Assistant.svg) - 作業者視点の映像を見て手順を支援する AI アシスタントの手法・ベンチマーク・課題のまとめ。

---

## 安全・現場モニタリング

既存カメラを安全に活かす。保護具、立入禁止エリア、不安全行動、監視カメラ映像への質問応答。

- [securade/hub](https://github.com/securade/hub) ![](https://shvyac.github.io/b/securade/hub.svg) - 既存の監視カメラにつなぐ生成 AI エッジ安全監視プラットフォーム（AGPL-3.0）。
- [securade/sentinel](https://github.com/securade/sentinel) ![](https://shvyac.github.io/b/securade/sentinel.svg) - 既存の監視カメラ映像に対する質問応答と映像キャプション生成。
- [ZijianWang-ZW/PPE_detection](https://github.com/ZijianWang-ZW/PPE_detection) ![](https://shvyac.github.io/b/ZijianWang-ZW/PPE_detection.svg) - YOLO によるリアルタイム保護具検出と公開データセット。
- [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ![](https://shvyac.github.io/b/blakeblackshear/frigate.svg) - IP カメラでリアルタイムのローカル物体検出・ゾーン設定・MQTT イベント通知ができるセルフホスト型 NVR。VLM を足す前に既存 CCTV の録画とタグ付けを始める実用的な手段。

---

## 製造オントロジー・ナレッジグラフ

カメラのイベントを、ライン・工程・設備・製品・作業者の役割・標準・KPI に結びつける共通語彙。これがないと映像の気づきが現場止まりになり、経営まで積み上がりません。

- [digitaltwinconsortium/ManufacturingOntologies](https://github.com/digitaltwinconsortium/ManufacturingOntologies) ![](https://shvyac.github.io/b/digitaltwinconsortium/ManufacturingOntologies.svg) - Digital Twin Consortium による製造オントロジーの参照実装（OPC UA、ISA-95 系）。最初に見るべきもの。
- [kmanditereza/manufacturing-ontology-neo4j](https://github.com/kmanditereza/manufacturing-ontology-neo4j) ![](https://shvyac.github.io/b/kmanditereza/manufacturing-ontology-neo4j.svg) - Neo4j 用の製造オントロジー。共通部分と、生産・品質・保全・在庫・エネルギーの各ドメイン。小さく試しやすい。
- [DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin](https://github.com/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin) ![](https://shvyac.github.io/b/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin.svg) - 3D デジタルツインを支える製造オントロジーとナレッジグラフ。
- [sustainable-processes/KG4DT](https://github.com/sustainable-processes/KG4DT) ![](https://shvyac.github.io/b/sustainable-processes/KG4DT.svg) - デジタルツイン向けのナレッジグラフフレームワーク。ルール推論や LLM 利用のエージェント付き（プロセス産業向け）。
- [trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph) ![](https://shvyac.github.io/b/trustgraph-ai/trustgraph.svg) - AI エージェントのためのオープンソースのオントロジー実行基盤（汎用）。
- [protegeproject/protege](https://github.com/protegeproject/protege) ![](https://shvyac.github.io/b/protegeproject/protege.svg) - OWL オントロジー編集の定番デスクトップツール Protégé。
- [renjithk4/AssemAI](https://github.com/renjithk4/AssemAI) ![](https://shvyac.github.io/b/renjithk4/AssemAI.svg) - プロセスオントロジーを使って結果を利用者に説明する、組立ラインの異常検知（論文コード）。

---

## デジタルツイン・アセットモデル

設備やラインの標準モデル。イベント・KPI・シミュレーションが同じアセットを指すようにします。

- [eclipse-basyx/basyx-python-sdk](https://github.com/eclipse-basyx/basyx-python-sdk) ![](https://shvyac.github.io/b/eclipse-basyx/basyx-python-sdk.svg) - Industry 4.0 のデジタルツイン標準 Asset Administration Shell（AAS）の Python SDK。
- [eclipse-basyx/basyx-java-server-sdk](https://github.com/eclipse-basyx/basyx-java-server-sdk) ![](https://shvyac.github.io/b/eclipse-basyx/basyx-java-server-sdk.svg) - AAS のリポジトリやレジストリを動かす Java サーバー群。
- [Jayaragul/twinops](https://github.com/Jayaragul/twinops) ![](https://shvyac.github.io/b/Jayaragul/twinops.svg) - ブラウザで動くデジタルツインスタジオ。ラインを描いて再生するとボトルネックが見える。

---

## 産業接続（OPC UA／MQTT）

設備の信号（サイクル開始・停止、アラーム、カウント）を取り込み、カメラのイベントと同じ時間軸でそろえるための接続層です。

- [node-opcua/node-opcua](https://github.com/node-opcua/node-opcua) ![](https://shvyac.github.io/b/node-opcua/node-opcua.svg) - TypeScript／Node.js による OPC UA クライアントとサーバー。
- [FreeOpcUa/opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) ![](https://shvyac.github.io/b/FreeOpcUa/opcua-asyncio.svg) - Python（asyncio）用の OPC UA ライブラリ。
- [emqx/neuron](https://github.com/emqx/neuron) ![](https://shvyac.github.io/b/emqx/neuron.svg) - 産業用接続サーバー。PLC やフィールドバスのプロトコルを MQTT に変換。
- [open62541/open62541](https://github.com/open62541/open62541) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/open62541/open62541.svg) - OPC UA（IEC 62541）の C 実装。エッジ機器に設備信号の取得を組み込める（MPL-2.0）。
- [Edgenesis/shifu](https://github.com/Edgenesis/shifu) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Edgenesis/shifu.svg) - Kubernetes ネイティブな IoT ゲートウェイ。PLC・カメラ・OPC UA 機器をデジタルツインとして扱う。

---

## MES・OEE・現場記録

生産・品質・停止の記録の置き場所。カメラで見つけたことを書き戻す先です。

- [crbnos/carbon](https://github.com/crbnos/carbon) ![](https://shvyac.github.io/b/crbnos/carbon.svg) - オープンソースの製造業向け ERP・MES・QMS。現場実績、品質、ロット／シリアル追跡。
- [Mes-Open/OpenMes](https://github.com/Mes-Open/OpenMes) ![](https://shvyac.github.io/b/Mes-Open/OpenMes.svg) - 中小製造業向けのオープンソース MES。生産計画、現場実績、OEE（AGPL-3.0）。
- [sharp-007/ChatBI_OEE](https://github.com/sharp-007/ChatBI_OEE) ![](https://shvyac.github.io/b/sharp-007/ChatBI_OEE.svg) - 対話型 AI 分析付きの OEE ダッシュボード（中国語）。

---

## 産業AIエージェント・ナレッジ検索

オントロジー・イベント履歴・文書を読み、経営と現場の両方の問いに答えるエージェント。

- [aitomatic/openssa](https://github.com/aitomatic/openssa) ![](https://shvyac.github.io/b/aitomatic/openssa.svg) - 産業の問題解決のための、ドメイン知識を使うニューロシンボリックな小型専門エージェント。
- [iduyuhe/zhiyan-evolviq](https://github.com/iduyuhe/zhiyan-evolviq) ![](https://shvyac.github.io/b/iduyuhe/zhiyan-evolviq.svg) - ライン・管理・サプライチェーンの 3 層に 25 のエージェントを持つ産業エージェント基盤（OEE、品質追跡、予知保全など）。MCP、OPC UA／Modbus／MQTT、Neo4j ナレッジグラフ（中国語）。
- [microsoft/PIKE-RAG](https://github.com/microsoft/PIKE-RAG) ![](https://shvyac.github.io/b/microsoft/PIKE-RAG.svg) - 産業ドメイン向けの専門知識・推論拡張型 RAG（アーカイブ済み）。

---

## リーン・カイゼン支援AI

気づきを問題解決につなげるエージェントやスキル。なぜなぜ分析、A3 報告書、TBP（トヨタ式問題解決）のコーチング。

- [awesome-skills/5-whys-skill](https://github.com/awesome-skills/5-whys-skill) ![](https://shvyac.github.io/b/awesome-skills/5-whys-skill.svg) - トヨタ生産方式に基づくなぜなぜ分析の Claude Code スキル。
- [artsmalley/skills](https://github.com/artsmalley/skills) ![](https://shvyac.github.io/b/artsmalley/skills.svg) - Art Smalley によるリーン思考・TPS 手法のエージェントスキル。まず TBP 問題解決コーチングから。
- [manojsurapaneni/manufacturing-ops-skills](https://github.com/manojsurapaneni/manufacturing-ops-skills) ![](https://shvyac.github.io/b/manojsurapaneni/manufacturing-ops-skills.svg) - トヨタ式 A3 報告書を数秒で下書きする AI ツール。製造部門の責任者が作成。
- [hypergraphdev/abs-skills](https://github.com/hypergraphdev/abs-skills) ![](https://shvyac.github.io/b/hypergraphdev/abs-skills.svg) - リーン・オペレーショナルエクセレンスの手法を出典付きで扱い、業務診断を行うエージェントスキル。
- [nealwidener/monozukuri](https://github.com/nealwidener/monozukuri) ![](https://shvyac.github.io/b/nealwidener/monozukuri.svg) - デミング・大野耐一・新郷重夫・ジュランなど 13 人のリーン・品質の視点から助言する AI。

---

## データセット・ベンチマーク

- [Egocentric-10K (Hugging Face)](https://huggingface.co/datasets/builddotai/Egocentric-10K) - 実際の工場だけで撮影された大規模な作業者視点映像データセット。作業分析や VLM の評価に使える（Apache-2.0、利用申請あり）。
- [jam-cc/MMAD](https://github.com/jam-cc/MMAD) ![](https://shvyac.github.io/b/jam-cc/MMAD.svg) - 産業異常検知におけるマルチモーダル LLM のベンチマーク（ICLR 2025）。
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

- [M-3LAB/awesome-industrial-anomaly-detection](https://github.com/M-3LAB/awesome-industrial-anomaly-detection) ![](https://shvyac.github.io/b/M-3LAB/awesome-industrial-anomaly-detection.svg) - 産業画像の異常・欠陥検知の論文とデータセット。
- [jonathanwvd/awesome-industrial-datasets](https://github.com/jonathanwvd/awesome-industrial-datasets) ![](https://shvyac.github.io/b/jonathanwvd/awesome-industrial-datasets.svg) - 公開されている産業データセット。
- [jinwchoi/awesome-action-recognition](https://github.com/jinwchoi/awesome-action-recognition) ![](https://shvyac.github.io/b/jinwchoi/awesome-action-recognition.svg) - 動作認識のリソース。
- [HighFiveDetroit/awesome-industrial](https://github.com/HighFiveDetroit/awesome-industrial) ![](https://shvyac.github.io/b/HighFiveDetroit/awesome-industrial.svg) - Industry 4.0 の研究・イベント・OSS（2021 年以降更新なし）。
- [fendouai/awesome-embodied-ai](https://github.com/fendouai/awesome-embodied-ai) ![](https://shvyac.github.io/b/fendouai/awesome-embodied-ai.svg) - ロボットハードウェア、シミュレーション、学習用データセット、マニピュレーションのベンチマークをまとめたリソース集。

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

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
