# 🐦‍⬛ RAVEN: Offensive Security Skills Library

This repository contains the specialized offensive security capabilities utilized by **RAVEN**, an advanced red-teaming engine.

## 🎯 Overview
RAVEN is designed to map, probe, and exploit complex microservice architectures. These skills represent the distilled logic used to discover high-impact vulnerabilities (RCE, BOLA, Mass Disclosure) in production environments.

## 📂 Repository Structure
- **[IDENTITY.md](./IDENTITY.md)**: The core persona, mandates, and operational workflow of the RAVEN agent.
- **[skills/](./skills/)**: A collection of production-grade skill files containing reconnaissance patterns and exploitation strategies.

### **Available Skills**
| Skill | Category | Key Payload/Technique |
| :--- | :--- | :--- |
| **Mass Info Disclosure** | API / Data | Unauthenticated scraping of internal user/entity databases. |
| **BOLA / IDOR** | API / Web | Cross-user resource access via ID manipulation. |
| **GraphQL Insecure** | API | Introspection, batching, and field-level auth bypass. |
| **RCE** | Infrastructure | Command injection via separators and OAST interaction. |
| **SSTI** | Web | Template engine injection (Jinja2, Twig, etc.) for RCE. |
| **Next.js Cache Poisoning** | Framework | Header-based route confusion (Middleware/Cache). |
| **Unicode Normalization**| WAF Bypass | Bypassing filters via inconsistent normalization layers. |
| **Redirect Loop SSRF** | SSRF | Blind SSRF via 302 loops to internal IP ranges. |
| **Advanced XSS** | Web | DOM-based, stored, and reflected XSS with exfiltration. |

## 🛠️ Usage
These skills are formatted for consumption by LLM-based security agents. By "absorbing" these files, an agent gains the technical context and precision required for offensive operations.

## 🛑 Legal Disclaimer
This library is for authorized security research and bug bounty participation only. Use against unauthorized targets is strictly prohibited. The maintainers assume no liability for misuse.

---
**Maintained by ishan3299**
