# Microsoft AI Agents Hackathon 2025 – Project Report

**Participant:** Mithradevi K  
**Hackathon:** Microsoft AI Agents Hackathon 2025  
**Project Title:** *Whisperwynd – World-Building and Story Generation using Microsoft AI Agents*  
**Personal Repository:** [Whisperwynd-Forge](https://github.com/MITHRADEVIK3009/Whisperwynd-Forge)  
**Original Repository:** [Whisperwynd-Story-Generator](https://github.com/BhaskarDasari/Whisperwynd-Story-Generator)  
**Inspiration:** [Ink & Quill](https://inkandquill.io)

---

## 1. Theme and Objective

The **Microsoft AI Agents Hackathon 2025** aimed to explore innovative ways to build **AI-driven experiences using Microsoft Copilot, MCP Server, and Adaptive Cards**.

Our project, **Whisperwynd**, explored the theme:  
> “Generated Content Creation to Supplement World-Building and Storytelling.”

### Objective
To develop a creative AI storytelling system that:
- Enables users to design unique fantasy personas and interactive stories.  
- Uses Microsoft Adaptive Cards to visually represent characters and events.  
- Employs intelligent context management to evolve stories dynamically.  

This project later became a conceptual foundation for **[Ink & Quill](https://inkandquill.io)**, an AI storytelling platform led by the same team.

---

## 2. Project Overview

**Whisperwynd** is an interactive storytelling tool that brings world-building to life using **AI agents**.  
It integrates **Microsoft Copilot, MCP servers, and Adaptive Cards** to generate personalized, evolving storylines.

### Features
- **Dynamic Personas:** Users can choose AI-driven characters, each with distinct backstories and roles.  
- **Adaptive Story Flow:** The story evolves based on user input and AI reasoning.  
- **Visual Representation:** Adaptive Cards display dialogue, persona info, and decisions in real-time.  
- **Secure Architecture:** Environment variables and structured JSON files ensure maintainability and safety.

### Technologies Used
| Component | Description |
|------------|--------------|
| **Python (Flask/FastAPI)** | Backend service and MCP interface |
| **Adaptive Cards (JSON)** | Dynamic UI for user-story interaction |
| **Microsoft Copilot + MCP Server** | Orchestrates the AI agent ecosystem |
| **OpenRouter-compatible LLMs** | Story and dialogue generation |
| **Azure Environment Variables** | Security and configuration management |

---

## 3. Team Members

- [Eric Silver](https://github.com/ARGENTQUEST) – Team Lead & LLM Architect  
- [Bhaskar Dasari](https://github.com/BhaskarDasari) – Project Owner & Backend Developer  
- [Ahmed Mordi](https://github.com/ahmedmmordi) – AI Integration & Testing  
- [Mithradevi K](https://github.com/MITHRADEVIKcse2023) – UI/UX Enhancements & Adaptive Card Development  

---

## 4. My Role and Contributions

Although the main repository was maintained by the core team, I developed and refined my contributions through my forked version,  
👉 [**Whisperwynd-Forge**](https://github.com/MITHRADEVIK3009/Whisperwynd-Forge).

### Key Areas of Contribution
#### a) Code & Structure Enhancements
- Cleaned unused imports and refactored functions in `app.py`.  
- Shifted from `.env` to **environment variables** for security.  
- Used `deque` and `defaultdict` for in-memory caching.  

#### b) Adaptive Card & Persona System
- Expanded `GetPersonas.json` with character roles, avatars, and detailed descriptions.  
- Improved **Adaptive Card layout** for better visual flow.  
- Added validation and fallback handling for incomplete persona data.  

#### c) Metadata and Configuration
- Enhanced `bot.xml` with metadata (author, maintainer, version).  
- Moved credentials to environment variables for safety.  
- Documented setup steps for reproducibility.  

#### d) Testing
- Generated **GUIDs** locally and tested adaptive cards in browser.  
- Verified functionality of persona cards and MCP integration.

---

## 5. Collaboration and Learning

Working alongside **Eric Silver**, **Bhaskar Dasari**, and **Ahmed Mordi** provided valuable exposure to:
- Building **agent-based architectures** using Microsoft’s AI tools.  
- Understanding **context flow** and **multi-agent LLM coordination**.  
- Practicing secure, modular, and scalable backend design.  

> *“Your contribution was centered on understanding how to integrate UI Cards inside Microsoft Copilot.”* — Eric Silver

Eric’s mentorship and feedback encouraged me to explore advanced LLM design through public projects like  
[**FASTAPILLM**](https://github.com/argentquest/FASTAPILLM).

---

## 6. Outcomes and Impact

### Achievements
- Improved the adaptability and modularity of Whisperwynd’s architecture.  
- Strengthened skills in **secure configuration, UI/UX in AI systems**, and **cross-collaboration**.  
- Gained hands-on experience with **Microsoft Copilot Agent Framework**.

### Personal Growth
This hackathon helped me build confidence in:
- Designing with purpose under real-world deadlines.  
- Integrating AI models in practical storytelling use cases.  
- Communicating technical progress effectively across teams.

---

## 7. Future Roadmap
- Create an interactive dashboard with persona-switching and real-time updates.  
- Implement context memory persistence using Redis or PostgreSQL.  
- Add support for multimodal inputs (voice/text/image).  
- Prepare demo documentation with setup instructions and visuals.

---

## 8. References
- [Whisperwynd Story Generator – Main Repo](https://github.com/BhaskarDasari/Whisperwynd-Story-Generator)  
- [Whisperwynd Forge – Personal Repo](https://github.com/MITHRADEVIK3009/Whisperwynd-Forge)  
- [FASTAPILLM by Eric Silver](https://github.com/argentquest/FASTAPILLM)  
- [Ink & Quill Platform](https://inkandquill.io)  

---

### Submitted by  
**Mithradevi K**    

 [LinkedIn](https://www.linkedin.com/in/mithradevi-k-63b4642b5/)  
 [GitHub](https://github.com/MITHRADEVIK3009)  
 [Medium](https://medium.com/@mithradevi)
