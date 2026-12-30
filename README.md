# Awesome Physical AI Kaizen

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

English | [日本語](README.ja.md)

A curated list of open-source tools for **camera-linked physical AI in manufacturing**, connected through **ontologies and knowledge graphs**, so that what cameras see on the shop floor (現場, *gemba*) can drive **kaizen** at the line and roll up to **company-wide management** (KPIs, quality, safety) — and so that management goals can flow back down to each line.

**This list is for discovery and learning.** No single open-source project covers the whole chain yet; the categories below are the layers you combine. Many projects are young or research code — check licenses (several are AGPL or custom) and maturity, and agree with workers and their representatives on how camera data is used before deploying. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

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

- [nvidia-cosmos/cosmos-reason2](https://github.com/nvidia-cosmos/cosmos-reason2) ![](https://shvyac.github.io/b/nvidia-cosmos/cosmos-reason2.svg) - Open reasoning VLM for physical AI: physical common sense and step-by-step reasoning over video; used by NVIDIA VSS and edge inspection agents.
- [nvidia-cosmos/cosmos-reason1](https://github.com/nvidia-cosmos/cosmos-reason1) ![](https://shvyac.github.io/b/nvidia-cosmos/cosmos-reason1.svg) - Previous generation of Cosmos-Reason; smaller and still useful where Reason2 does not fit the hardware.
- [OpenGVLab/InternVideo](https://github.com/OpenGVLab/InternVideo) ![](https://shvyac.github.io/b/OpenGVLab/InternVideo.svg) - Video foundation models for video understanding, retrieval and captioning.
- [QwenLM/Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) ![](https://shvyac.github.io/b/QwenLM/Qwen3-VL.svg) - Open-weight multimodal LLM series (Qwen3-VL) with long-video understanding and second-level temporal grounding; a general-purpose VLM for describing and querying shop-floor clips.

---

## Camera Video Analytics Pipelines

Frameworks that take many camera streams, run detection, tracking and VLM steps, and emit events with timestamps. This is the backbone that links shop-floor cameras to the rest of the system.

- [NVIDIA-AI-Blueprints/video-search-and-summarization](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization) ![](https://shvyac.github.io/b/NVIDIA-AI-Blueprints/video-search-and-summarization.svg) - NVIDIA VSS blueprint: video agents that search, summarize and answer questions about live or recorded video in natural language (VLM + RAG). Strongest starting point for a camera-linked AI.
- [NVIDIA/metropolis-nim-workflows](https://github.com/NVIDIA/metropolis-nim-workflows) ![](https://shvyac.github.io/b/NVIDIA/metropolis-nim-workflows.svg) - Reference workflows for building visual agents with NIM microservices (VLMs, detection, retrieval).
- [NVIDIA/DeepStream](https://github.com/NVIDIA/DeepStream) ![](https://shvyac.github.io/b/NVIDIA/DeepStream.svg) - DeepStream SDK monorepo: GPU-accelerated real-time multi-camera and multi-sensor analytics pipelines.
- [NVIDIA-AI-IOT/deepstream_python_apps](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps) ![](https://shvyac.github.io/b/NVIDIA-AI-IOT/deepstream_python_apps.svg) - Python bindings and sample apps for DeepStream.
- [insight-platform/Savant](https://github.com/insight-platform/Savant) ![](https://shvyac.github.io/b/insight-platform/Savant.svg) - Python video analytics framework built on DeepStream, with batteries included.
- [sherlockchou86/VideoPipe](https://github.com/sherlockchou86/VideoPipe) ![](https://shvyac.github.io/b/sherlockchou86/VideoPipe.svg) - Cross-platform video structuring framework that combines CV models and multimodal LLMs; lighter than DeepStream to start with.
- [cosmo-wander-ai/cosmo-edge](https://github.com/cosmo-wander-ai/cosmo-edge) ![](https://shvyac.github.io/b/cosmo-wander-ai/cosmo-edge.svg) - C++ edge engine for video analytics and on-device VLMs on Sophon, Rockchip RKNN and x86, with visual orchestration.
- [roboflow/supervision](https://github.com/roboflow/supervision) ![](https://shvyac.github.io/b/roboflow/supervision.svg) - Reusable computer vision building blocks: zones, line counting, tracking, dwell time. Handy for cycle-time and flow measurements.
- [roboflow/inference](https://github.com/roboflow/inference) ![](https://shvyac.github.io/b/roboflow/inference.svg) - Turns a PC or edge device into a vision inference server with workflows for camera streams.
- [dusty-nv/jetson-inference](https://github.com/dusty-nv/jetson-inference) ![](https://shvyac.github.io/b/dusty-nv/jetson-inference.svg) - Guide and library for deploying vision networks with TensorRT on NVIDIA Jetson.

---

## Visual Inspection and Anomaly Detection

Quality at the source: catch defects where they happen and feed them back as quality events.

- [open-edge-platform/anomalib](https://github.com/open-edge-platform/anomalib) ![](https://shvyac.github.io/b/open-edge-platform/anomalib.svg) - The standard library for visual anomaly detection; trains from good parts only and exports to edge (OpenVINO).
- [open-edge-platform/edge-ai-suites](https://github.com/open-edge-platform/edge-ai-suites) ![](https://shvyac.github.io/b/open-edge-platform/edge-ai-suites.svg) - Intel edge AI sample apps, including the Manufacturing AI Suite: weld porosity, pallet defects, PCB anomalies, worker safety gear.
- [Yanhui-Lee/IAD-R1](https://github.com/Yanhui-Lee/IAD-R1) ![](https://shvyac.github.io/b/Yanhui-Lee/IAD-R1.svg) - Post-training framework that improves vision-language models for industrial anomaly detection (research code).
- [karakurai/visual_inspection](https://github.com/karakurai/visual_inspection) ![](https://shvyac.github.io/b/karakurai/visual_inspection.svg) - Desktop visual inspection app with a GUI (Windows / Linux / macOS); from Japan.
- [DeepKnowledge1/AnomaVision](https://github.com/DeepKnowledge1/AnomaVision) ![](https://shvyac.github.io/b/DeepKnowledge1/AnomaVision.svg) - Anomaly detection from normal images (PaDiM, light PatchCore) with ONNX / OpenVINO edge deployment.
- [Robopipe/Studio](https://github.com/Robopipe/Studio) ![](https://shvyac.github.io/b/Robopipe/Studio.svg) - Defect detection with edge-compute cameras (Luxonis) connected to PLCs.
- [ChrnyaevEK/open-aoi](https://github.com/ChrnyaevEK/open-aoi) ![](https://shvyac.github.io/b/ChrnyaevEK/open-aoi.svg) - Automated optical inspection with a GUI, built on ROS (last updated 2024).
- [roboflow/rf-detr](https://github.com/roboflow/rf-detr) ![](https://shvyac.github.io/b/roboflow/rf-detr.svg) - Real-time object detection and segmentation model from Roboflow (ICLR 2026), designed for fine-tuning on small custom datasets such as parts, defects and tools.

---

## Work Analysis: Actions, Procedure Steps and Posture

The core of camera-based kaizen: split work into elements, measure cycle time, detect skipped or wrong steps against the standard work, and check posture.

- [open-mmlab/mmaction2](https://github.com/open-mmlab/mmaction2) ![](https://shvyac.github.io/b/open-mmlab/mmaction2.svg) - Video understanding toolbox: action recognition, temporal action localization, spatio-temporal detection.
- [open-mmlab/mmpose](https://github.com/open-mmlab/mmpose) ![](https://shvyac.github.io/b/open-mmlab/mmpose.svg) - Human pose estimation toolbox; base for ergonomics checks and hand / body motion analysis.
- [Yuhan-Shen/ProTAS](https://github.com/Yuhan-Shen/ProTAS) ![](https://shvyac.github.io/b/Yuhan-Shen/ProTAS.svg) - Online action segmentation for procedural task videos: splits work into steps as it happens.
- [robert80203/EgoPER_official](https://github.com/robert80203/EgoPER_official) ![](https://shvyac.github.io/b/robert80203/EgoPER_official.svg) - Error detection in procedural task videos: finds wrong or missing steps (close to AI-based poka-yoke).
- [TimSchoonbeek/IndustReal](https://github.com/TimSchoonbeek/IndustReal) ![](https://shvyac.github.io/b/TimSchoonbeek/IndustReal.svg) - IndustReal: dataset and code for procedure step recognition in assembly, including execution errors (WACV 2024).
- [alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN](https://github.com/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN) ![](https://shvyac.github.io/b/alexriedel1/Hand-Gesture-Recognition-in-manual-assembly-tasks-using-GCN.svg) - Hand gesture recognition in manual assembly tasks with graph convolutional networks.
- [z1oong/Building-Egocentric-Procedural-AI-Assistant](https://github.com/z1oong/Building-Egocentric-Procedural-AI-Assistant) ![](https://shvyac.github.io/b/z1oong/Building-Egocentric-Procedural-AI-Assistant.svg) - Survey of methods, benchmarks and challenges for procedural AI assistants that watch work from the worker's view.

---

## Safety and Gemba Monitoring

Use the cameras you already have for safety: PPE, restricted zones, unsafe acts, and visual Q&A on CCTV.

- [securade/hub](https://github.com/securade/hub) ![](https://shvyac.github.io/b/securade/hub.svg) - Generative-AI edge platform that connects to existing CCTV cameras for safety monitoring (AGPL-3.0).
- [securade/sentinel](https://github.com/securade/sentinel) ![](https://shvyac.github.io/b/securade/sentinel.svg) - Visual Q&A and video captioning for existing CCTV cameras.
- [ZijianWang-ZW/PPE_detection](https://github.com/ZijianWang-ZW/PPE_detection) ![](https://shvyac.github.io/b/ZijianWang-ZW/PPE_detection.svg) - Real-time PPE detection with YOLO and an open dataset.
- [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ![](https://shvyac.github.io/b/blakeblackshear/frigate.svg) - Self-hosted NVR with real-time local object detection on IP cameras, zones and MQTT events; a practical way to record and tag existing CCTV before adding VLM steps.

---

## Manufacturing Ontologies and Knowledge Graphs

The shared vocabulary that ties a camera event to a line, station, machine, product, worker role, standard and KPI. Without it, video insights stay local and cannot roll up to management.

- [digitaltwinconsortium/ManufacturingOntologies](https://github.com/digitaltwinconsortium/ManufacturingOntologies) ![](https://shvyac.github.io/b/digitaltwinconsortium/ManufacturingOntologies.svg) - Reference solution for manufacturing ontologies (OPC UA, ISA-95 style) by the Digital Twin Consortium. Best starting point.
- [kmanditereza/manufacturing-ontology-neo4j](https://github.com/kmanditereza/manufacturing-ontology-neo4j) ![](https://shvyac.github.io/b/kmanditereza/manufacturing-ontology-neo4j.svg) - Manufacturing ontology for Neo4j: core plus production, quality, maintenance, inventory and energy domains. Small and easy to try.
- [DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin](https://github.com/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin) ![](https://shvyac.github.io/b/DeepHiveMind/Manufacturing-Ontology-Knowledge-Graph-for-3D-Digital-Twin.svg) - Manufacturing ontology and knowledge graph behind a 3D digital twin.
- [sustainable-processes/KG4DT](https://github.com/sustainable-processes/KG4DT) ![](https://shvyac.github.io/b/sustainable-processes/KG4DT.svg) - Knowledge-graph framework for digital twins with agents for rule inference and LLM use (process industry).
- [trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph) ![](https://shvyac.github.io/b/trustgraph-ai/trustgraph.svg) - Open-source ontology runtime for AI agents (general purpose).
- [protegeproject/protege](https://github.com/protegeproject/protege) ![](https://shvyac.github.io/b/protegeproject/protege.svg) - Protégé, the standard desktop editor for OWL ontologies.
- [renjithk4/AssemAI](https://github.com/renjithk4/AssemAI) ![](https://shvyac.github.io/b/renjithk4/AssemAI.svg) - Anomaly detection on an assembly line that uses a process ontology to explain results to users (paper code).

---

## Digital Twins and Asset Models

Standard models of equipment and lines, so that events, KPIs and simulations refer to the same assets.

- [eclipse-basyx/basyx-python-sdk](https://github.com/eclipse-basyx/basyx-python-sdk) ![](https://shvyac.github.io/b/eclipse-basyx/basyx-python-sdk.svg) - Python SDK for the Asset Administration Shell (AAS), the Industry 4.0 digital twin standard.
- [eclipse-basyx/basyx-java-server-sdk](https://github.com/eclipse-basyx/basyx-java-server-sdk) ![](https://shvyac.github.io/b/eclipse-basyx/basyx-java-server-sdk.svg) - Java server components for running AAS repositories and registries.
- [Jayaragul/twinops](https://github.com/Jayaragul/twinops) ![](https://shvyac.github.io/b/Jayaragul/twinops.svg) - Browser-based digital twin studio: draw a line, press play and watch the bottleneck appear.

---

## Industrial Connectivity (OPC UA / MQTT)

Machine signals (cycle start/stop, alarms, counts) to align with camera events on the same timeline.

- [node-opcua/node-opcua](https://github.com/node-opcua/node-opcua) ![](https://shvyac.github.io/b/node-opcua/node-opcua.svg) - OPC UA client and server in TypeScript / Node.js.
- [FreeOpcUa/opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) ![](https://shvyac.github.io/b/FreeOpcUa/opcua-asyncio.svg) - OPC UA library for Python (asyncio).
- [emqx/neuron](https://github.com/emqx/neuron) ![](https://shvyac.github.io/b/emqx/neuron.svg) - Industrial connectivity server: PLC and fieldbus protocols to MQTT.
- [open62541/open62541](https://github.com/open62541/open62541) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/open62541/open62541.svg) - C implementation of OPC UA (IEC 62541) for embedding machine signals in edge devices; MPL-2.0.
- [Edgenesis/shifu](https://github.com/Edgenesis/shifu) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Edgenesis/shifu.svg) - Kubernetes-native IoT gateway that exposes PLCs, cameras and OPC UA devices as digital twins.

---

## MES, OEE and Shop-Floor Records

Where production, quality and downtime records live, and where camera findings should be written back.

- [crbnos/carbon](https://github.com/crbnos/carbon) ![](https://shvyac.github.io/b/crbnos/carbon.svg) - Open-source manufacturing ERP, MES and QMS with shop floor, quality and lot/serial traceability.
- [Mes-Open/OpenMes](https://github.com/Mes-Open/OpenMes) ![](https://shvyac.github.io/b/Mes-Open/OpenMes.svg) - Open-source MES for small and mid-sized manufacturers: planning, shop-floor tracking and OEE (AGPL-3.0).
- [sharp-007/ChatBI_OEE](https://github.com/sharp-007/ChatBI_OEE) ![](https://shvyac.github.io/b/sharp-007/ChatBI_OEE.svg) - OEE dashboard with conversational AI analysis (Chinese).

---

## Industrial AI Agents and Knowledge Retrieval

Agents that read the ontology, the event history and the documents, and answer management and shop-floor questions.

- [aitomatic/openssa](https://github.com/aitomatic/openssa) ![](https://shvyac.github.io/b/aitomatic/openssa.svg) - Small specialist agents with a domain-aware neurosymbolic architecture for industrial problem solving.
- [iduyuhe/zhiyan-evolviq](https://github.com/iduyuhe/zhiyan-evolviq) ![](https://shvyac.github.io/b/iduyuhe/zhiyan-evolviq.svg) - Industrial agent platform with 25 agents across line, management and supply chain (OEE, quality traceability, predictive maintenance); MCP, OPC UA / Modbus / MQTT and a Neo4j knowledge graph (Chinese).
- [microsoft/PIKE-RAG](https://github.com/microsoft/PIKE-RAG) ![](https://shvyac.github.io/b/microsoft/PIKE-RAG.svg) - Specialized knowledge and rationale augmented generation for industrial domains (archived).

---

## Lean and Kaizen AI Tools

Agents and skills that turn findings into problem solving: 5 Whys, A3 reports, TBP coaching.

- [awesome-skills/5-whys-skill](https://github.com/awesome-skills/5-whys-skill) ![](https://shvyac.github.io/b/awesome-skills/5-whys-skill.svg) - Claude Code skill for 5 Whys root cause analysis based on the Toyota Production System.
- [artsmalley/skills](https://github.com/artsmalley/skills) ![](https://shvyac.github.io/b/artsmalley/skills.svg) - Agent skills for Lean Thinking and TPS methods, starting with TBP problem-solving coaching, by Art Smalley.
- [manojsurapaneni/manufacturing-ops-skills](https://github.com/manojsurapaneni/manufacturing-ops-skills) ![](https://shvyac.github.io/b/manojsurapaneni/manufacturing-ops-skills.svg) - AI tools that draft Toyota-style A3 reports in seconds, built by an operations director.
- [hypergraphdev/abs-skills](https://github.com/hypergraphdev/abs-skills) ![](https://shvyac.github.io/b/hypergraphdev/abs-skills.svg) - Agent skill with lean and operational-excellence methods, sources and operations diagnosis.
- [nealwidener/monozukuri](https://github.com/nealwidener/monozukuri) ![](https://shvyac.github.io/b/nealwidener/monozukuri.svg) - An AI council of 13 lean and quality voices (Deming, Ohno, Shingo, Juran and more) for advice.

---

## Datasets and Benchmarks

- [Egocentric-10K (Hugging Face)](https://huggingface.co/datasets/builddotai/Egocentric-10K) - Large egocentric video dataset collected only in real factories; useful for work analysis and VLM evaluation (Apache-2.0, gated).
- [jam-cc/MMAD](https://github.com/jam-cc/MMAD) ![](https://shvyac.github.io/b/jam-cc/MMAD.svg) - Benchmark for multimodal LLMs in industrial anomaly detection (ICLR 2025).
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

- [M-3LAB/awesome-industrial-anomaly-detection](https://github.com/M-3LAB/awesome-industrial-anomaly-detection) ![](https://shvyac.github.io/b/M-3LAB/awesome-industrial-anomaly-detection.svg) - Papers and datasets for industrial image anomaly and defect detection.
- [jonathanwvd/awesome-industrial-datasets](https://github.com/jonathanwvd/awesome-industrial-datasets) ![](https://shvyac.github.io/b/jonathanwvd/awesome-industrial-datasets.svg) - Public industrial datasets.
- [jinwchoi/awesome-action-recognition](https://github.com/jinwchoi/awesome-action-recognition) ![](https://shvyac.github.io/b/jinwchoi/awesome-action-recognition.svg) - Action recognition resources.
- [HighFiveDetroit/awesome-industrial](https://github.com/HighFiveDetroit/awesome-industrial) ![](https://shvyac.github.io/b/HighFiveDetroit/awesome-industrial.svg) - Industry 4.0 research, events and open-source projects (not updated since 2021).
- [fendouai/awesome-embodied-ai](https://github.com/fendouai/awesome-embodied-ai) ![](https://shvyac.github.io/b/fendouai/awesome-embodied-ai.svg) - Curated robot hardware, simulation, learning datasets and manipulation benchmark references.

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
