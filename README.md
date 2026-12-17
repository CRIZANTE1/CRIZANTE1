<div align="center">

# Cristian Carlos — AI Solutions & MLOps

**Engenharia de IA Aplicada • Treinamento de Modelos (Computer Vision) • Infraestrutura GPU em Nuvem (GCP) • Agentes Autônomos Local-First**

[![AI Solutions](https://img.shields.io/badge/Focus-AI_Solutions_%26_MLOps-0f172a?style=flat-square)](https://github.com/CRIZANTE1)
[![Computer Vision](https://img.shields.io/badge/Vision-YOLO_%7C_PyTorch_%7C_Multimodal_LLMs-10b981?style=flat-square)](https://github.com/CRIZANTE1/vision-seg)
[![Cloud GPU](https://img.shields.io/badge/Cloud_GPU-GCP_(T4_%2F_L4_%2F_V100)_%7C_Azure-0078D4?style=flat-square&logo=googlecloud&logoColor=white)](https://github.com/CRIZANTE1/vision-seg/blob/main/docs/TREINAMENTO_GCP_GPU.md)
[![Privacy](https://img.shields.io/badge/Architecture-Local--First_%26_LGPD-6366f1?style=flat-square)](https://github.com/CRIZANTE1/openbot-azflow-windows)

</div>

---

## Especialidades & Engenharia Aplicada

Construo **sistemas de IA ponta a ponta prontos para produção** — do provisionamento de VMs GPU na nuvem e treinamento de modelos de Visão Computacional até agentes autônomos locais e aplicativos nativos:

| Área | O que eu projeto e opero |
| :--- | :--- |
| **Visão Computacional & Treinamento de Modelos** | Curadoria de datasets, treinamento e *fine-tuning* de modelos **YOLO** (PyTorch / Ultralytics), rastreamento multi-objeto (**ByteTrack**), validação por **LLMs Multimodais** e inferência acelerada em **NVIDIA CUDA** e **Apple Silicon MPS**. |
| **Infraestrutura Cloud GPU & MLOps (GCP)** | Provisionamento e automação de **VMs GPU no Google Cloud Platform** (NVIDIA T4 / L4 / V100), pipelines paralelos de treino e renderização em GPU, gestão de custos e empacotamento reproduzível. |
| **Agentes Autônomos Local-First & MCP** | Orquestração de agentes via **Model Context Protocol (MCP)**, *lazy skills* sob demanda, execução local com **Gemma / llama.cpp (Vulkan & Metal)** e grafos em **SQLite** com *Privacy by Design* (LGPD). |
| **Automação Enterprise & Apps Nativos** | Engenharia no **Microsoft Azure**, **Power Automate**, **Power Apps Code Apps**, **Copilot Studio** e **Dataverse**, além de apps nativos em **Swift / SwiftUI (macOS)**, **TypeScript** e **Python**. |

---

## Projetos Open-Source em Destaque

### 1. [VisionSeg](https://github.com/CRIZANTE1/vision-seg) — Computer Vision + Multimodal LLM + macOS SwiftUI
> Plataforma completa de monitoramento operacional de EPIs em tempo real unindo inferência **YOLO (CUDA / Apple MPS)**, **ByteTrack**, avaliação por **LLM Multimodal**, app nativo **macOS SwiftUI** e guia reproduzível de **treinamento em VM GPU no GCP**.

- **Engine Python (FastAPI + WebSocket + MJPEG):** streams RTSP *zero-lag*, modo híbrido anti-falso positivo e regras de negócio em `YAML` com *hot-reload*.
- **Treinamento GPU:** CLI pronta para **NVIDIA CUDA (GCP / RTX)** e **Apple MPS** (`training/train.py`).
- **Segurança & LGPD:** zero reconhecimento facial, credenciais isoladas no **macOS Keychain** e zero dados privados no repositório.

### 2. [OpenBot AzFlow Windows](https://github.com/CRIZANTE1/openbot-azflow-windows) — Local-First AI Agent para Azure & Power Platform
> Agente único open-source (**Apache 2.0**) para criação, simulação *dry-run*, validação em grafo SQLite e publicação de fluxos no **Power Automate & Azure Logic Apps** rodando **100% local no Windows x64**.

- **IA Local:** provisionamento automático de `llama-server` (Vulkan) + **Gemma 4 E2B IT** (`127.0.0.1:8080`).
- **SQLite Flow Graph:** 40 fluxos reais decompostos em 995 nós e 982 arestas (< 400 tokens por consulta) + 18 *lazy skills* sob demanda + servidor **MCP**.
- **Segurança & LGPD:** OAuth 2.0 PKCE, cofre DPAPI/AES-256-GCM, mascaramento de PII e exclusão local (Art. 18).

---

## Stack Técnico

**IA, Visão Computacional & Cloud GPU**  
![Python](https://img.shields.io/badge/Python-1e293b?style=flat-square&logo=python&logoColor=3776AB)
![PyTorch](https://img.shields.io/badge/PyTorch_%2F_YOLO-1e293b?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![Google Cloud](https://img.shields.io/badge/GCP_GPU_VMs-1e293b?style=flat-square&logo=googlecloud&logoColor=4285F4)
![NVIDIA CUDA](https://img.shields.io/badge/CUDA_%2F_Apple_MPS-1e293b?style=flat-square&logo=nvidia&logoColor=76B900)
![Local LLMs](https://img.shields.io/badge/Gemma_%2F_llama.cpp-1e293b?style=flat-square)
![MCP](https://img.shields.io/badge/MCP_Protocol-1e293b?style=flat-square)

**Apps, Backend & Automação**  
![Swift](https://img.shields.io/badge/Swift_%2F_SwiftUI-1e293b?style=flat-square&logo=swift&logoColor=F05138)
![TypeScript](https://img.shields.io/badge/TypeScript-1e293b?style=flat-square&logo=typescript&logoColor=3178C6)
![FastAPI](https://img.shields.io/badge/FastAPI-1e293b?style=flat-square&logo=fastapi&logoColor=009688)
![Azure](https://img.shields.io/badge/Azure_%26_Power_Platform-1e293b?style=flat-square&logo=microsoftazure&logoColor=0078D4)
![SQLite](https://img.shields.io/badge/SQLite-1e293b?style=flat-square&logo=sqlite&logoColor=003B57)
![Docker](https://img.shields.io/badge/Docker-1e293b?style=flat-square&logo=docker&logoColor=2496ED)

---

<div align="center">
<sub>Do treino de modelos em GPU na nuvem ao software nativo rodando em produção.</sub>
</div>
