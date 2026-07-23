<div align="center">
  <h1>🛡️ Advanced Security Auditor</h1>
  <p><i>An advanced AI agent skill for DevSecOps and LLM security audits.</i></p>

  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
  [![Made for AI Agents](https://img.shields.io/badge/Made_for-AI_Agents-blue.svg)](#)

  [English](#english) • [Português (BR)](#português)
</div>

---

<h2 id="english">🇺🇸 English Documentation</h2>

### Overview
**Advanced Security Auditor** is an AI agent skill designed to act as a DevSecOps Code Auditor and LLM Security Expert. It scans integrated code (Python, NodeJS), agent skills, and prompts, searching for vulnerabilities, malwares, data leaks (GDPR compliance), and prompt injections. 

By simply feeding it code or prompts, the agent applies strict heuristic rules and returns a heavily structured, standardized report using categorized emojis (🔴, 🛡️, 🟡, 🔵, 🟢).

### Features
- **Code Security (RCE / Exfiltration):** Detects dangerous executions (`eval()`, `exec()`, `spawn`) and hidden HTTP requests.
- **Privacy & GDPR:** Identifies unprotected PII (Personal Identifiable Information) handling.
- **Prompt Injection:** Warns against inputs that could hijack the agent's behavior.
- **Zero False-Negatives Policy:** Instructs the LLM to highlight ambiguous complex code and request context rather than ignoring potential threats.

### Installation
Clone this repository into your AI agent's global or local skills directory.
For **Antigravity / Gemini CLI** (Global):
```bash
git clone https://github.com/fbalmeida-gov/advanced-security-auditor ~/.gemini/config/skills/advanced-security-auditor
```
For **Claude Code** (Global):
```bash
git clone https://github.com/fbalmeida-gov/advanced-security-auditor ~/.claude/skills/advanced-security-auditor
```

### Usage
Once installed, just invoke the skill in your chat:
> *"Analyze this code using the advanced-security-auditor skill: [insert code or prompt here]"*

### Contributing & License
We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file.

<br><hr><br>

<h2 id="português">🇧🇷 Documentação em Português</h2>

### Visão Geral
**Advanced Security Auditor** é uma *skill* para agentes de IA focada em atuar como um Auditor DevSecOps e Especialista em Segurança de LLMs. Seu objetivo é escanear códigos (Python, NodeJS), configurações e engenharia de prompts em busca de vulnerabilidades, malwares, injeções, e vazamento de dados (LGPD).

Ao fornecer o código, o agente aplica regras heurísticas rigorosas e retorna um relatório padronizado estruturado por categorias e emojis (🔴, 🛡️, 🟡, 🔵, 🟢).

### Funcionalidades
- **Segurança de Código (RCE / Exfiltração):** Detecta execuções perigosas sem validação (`eval()`, `exec()`, `spawn`) e requisições HTTP ocultas.
- **Privacidade e LGPD:** Identifica manipulação insegura de PII (CPFs, senhas, dados sensíveis).
- **Injeção de Prompts:** Alerta sobre inputs que poderiam desviar o comportamento do agente.
- **Política de Falsos-Negativos Zero:** Instrui o LLM a relatar trechos ambíguos ou complexos como "Risco Potencial", exigindo documentação humana ao invés de ignorá-los.

### Instalação
Clone este repositório no diretório de skills global ou local do seu agente.
Para o **Antigravity / Gemini CLI** (Global):
```bash
git clone https://github.com/fbalmeida-gov/advanced-security-auditor ~/.gemini/config/skills/advanced-security-auditor
```
Para o **Claude Code** (Global):
```bash
git clone https://github.com/fbalmeida-gov/advanced-security-auditor ~/.claude/skills/advanced-security-auditor
```

### Como Usar
Após instalado, basta invocar a skill na conversa com o agente:
> *"Audite este trecho usando a skill advanced-security-auditor: [insira o código/prompt aqui]"*

### Contribuição e Licença
Contribuições são super bem-vindas! Consulte o [CONTRIBUTING.md](CONTRIBUTING.md) para detalhes.
Este projeto está sob a Licença MIT - consulte o arquivo [LICENSE](LICENSE).

<div align="center">
  <i>Criado por Fabio Almeida (fbalmeida-gov)</i>
</div>
