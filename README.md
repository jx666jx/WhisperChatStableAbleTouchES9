# WhisperChatStableAbleTouchES9

An AI-powered generative image creation system orchestrated by TouchDesigner, integrating voice commands, ChatGPT, Stable Diffusion, Ableton, and audio visualization.

---

## Project Overview

**WhisperChatStableAbleTouchES9** started with a simple concept: verbally request image prompts from ChatGPT, trigger Stable Diffusion image generation, and manipulate those images while making noise with Eurorack.

Development started in February 2024 with the last version updated in January 2026 (`v1163`). After many hours of development, a healthy dose of feature creep, and 30,000+ generated images, this project has become a fun to use real-time creative platform that brings multiple other tools and platforms together. TouchDesigner serves as the central orchestrator, coordinating OpenAI’s Whisper and ChatGPT, Stable Diffusion, Ableton Live, and Zwobot to deliver audio‑reactive AI driven visuals.

While TouchDesigner can handle many audio‑reactive tasks on its own, this path seemed more approachable to learn about all these tools simultaneously.

The stack originally targeted AUTOMATIC1111/stable‑diffusion‑webui, which no longer appears to be under active development. A rewrite for this project using ComfyUI with all the lessons learned from the outset might happen. Might.

---

## How It Works

### Workflow

1. **Audio Input** → Record voice request → Send to OpenAI Whisper for transcription
2. **Prompt Generation** → ChatGPT Assistant processes transcribed text → Creates Stable Diffusion prompts
3. **Image Creation** → Prompts sent to Stable Diffusion (Txt2Img or Img2Img)
4. **Visual Output** → Generated images streamed via Syphon to Zwobot for live performance
5. **Audio Source** → Modular audio signals manipulate Zwobot parameters
6. **Streaming** → Zwobot sends video via Syphon to OBS

### Workflow Diagram

```mermaid
%%{init: { 'flowchart': { 'curve': 'linear', 'nodeSpacing': 40,
'rankSpacing': 45 }, 'themeCSS': '.edgeLabel, .edgeLabel tspan {
font-size: 11px; }' } }%%
graph
    A["🎤 Voice Request"] -->|Record Audio| B["OpenAI Whisper"]
    B -->|Transcribe Text| C["OpenAI ChatGPT<br/>Assistant"]
    C -->|Create Prompt| D{Image Source}

    D -->|Txt2Img| E["Stable Diffusion"]
    D -->|Img2Img| E["Stable Diffusion"]
    E -->|Images| G["TouchDesigner"]
    G["TouchDesigner"] -->|Img2Img Source| D
    G -->|Control| E
    G -->|Syphon| H["Zwobot"]
    G -->|Syphon| O
    G <-->|Control| N["Ableton Live"]
    G <-->|Control/Status| F

    F["🎛️ Ableton Push"] <-->|Control/Status| N


    Q["📱 iPad"] <-->|Control/Status| G

    I["🎛️ Eurorack<br/>(ES9)"] <-->| Audio/Control | N

    N -->|Audio/Control| H
    N -->|Control| O["OBS"]


    H -->|Syphon| O


    K[/Image Archive /<br>Camera Feed/] -->| Optional Image Sources | G

    O["OBS"] -->|A/V Stream| J["YouTube"]


    N -->|Audio| P["Loopback"] -->|Audio| O


    %% Group controllers and instruments to align on same row
    subgraph hardware
        direction LR
        F
        I
        Q
    end

    %% more vivid colors for contrast
    %% Voice Request -> Light Blue
    style A fill:#90CAF9,stroke:#000,color:#000
    %% OpenAI (Whisper, ChatGPT) -> Teal
    style B fill:#10A37F,stroke:#000,color:#fff
    style C fill:#10A37F,stroke:#000,color:#fff
    %% Stable Diffusion -> Purple
    style E fill:#7E57C2,stroke:#000,color:#fff
    %% TouchDesigner -> Orange
    style G fill:#FF9800,stroke:#000,color:#000
    %% Zwobot (Ableton) -> Dark Blue
    style H fill:#1E3A8A,stroke:#000,color:#fff
    %% Modular Synth -> Light Blue
    style I fill:#90CAF9,stroke:#000,color:#000
    %% YouTube -> Red
    style J fill:#D32F2F,stroke:#000,color:#fff
    %% TouchDesigner -> Orange
    style K fill:#FF9800,stroke:#000,color:#000,font-size:12px
    %% Ableton (Push/Live) -> Dark Blue
    style F fill:#1E3A8A,stroke:#000,color:#fff
    style N fill:#1E3A8A,stroke:#000,color:#fff
    %% iPad (TMote) -> Blue Grey
    style Q fill:#607D8B,stroke:#000,color:#fff
    %% OBS -> Near Black
    style O fill:#1F2937,stroke:#000,color:#fff
    %% Loopback -> Light Blue-Green
    style P fill:#4DD0E1,stroke:#000,color:#000
```

### Feature list

- Image Archive: Access archives of previously generated images
- Image Playback Control: speed, direction, patterns, synced to Ableton BPM
- Img2Img Manipulation: Real-time effects (crossfade, zoom, rotate)
- Image Blending: Crossfade between Img2Img sources (archive, cache, camera, live feed)
- Favorites System: Save and recall start/stop points for archived image sequences
- Multiple Menu Layouts: Optimized UI for different aspects of workflow
- Push Control: Ableton Push integration for triggering TD events and receiving feedback
- iOS Control: Menu system streamed to iPad via TMote
- OBS Integration: Ableton Push User Port MIDI for OBS control
- VPN Detection: Stream-ready warnings with one-click VPN toggle
- Cost Tracking: Calculation of the approximate OpenAI API usage costs
- Customizable Agents: Switch between multiple ChatGPT Assistant primer presets
- Plus many more subtle usability features

---

## Startup & Configuration

This project uses **[appstack](https://github.com/jx666jx/appstack)** to manage the complex application startup sequence.

Applications must launch in the correct order with specific profiles, project files, and configurations. Rather than manually managing this, `appstack` automates the entire startup/shutdown process for the application stack.

---

## Tech Stack

### Software

| Component                                                                         | Version     | Purpose                       |
| --------------------------------------------------------------------------------- | ----------- | ----------------------------- |
| [TouchDesigner](https://derivative.ca/download/archive)                           | v2025.33070 | Central orchestrator          |
| [Ableton](https://www.ableton.com)                                                | 12.4.3      | Audio production & sync       |
| [Stable Diffusion WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | v1.10.1     | Image generation backend      |
| [OBS](https://www.obsproject.com)                                                 | 32.0.4      | Streaming                     |
| [TDDiffusionAPI](https://github.com/olegchomp/TDDiffusionAPI)                     | 2.1.1       | Stable Diffusion API bridge   |
| [Whisper plugin](https://www.patreon.com/posts/text-to-speech-103877518)          | (Patreon)   | Audio transcription           |
| [ChatGPT plugin](https://www.patreon.com/posts/chatgpt-plugin-118027526)          | (Patreon)   | Prompt generation             |
| [Zwobot](https://www.zwobotmax.com)                                               | v3.1        | Audio reactive visualizations |
| [TMote](https://apps.apple.com/gb/app/tmote/id1606989131)                         | v1          | iOS remote control            |
| [OpenAI API](https://openai.com/api)                                              | —           | Whisper & ChatGPT services    |

### Hardware

- **Mac Studio M2 Ultra** - 128GB RAM

---

## Live Streams

| date       | url                                                                                   | notes                  |
| ---------- | ------------------------------------------------------------------------------------- | ---------------------- |
| 2025-02-08 | [@jxsmith666 - modular is ending the world](https://www.youtube.com/live/FCFYyc2Gp0U) | POC functionality test |
