# Awesome Physical AI Kaizen

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

English | [日本語](README.ja.md)

A curated list of open-source tools for **camera-linked physical AI in manufacturing**, connected through **ontologies and knowledge graphs**, so that what cameras see on the shop floor (現場, *gemba*) can drive **kaizen** at the line and roll up to **company-wide management** (KPIs, quality, safety) — and so that management goals can flow back down to each line.

**This list is for discovery and learning.** No single open-source project covers the whole chain yet; the categories below are the layers you combine. Many projects are young or research code — check licenses (several are AGPL or custom) and maturity, and agree with workers and their representatives on how camera data is used before deploying. ⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io); fork badges show live GitHub fork counts (via shields.io).

## Contents

- [How the Layers Fit](#how-the-layers-fit)
- [Physical AI and Video-Language Models](#physical-ai-and-video-language-models)
- [Camera Video Analytics Pipelines](#camera-video-analytics-pipelines)
- [Visual Inspection and Anomaly Detection](#visual-inspection-and-anomaly-detection)
- [Work Analysis: Actions, Procedure Steps and Posture](#work-analysis-actions-procedure-steps-and-posture)
- [Safety and Gemba Monitoring](#safety-and-gemba-monitoring)
- [Manufacturing Ontologies and Knowledge Graphs](#manufacturing-ontologies-and-knowledge-graphs)
- [Digital Twins and Asset Models](#digital-twins-and-asset-models)
- [Industrial Connectivity (OPC UA / MQTT)](#industrial-connectivity-opc-ua--mqtt)
- [MES, OEE and Shop-Floor Records](#mes-oee-and-shop-floor-records)
- [Industrial AI Agents and Knowledge Retrieval](#industrial-ai-agents-and-knowledge-retrieval)
- [Lean and Kaizen AI Tools](#lean-and-kaizen-ai-tools)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [Papers: Ontology, Vision and Agents](#papers-ontology-vision-and-agents)
- [Related Lists](#related-lists)
- [Suggested Combinations](#suggested-combinations)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## How the Layers Fit

```text
Company-wide management   KPIs, OEE, quality, safety, A3 / hoshin goals
        ^  roll up                      |  break down
        |                               v
Industrial AI agents      ask "why did OEE drop on line 3?", draft A3, suggest kaizen
        ^                               |
Ontology / knowledge graph  line - station - machine - product - role - standard - KPI
        ^              ^                ^
Camera events      machine signals   MES / quality records
(VLM, actions,     (OPC UA / MQTT)   (OEE, defects, downtime)
 defects, safety)
        ^
Shop-floor cameras (gemba)
```

The missing piece in open source today is the **mapping from camera events to the ontology** (which line, which step of the standard work, which KPI). Plan to build that part yourself.

---

## Physical AI and Video-Language Models

Models that look at camera frames and say in words what is physically happening. They turn raw video into events that the ontology and agents can use.

- [nvidia-cosmos/cosmos-reason2](https://github.com/nvidia-cosmos/cosmos-reason2) ![GitHub stars](https://img.shields.io/github/stars/nvidia-cosmos/cosmos-reason2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F02%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/nvidia-cosmos/cosmos-reason2?style=flat) ![GitHub forks](https://img.shields.io/github/forks/nvidia-cosmos/cosmos-reason2?style=flat) - Open reasoning VLM for physical AI: physical common sense and step-by-step reasoning over video; used by NVIDIA VSS and edge inspection agents.
- [nvidia-cosmos/cosmos-reason1](https://github.com/nvidia-cosmos/cosmos-reason1) ![GitHub stars](https://img.shields.io/github/stars/nvidia-cosmos/cosmos-reason1?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F01%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/nvidia-cosmos/cosmos-reason1?style=flat) ![GitHub forks](https://img.shields.io/github/forks/nvidia-cosmos/cosmos-reason1?style=flat) - Previous generation of Cosmos-Reason; smaller and still useful where Reason2 does not fit the hardware.
- [OpenGVLab/InternVideo](https://github.com/OpenGVLab/InternVideo) ![GitHub stars](https://img.shields.io/github/stars/OpenGVLab/InternVideo?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/OpenGVLab/InternVideo?style=flat) ![GitHub forks](https://img.shields.io/github/forks/OpenGVLab/InternVideo?style=flat) - Video foundation models for video understanding, retrieval and captioning.
- [QwenLM/Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/QwenLM/Qwen3-VL?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/QwenLM/Qwen3-VL?style=flat) ![GitHub forks](https://img.shields.io/github/forks/QwenLM/Qwen3-VL?style=flat) - Open-weight multimodal LLM series (Qwen3-VL) with long-video understanding and second-level temporal grounding; a general-purpose VLM for describing and querying shop-floor clips.

---

## Camera Video Analytics Pipelines

Frameworks that take many camera streams, run detection, tracking and VLM steps, and emit events with timestamps. This is the backbone that links shop-floor cameras to the rest of the system.

- [NVIDIA-AI-Blueprints/video-search-and-summarization](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA-AI-Blueprints/video-search-and-summarization?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA-AI-Blueprints/video-search-and-summarization?style=flat) ![GitHub forks](https://img.shields.io/github/forks/NVIDIA-AI-Blueprints/video-search-and-summarization?style=flat) - NVIDIA VSS blueprint: video agents that search, summarize and answer questions about live or recorded video in natural language (VLM + RAG). Strongest starting point for a camera-linked AI.
- [NVIDIA/metropolis-nim-workflows](https://github.com/NVIDIA/metropolis-nim-workflows) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/metropolis-nim-workflows?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/metropolis-nim-workflows?style=flat) ![GitHub forks](https://img.shields.io/github/forks/NVIDIA/metropolis-nim-workflows?style=flat) - Reference workflows for building visual agents with NIM microservices (VLMs, detection, retrieval).
- [NVIDIA/DeepStream](https://github.com/NVIDIA/DeepStream) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/DeepStream?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/DeepStream?style=flat) ![GitHub forks](https://img.shields.io/github/forks/NVIDIA/DeepStream?style=flat) - DeepStream SDK monorepo: GPU-accelerated real-time multi-camera and multi-sensor analytics pipelines.
- [NVIDIA-AI-IOT/deepstream_python_apps](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA-AI-IOT/deepstream_python_apps?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F09%2F15-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA-AI-IOT/deepstream_python_apps?style=flat) ![GitHub forks](https://img.shields.io/github/forks/NVIDIA-AI-IOT/deepstream_python_apps?style=flat) - Python bindings and sample apps for DeepStream.
- [insight-platform/Savant](https://github.com/insight-platform/Savant) ![GitHub stars](https://img.shields.io/github/stars/insight-platform/Savant?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/insight-platform/Savant?style=flat) ![GitHub forks](https://img.shields.io/github/forks/insight-platform/Savant?style=flat) - Python video analytics framework built on DeepStream, with batteries included.
- [sherlockchou86/VideoPipe](https://github.com/sherlockchou86/VideoPipe) ![GitHub stars](https://img.shields.io/github/stars/sherlockchou86/VideoPipe?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F04%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sherlockchou86/VideoPipe?style=flat) ![GitHub forks](https://img.shields.io/github/forks/sherlockchou86/VideoPipe?style=flat) - Cross-platform video structuring framework that combines CV models and multimodal LLMs; lighter than DeepStream to start with.
- [cosmo-wander-ai/cosmo-edge](https://github.com/cosmo-wander-ai/cosmo-edge) ![GitHub stars](https://img.shields.io/github/stars/cosmo-wander-ai/cosmo-edge?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/cosmo-wander-ai/cosmo-edge?style=flat) ![GitHub forks](https://img.shields.io/github/forks/cosmo-wander-ai/cosmo-edge?style=flat) - C++ edge engine for video analytics and on-device VLMs on Sophon, Rockchip RKNN and x86, with visual orchestration.
- [roboflow/supervision](https://github.com/roboflow/supervision) ![GitHub stars](https://img.shields.io/github/stars/roboflow/supervision?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/roboflow/supervision?style=flat) ![GitHub forks](https://img.shields.io/github/forks/roboflow/supervision?style=flat) - Reusable computer vision building blocks: zones, line counting, tracking, dwell time. Handy for cycle-time and flow measurements.
- [roboflow/inference](https://github.com/roboflow/inference) ![GitHub stars](https://img.shields.io/github/stars/roboflow/inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/roboflow/inference?style=flat) ![GitHub forks](https://img.shields.io/github/forks/roboflow/inference?style=flat) - Turns a PC or edge device into a vision inference server with workflows for camera streams.
- [dusty-nv/jetson-inference](https://github.com/dusty-nv/jetson-inference) ![GitHub stars](https://img.shields.io/github/stars/dusty-nv/jetson-inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2019%2F06%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/dusty-nv/jetson-inference?style=flat) ![GitHub forks](https://img.shields.io/github/forks/dusty-nv/jetson-inference?style=flat) - Guide and library for deploying vision networks with TensorRT on NVIDIA Jetson.

---

## Visual Inspection and Anomaly Detection

Quality at the source: catch defects where they happen and feed them back as quality events.

- [open-edge-platform/anomalib](https://github.com/open-edge-platform/anomalib) ![GitHub stars](https://img.shields.io/github/stars/open-edge-platform/anomalib?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-edge-platform/anomalib?style=flat) ![GitHub forks](https://img.shields.io/github/forks/open-edge-platform/anomalib?style=flat) - The standard library for visual anomaly detection; trains from good parts only and exports to edge (OpenVINO).
- [open-edge-platform/edge-ai-suites](https://github.com/open-edge-platform/edge-ai-suites) ![GitHub stars](https://img.shields.io/github/stars/open-edge-platform/edge-ai-suites?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-edge-platform/edge-ai-suites?style=flat) ![GitHub forks](https://img.shields.io/github/forks/open-edge-platform/edge-ai-suites?style=flat) - Intel edge AI sample apps, including the Manufacturing AI Suite: weld porosity, pallet defects, PCB anomalies, worker safety gear.
- [Yanhui-Lee/IAD-R1](https://github.com/Yanhui-Lee/IAD-R1) ![GitHub stars](https://img.shields.io/github/stars/Yanhui-Lee/IAD-R1?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Yanhui-Lee/IAD-R1?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Yanhui-Lee/IAD-R1?style=flat) - Post-training framework that improves vision-language models for industrial anomaly detection (research code).
- [karakurai/visual_inspection](https://github.com/karakurai/visual_inspection) ![GitHub stars](https://img.shields.io/github/stars/karakurai/visual_inspection?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F02%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/karakurai/visual_inspection?style=flat) ![GitHub forks](https://img.shields.io/github/forks/karakurai/visual_inspection?style=flat) - Desktop visual inspection app with a GUI (Windows / Linux / macOS); from Japan.
- [DeepKnowledge1/AnomaVision](https://github.com/DeepKnowledge1/AnomaVision) ![GitHub stars](https://img.shields.io/github/stars/DeepKnowledge1/AnomaVision?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/DeepKnowledge1/AnomaVision?style=flat) ![GitHub forks](https://img.shields.io/github/forks/DeepKnowledge1/AnomaVision?style=flat) - Anomaly detection from normal images (PaDiM, light PatchCore) with ONNX / OpenVINO edge deployment.
- [Robopipe/Studio](https://github.com/Robopipe/Studio) ![GitHub stars](https://img.shields.io/github/stars/Robopipe/Studio?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Robopipe/Studio?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Robopipe/Studio?style=flat) - Defect detection with edge-compute cameras (Luxonis) connected to PLCs.
- [ChrnyaevEK/open-aoi](https://github.com/ChrnyaevEK/open-aoi) ![GitHub stars](https://img.shields.io/github/stars/ChrnyaevEK/open-aoi?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F05%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ChrnyaevEK/open-aoi?style=flat) ![GitHub forks](https://img.shields.io/github/forks/ChrnyaevEK/open-aoi?style=flat) - Automated optical inspection with a GUI, built on ROS (last updated 2024).
- [roboflow/rf-detr](https://github.com/roboflow/rf-detr) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/roboflow/rf-detr?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/roboflow/rf-detr?style=flat) ![GitHub forks](https://img.shields.io/github/forks/roboflow/rf-detr?style=flat) - Real-time object detection and segmentation model from Roboflow (ICLR 2026), designed for fine-tuning on small custom datasets such as parts, defects and tools.

---

## Work Analysis: Actions, Procedure Steps and Posture

The core of camera-based kaizen: split work into elements, measure cycle time, detect skipped or wrong steps against the standard work, and check posture.

- [open-mmlab/mmaction2](https://github.com/open-mmlab/mmaction2) ![GitHub stars](https://img.shields.io/github/stars/open-mmlab/mmaction2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F10%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-mmlab/mmaction2?style=flat) ![GitHub forks](https://img.shields.io/github/forks/open-mmlab/mmaction2?style=flat) - Video understanding toolbox: action recognition, temporal action localization, spatio-temporal detection.
- [open-mmlab/mmpose](https://github.com/open-mmlab/mmpose) ![GitHub stars](https://img.shields.io/github/stars/open-mmlab/mmpose?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F07%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-mmlab/mmpose?style=flat) ![GitHub forks](https://img.shields.io/github/forks/open-mmlab/mmpose?style=flat) - Human pose estimation toolbox; base for ergonomics checks and hand / body motion analysis.
- [Yuhan-Shen/ProTAS](https://github.com/Yuhan-Shen/ProTAS) ![GitHub stars](https://img.shields.io/github/stars/Yuhan-Shen/ProTAS?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Yuhan-Shen/ProTAS?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Yuhan-Shen/ProTAS?style=flat) - Online action segmentation for procedural task videos: splits work into steps as it happens.
- [robert80203/EgoPER_official](https://github.com/robert80203/EgoPER_official) ![GitHub stars](https://img.shields.io/github/stars/robert80203/EgoPER_official?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/robert80203/EgoPER_official?style=flat) ![GitHub forks](https://img.shields.io/github/forks/robert80203/EgoPER_official?style=flat) - Error detection in procedural task videos: finds wrong or missing steps (close to AI-based poka-yoke).
- [TimSchoonbeek/IndustReal](https://github.com/TimSchoonbeek/IndustReal) ![GitHub stars](https://img.shields.io/github/stars/TimSchoonbeek/IndustReal?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/TimSchoonbeek/IndustReal?style=flat) ![GitHub forks](https://img.shields.io/github/forks/TimSchoonbeek/IndustReal?style=flat) - IndustReal: dataset and code for procedure step recognition in assembly, including execution errors (WACV 2024).
- [alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN](https://github.com/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN) ![GitHub stars](https://img.shields.io/github/stars/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN?style=flat) ![GitHub forks](https://img.shields.io/github/forks/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN?style=flat) - Hand gesture recognition in manual assembly tasks with graph convolutional networks.
- [z1oong/Building-Egocentric-Procedural-AI-Assistant](https://github.com/z1oong/Building-Egocentric-Procedural-AI-Assistant) ![GitHub stars](https://img.shields.io/github/stars/z1oong/Building-Egocentric-Procedural-AI-Assistant?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/z1oong/Building-Egocentric-Procedural-AI-Assistant?style=flat) ![GitHub forks](https://img.shields.io/github/forks/z1oong/Building-Egocentric-Procedural-AI-Assistant?style=flat) - Survey of methods, benchmarks and challenges for procedural AI assistants that watch work from the worker's view.

---

## Safety and Gemba Monitoring

Use the cameras you already have for safety: PPE, restricted zones, unsafe acts, and visual Q&A on CCTV.

- [securade/hub](https://github.com/securade/hub) ![GitHub stars](https://img.shields.io/github/stars/securade/hub?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/securade/hub?style=flat) ![GitHub forks](https://img.shields.io/github/forks/securade/hub?style=flat) - Generative-AI edge platform that connects to existing CCTV cameras for safety monitoring (AGPL-3.0).
- [securade/sentinel](https://github.com/securade/sentinel) ![GitHub stars](https://img.shields.io/github/stars/securade/sentinel?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/securade/sentinel?style=flat) ![GitHub forks](https://img.shields.io/github/forks/securade/sentinel?style=flat) - Visual Q&A and video captioning for existing CCTV cameras.
- [ZijianWang-ZW/PPE_detection](https://github.com/ZijianWang-ZW/PPE_detection) ![GitHub stars](https://img.shields.io/github/stars/ZijianWang-ZW/PPE_detection?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ZijianWang-ZW/PPE_detection?style=flat) ![GitHub forks](https://img.shields.io/github/forks/ZijianWang-ZW/PPE_detection?style=flat) - Real-time PPE detection with YOLO and an open dataset.
- [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/blakeblackshear/frigate?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/blakeblackshear/frigate?style=flat) ![GitHub forks](https://img.shields.io/github/forks/blakeblackshear/frigate?style=flat) - Self-hosted NVR with real-time local object detection on IP cameras, zones and MQTT events; a practical way to record and tag existing CCTV before adding VLM steps.

---

## Manufacturing Ontologies and Knowledge Graphs

The shared vocabulary that ties a camera event to a line, station, machine, product, worker role, standard and KPI. Without it, video insights stay local and cannot roll up to management.

- [digitaltwinconsortium/ManufacturingOntologies](https://github.com/digitaltwinconsortium/ManufacturingOntologies) ![GitHub stars](https://img.shields.io/github/stars/digitaltwinconsortium/ManufacturingOntologies?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/digitaltwinconsortium/ManufacturingOntologies?style=flat) ![GitHub forks](https://img.shields.io/github/forks/digitaltwinconsortium/ManufacturingOntologies?style=flat) - Reference solution for manufacturing ontologies (OPC UA, ISA-95 style) by the Digital Twin Consortium. Best starting point.
- [kmanditereza/manufacturing-ontology-neo4j](https://github.com/kmanditereza/manufacturing-ontology-neo4j) ![GitHub stars](https://img.shields.io/github/stars/kmanditereza/manufacturing-ontology-neo4j?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/kmanditereza/manufacturing-ontology-neo4j?style=flat) ![GitHub forks](https://img.shields.io/github/forks/kmanditereza/manufacturing-ontology-neo4j?style=flat) - Manufacturing ontology for Neo4j: core plus production, quality, maintenance, inventory and energy domains. Small and easy to try.
- [DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin](https://github.com/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin) ![GitHub stars](https://img.shields.io/github/stars/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin?style=flat) ![GitHub forks](https://img.shields.io/github/forks/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin?style=flat) - Manufacturing ontology and knowledge graph behind a 3D digital twin.
- [sustainable-processes/KG4DT](https://github.com/sustainable-processes/KG4DT) ![GitHub stars](https://img.shields.io/github/stars/sustainable-processes/KG4DT?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sustainable-processes/KG4DT?style=flat) ![GitHub forks](https://img.shields.io/github/forks/sustainable-processes/KG4DT?style=flat) - Knowledge-graph framework for digital twins with agents for rule inference and LLM use (process industry).
- [trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph) ![GitHub stars](https://img.shields.io/github/stars/trustgraph-ai/trustgraph?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/trustgraph-ai/trustgraph?style=flat) ![GitHub forks](https://img.shields.io/github/forks/trustgraph-ai/trustgraph?style=flat) - Open-source ontology runtime for AI agents (general purpose).
- [protegeproject/protege](https://github.com/protegeproject/protege) ![GitHub stars](https://img.shields.io/github/stars/protegeproject/protege?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F03%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/protegeproject/protege?style=flat) ![GitHub forks](https://img.shields.io/github/forks/protegeproject/protege?style=flat) - Protégé, the standard desktop editor for OWL ontologies.
- [renjithk4/AssemAI](https://github.com/renjithk4/AssemAI) ![GitHub stars](https://img.shields.io/github/stars/renjithk4/AssemAI?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/renjithk4/AssemAI?style=flat) ![GitHub forks](https://img.shields.io/github/forks/renjithk4/AssemAI?style=flat) - Anomaly detection on an assembly line that uses a process ontology to explain results to users (paper code).

---

## Digital Twins and Asset Models

Standard models of equipment and lines, so that events, KPIs and simulations refer to the same assets.

- [eclipse-basyx/basyx-python-sdk](https://github.com/eclipse-basyx/basyx-python-sdk) ![GitHub stars](https://img.shields.io/github/stars/eclipse-basyx/basyx-python-sdk?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/eclipse-basyx/basyx-python-sdk?style=flat) ![GitHub forks](https://img.shields.io/github/forks/eclipse-basyx/basyx-python-sdk?style=flat) - Python SDK for the Asset Administration Shell (AAS), the Industry 4.0 digital twin standard.
- [eclipse-basyx/basyx-java-server-sdk](https://github.com/eclipse-basyx/basyx-java-server-sdk) ![GitHub stars](https://img.shields.io/github/stars/eclipse-basyx/basyx-java-server-sdk?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/eclipse-basyx/basyx-java-server-sdk?style=flat) ![GitHub forks](https://img.shields.io/github/forks/eclipse-basyx/basyx-java-server-sdk?style=flat) - Java server components for running AAS repositories and registries.
- [Jayaragul/twinops](https://github.com/Jayaragul/twinops) ![GitHub stars](https://img.shields.io/github/stars/Jayaragul/twinops?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Jayaragul/twinops?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Jayaragul/twinops?style=flat) - Browser-based digital twin studio: draw a line, press play and watch the bottleneck appear.

---

## Industrial Connectivity (OPC UA / MQTT)

Machine signals (cycle start/stop, alarms, counts) to align with camera events on the same timeline.

- [node-opcua/node-opcua](https://github.com/node-opcua/node-opcua) ![GitHub stars](https://img.shields.io/github/stars/node-opcua/node-opcua?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/node-opcua/node-opcua?style=flat) ![GitHub forks](https://img.shields.io/github/forks/node-opcua/node-opcua?style=flat) - OPC UA client and server in TypeScript / Node.js.
- [FreeOpcUa/opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) ![GitHub stars](https://img.shields.io/github/stars/FreeOpcUa/opcua-asyncio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/FreeOpcUa/opcua-asyncio?style=flat) ![GitHub forks](https://img.shields.io/github/forks/FreeOpcUa/opcua-asyncio?style=flat) - OPC UA library for Python (asyncio).
- [emqx/neuron](https://github.com/emqx/neuron) ![GitHub stars](https://img.shields.io/github/stars/emqx/neuron?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/emqx/neuron?style=flat) ![GitHub forks](https://img.shields.io/github/forks/emqx/neuron?style=flat) - Industrial connectivity server: PLC and fieldbus protocols to MQTT.

---

## MES, OEE and Shop-Floor Records

Where production, quality and downtime records live, and where camera findings should be written back.

- [crbnos/carbon](https://github.com/crbnos/carbon) ![GitHub stars](https://img.shields.io/github/stars/crbnos/carbon?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/crbnos/carbon?style=flat) ![GitHub forks](https://img.shields.io/github/forks/crbnos/carbon?style=flat) - Open-source manufacturing ERP, MES and QMS with shop floor, quality and lot/serial traceability.
- [Mes-Open/OpenMes](https://github.com/Mes-Open/OpenMes) ![GitHub stars](https://img.shields.io/github/stars/Mes-Open/OpenMes?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Mes-Open/OpenMes?style=flat) ![GitHub forks](https://img.shields.io/github/forks/Mes-Open/OpenMes?style=flat) - Open-source MES for small and mid-sized manufacturers: planning, shop-floor tracking and OEE (AGPL-3.0).
- [sharp-007/ChatBI_OEE](https://github.com/sharp-007/ChatBI_OEE) ![GitHub stars](https://img.shields.io/github/stars/sharp-007/ChatBI_OEE?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sharp-007/ChatBI_OEE?style=flat) ![GitHub forks](https://img.shields.io/github/forks/sharp-007/ChatBI_OEE?style=flat) - OEE dashboard with conversational AI analysis (Chinese).

---

## Industrial AI Agents and Knowledge Retrieval

Agents that read the ontology, the event history and the documents, and answer management and shop-floor questions.

- [aitomatic/openssa](https://github.com/aitomatic/openssa) ![GitHub stars](https://img.shields.io/github/stars/aitomatic/openssa?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F01%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/aitomatic/openssa?style=flat) ![GitHub forks](https://img.shields.io/github/forks/aitomatic/openssa?style=flat) - Small specialist agents with a domain-aware neurosymbolic architecture for industrial problem solving.
- [iduyuhe/zhiyan-evolviq](https://github.com/iduyuhe/zhiyan-evolviq) ![GitHub stars](https://img.shields.io/github/stars/iduyuhe/zhiyan-evolviq?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/iduyuhe/zhiyan-evolviq?style=flat) ![GitHub forks](https://img.shields.io/github/forks/iduyuhe/zhiyan-evolviq?style=flat) - Industrial agent platform with 25 agents across line, management and supply chain (OEE, quality traceability, predictive maintenance); MCP, OPC UA / Modbus / MQTT and a Neo4j knowledge graph (Chinese).
- [microsoft/PIKE-RAG](https://github.com/microsoft/PIKE-RAG) ![GitHub stars](https://img.shields.io/github/stars/microsoft/PIKE-RAG?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F01%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/microsoft/PIKE-RAG?style=flat) ![GitHub forks](https://img.shields.io/github/forks/microsoft/PIKE-RAG?style=flat) - Specialized knowledge and rationale augmented generation for industrial domains (archived).

---

## Lean and Kaizen AI Tools

Agents and skills that turn findings into problem solving: 5 Whys, A3 reports, TBP coaching.

- [awesome-skills/5-whys-skill](https://github.com/awesome-skills/5-whys-skill) ![GitHub stars](https://img.shields.io/github/stars/awesome-skills/5-whys-skill?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/awesome-skills/5-whys-skill?style=flat) ![GitHub forks](https://img.shields.io/github/forks/awesome-skills/5-whys-skill?style=flat) - Claude Code skill for 5 Whys root cause analysis based on the Toyota Production System.
- [artsmalley/skills](https://github.com/artsmalley/skills) ![GitHub stars](https://img.shields.io/github/stars/artsmalley/skills?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/artsmalley/skills?style=flat) ![GitHub forks](https://img.shields.io/github/forks/artsmalley/skills?style=flat) - Agent skills for Lean Thinking and TPS methods, starting with TBP problem-solving coaching, by Art Smalley.
- [manojsurapaneni/manufacturing-ops-skills](https://github.com/manojsurapaneni/manufacturing-ops-skills) ![GitHub stars](https://img.shields.io/github/stars/manojsurapaneni/manufacturing-ops-skills?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/manojsurapaneni/manufacturing-ops-skills?style=flat) ![GitHub forks](https://img.shields.io/github/forks/manojsurapaneni/manufacturing-ops-skills?style=flat) - AI tools that draft Toyota-style A3 reports in seconds, built by an operations director.
- [hypergraphdev/abs-skills](https://github.com/hypergraphdev/abs-skills) ![GitHub stars](https://img.shields.io/github/stars/hypergraphdev/abs-skills?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/hypergraphdev/abs-skills?style=flat) ![GitHub forks](https://img.shields.io/github/forks/hypergraphdev/abs-skills?style=flat) - Agent skill with lean and operational-excellence methods, sources and operations diagnosis.
- [nealwidener/monozukuri](https://github.com/nealwidener/monozukuri) ![GitHub stars](https://img.shields.io/github/stars/nealwidener/monozukuri?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/nealwidener/monozukuri?style=flat) ![GitHub forks](https://img.shields.io/github/forks/nealwidener/monozukuri?style=flat) - An AI council of 13 lean and quality voices (Deming, Ohno, Shingo, Juran and more) for advice.

---

## Datasets and Benchmarks

- [Egocentric-10K (Hugging Face)](https://huggingface.co/datasets/builddotai/Egocentric-10K) - Large egocentric video dataset collected only in real factories; useful for work analysis and VLM evaluation (Apache-2.0, gated).
- [jam-cc/MMAD](https://github.com/jam-cc/MMAD) ![GitHub stars](https://img.shields.io/github/stars/jam-cc/MMAD?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/jam-cc/MMAD?style=flat) ![GitHub forks](https://img.shields.io/github/forks/jam-cc/MMAD?style=flat) - Benchmark for multimodal LLMs in industrial anomaly detection (ICLR 2025).
- [MVTec AD](https://www.mvtec.com/company/research/datasets/mvtec-ad) - The standard benchmark dataset for unsupervised industrial anomaly detection.

---

## Papers: Ontology, Vision and Agents

Research that connects the layers of this list. Code was not found for these unless noted above.

- [The Semantic Training Gap: Ontology-Grounded Tool Architectures for Industrial AI Agent Systems](https://arxiv.org/abs/2605.11234) - Ontology-grounded tool design for industrial AI agents.
- [Template-as-Ontology: Configurable Synthetic Data Infrastructure for Cross-Domain Manufacturing AI Validation](https://arxiv.org/abs/2605.11259) - Uses ontology templates to generate synthetic manufacturing data for validating AI.
- [FacProcessTwin: An LLM-Based System for Process Twin Development](https://arxiv.org/abs/2606.17666) - Builds a process twin from plant documents with an LLM and binds it to live OPC UA servers.
- [Towards cognitive manufacturing: integrating ontologies, digital twins, and large language models for industrial systems](https://research.aalto.fi/en/publications/towards-cognitive-manufacturing-integrating-ontologies-digital-tw/) - Doctoral thesis (Aalto University) on combining ontologies, digital twins and LLMs.
- [AssemAI: Interpretable Image-Based Anomaly Detection for Manufacturing Pipelines](https://arxiv.org/abs/2408.02181) - Assembly-line anomaly detection with process-ontology explanations; code is AssemAI above.

---

## Related Lists

- [M-3LAB/awesome-industrial-anomaly-detection](https://github.com/M-3LAB/awesome-industrial-anomaly-detection) ![GitHub stars](https://img.shields.io/github/stars/M-3LAB/awesome-industrial-anomaly-detection?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/M-3LAB/awesome-industrial-anomaly-detection?style=flat) ![GitHub forks](https://img.shields.io/github/forks/M-3LAB/awesome-industrial-anomaly-detection?style=flat) - Papers and datasets for industrial image anomaly and defect detection.
- [jonathanwvd/awesome-industrial-datasets](https://github.com/jonathanwvd/awesome-industrial-datasets) ![GitHub stars](https://img.shields.io/github/stars/jonathanwvd/awesome-industrial-datasets?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/jonathanwvd/awesome-industrial-datasets?style=flat) ![GitHub forks](https://img.shields.io/github/forks/jonathanwvd/awesome-industrial-datasets?style=flat) - Public industrial datasets.
- [jinwchoi/awesome-action-recognition](https://github.com/jinwchoi/awesome-action-recognition) ![GitHub stars](https://img.shields.io/github/stars/jinwchoi/awesome-action-recognition?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/jinwchoi/awesome-action-recognition?style=flat) ![GitHub forks](https://img.shields.io/github/forks/jinwchoi/awesome-action-recognition?style=flat) - Action recognition resources.
- [HighFiveDetroit/awesome-industrial](https://github.com/HighFiveDetroit/awesome-industrial) ![GitHub stars](https://img.shields.io/github/stars/HighFiveDetroit/awesome-industrial?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/HighFiveDetroit/awesome-industrial?style=flat) ![GitHub forks](https://img.shields.io/github/forks/HighFiveDetroit/awesome-industrial?style=flat) - Industry 4.0 research, events and open-source projects (not updated since 2021).
- [fendouai/awesome-embodied-ai](https://github.com/fendouai/awesome-embodied-ai) ![GitHub stars](https://img.shields.io/github/stars/fendouai/awesome-embodied-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/fendouai/awesome-embodied-ai?style=flat) ![GitHub forks](https://img.shields.io/github/forks/fendouai/awesome-embodied-ai?style=flat) - Curated robot hardware, simulation, learning datasets and manipulation benchmark references.

---

## Suggested Combinations

| Goal | Cameras and AI | Meaning (ontology) | Action |
|---|---|---|---|
| Start small at one station | supervision + anomalib or mmaction2 | kmanditereza/manufacturing-ontology-neo4j | 5-whys-skill / A3 drafts |
| Line-level kaizen (cycle time, wrong steps) | DeepStream or Savant + ProTAS / EgoPER + mmpose | ManufacturingOntologies, standard work as steps | OEE in OpenMES / carbon |
| Ask questions about any camera in words | NVIDIA VSS + Cosmos-Reason2 | ManufacturingOntologies + AAS (BaSyx) | Agent answers with links to clips |
| Company-wide roll-up | All of the above, plus OPC UA signals | Shared ontology across plants | Industrial agents report KPIs and kaizen status to management |

---

## Contributing

Contributions welcome — open a pull request to add a resource, fix a broken link, or suggest a category.

Prefer **durable official / project URLs**, short blurbs, and actively maintained projects. Add a ⭐ star badge for GitHub projects and note the license when it is not a permissive one. Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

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
