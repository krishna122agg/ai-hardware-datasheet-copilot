# ai-hardware-datasheet-copilot
Visual helper for dig# AI Hardware & Datasheet Troubleshooting Copilot

An AI-powered engineering assistant built using Retrieval-Augmented Generation (RAG) to help Electrical & Computer Engineering students verify pinouts, check voltage limits, and generate safe breadboard wiring diagrams directly from official hardware datasheets.

## Live Demo
Try the interactive AI assistant here: [Launch AI Copilot](https://udify.app/chat/WmGVKFDxznf3wjbe)

## Key Features
- **Datasheet-Grounded Responses:** Retrieves exact specifications from official ESP32, DHT11, and HC-SR04 datasheets to prevent AI hallucinations.
- **Hardware Safety Guardrails:** Automatically flags 3.3V vs. 5V logic mismatches and recommends voltage dividers to protect microcontroller pins.
- **Visual Wiring Output:** Generates structured pin-to-pin wiring flowcharts using Mermaid syntax.

## System Architecture

```mermaid
flowchart LR
    A["Official PDF Datasheets<br/>ESP32, DHT11, HC-SR04"] -->|Chunking & Indexing| B[("Vector Knowledge Base")]
    C["Engineer Query<br/>Pinouts & Wiring"] --> D["Dify AI Chatflow"]
    B -->|Retrieves Exact Specs| D
    D -->|Applies 3.3V/5V Safety Rules| E["Wiring Guide &<br/>Visual Diagram"]
```

## Tech Stack
- **AI Orchestration & RAG:** Dify.ai (Chatflow)
- **Knowledge Base:** Official Component Datasheets (PDF Vector Indexing)
- **Visualizations:** Mermaid.jsital connections between several components
