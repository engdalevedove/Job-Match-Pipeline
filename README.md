# 🎯 Job-Match-Pipeline

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-SHA--256%20Deduplication-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Serverless%20CI%2FCD-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Telegram Bot](https://img.shields.io/badge/Telegram-Real--Time%20Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

> **Pipeline ETL automatizado em Python para coleta, ranqueamento por aderência técnica (*weighted scoring*), deduplicação idempotente e entrega de alertas de vagas em tempo real via Telegram.**

---

## 💡 O Problema & A Solução

Acompanhar diariamente centenas de vagas no LinkedIn e no Indeed exige triagem manual repetitiva, gera fadiga de busca e faz com que boas oportunidades passem despercebidas nas primeiras horas de publicação.

O **Job-Match-Pipeline** transforma essa busca em um fluxo de dados autônomo:
1. **Coleta Multi-Perfil:** Extrai oportunidades de múltiplas frentes (Remoto Brasil, Presencial/Híbrido Regional e Remoto Global) sem depender de login na conta pessoal.
2. **Motor de Scoring Ponderado:** Avalia título e descrição da vaga via expressões regulares (*word boundaries*), atribuindo pesos específicos às *hard skills* e descartando senioridades ou escopos fora do alvo.
3. **Garantia de Idempotência:** Gera um hash criptográfico (`SHA-256`) por vaga e persiste o histórico em banco **SQLite** versionado via CI/CD, garantindo **zero notificações duplicadas**.
4. **Execução 100% Serverless:** Roda automaticamente todos os dias às **08:00 (BRT)** via **GitHub Actions** e envia apenas as vagas de alta aderência direto no celular pelo **Telegram Bot API**.

---

## 🏗 Arquitetura do Pipeline

```mermaid
flowchart LR
    A[GitHub Actions Cron] --> B[Scraper Resiliente\nLinkedIn & Indeed]
    B --> C[Scoring Ponderado &\nFiltros Negativos]
    C --> D[(SQLite State DB\nSHA-256 Deduplication)]
    D -->|Apenas Vagas Inéditas| E[Telegram Bot API\nAlertas em Tempo Real]
```

## ⚙️ Engenharia & Decisões Técnicas

- **Resiliência contra Rate Limiting (`src/scraper.py`):** Implementação de intervalos aleatórios (*jitter*) entre requisições e tratamento isolado de exceções por termo/fonte — se um portal oscilar, o restante do pipeline conclui normalmente.
- **Desacoplamento por Configuração (`config/profile_config.yaml`):** Regras de negócio, termos de busca, pesos das competências (`Python`, `SQL`, `Power BI`, `DAX`, `Looker`, `GCP`, `ETL/ELT`, `Automação`) e palavras de exclusão ficam isolados em YAML, permitindo adaptar o pipeline para qualquer profissão sem alterar o código-fonte.
- **Estado Versionado sem Infraestrutura Externa (`daily_job_scraper.yml`):** O workflow do GitHub Actions executa o ETL, atualiza o `data/jobs_history.db` e realiza o commit automático do novo estado no repositório (`[skip ci]`), mantendo custo zero de hospedagem.

---

## 📂 Estrutura do Projeto

```text
Job-Match-Pipeline/
├── .github/workflows/
│   └── daily_job_scraper.yml   # Orquestração agendada e commit de estado (CI/CD)
├── config/
│   └── profile_config.yaml     # Perfis de busca, pesos das skills e filtros
├── data/
│   └── jobs_history.db         # Banco SQLite para controle de idempotência
├── src/
│   ├── __init__.py
│   ├── database.py             # Persistência SQLite e hashing SHA-256
│   ├── matcher.py              # Engine de scoring ponderado e filtro de senioridade
│   ├── notifier.py             # Formatação Markdown e disparo via Telegram API
│   ├── scraper.py              # Extração multi-fonte com mitigação de HTTP 429
│   └── main.py                 # Orquestrador principal do pipeline ETL
├── .env.example                # Template de variáveis de ambiente
├── .gitignore
├── requirements.txt
└── README.md
```
---

## 🚀 Como Replicar 

1. Instalação Local

git clone [https://github.com/engdalevedove/Job-Match-Pipeline.git](https://github.com/engdalevedove/Job-Match-Pipeline.git)
cd Job-Match-Pipeline

python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env   

2. Configuração e Execução 

Crie um bot no Telegram via @BotFather e obtenha seu CHAT_ID via @userinfobot.

Preencha TELEGRAM_BOT_TOKEN e TELEGRAM_CHAT_ID no arquivo .env.

Personalize suas skills e termos em config/profile_config.yaml e execute:

python -m src.main

3. Deploy Automatizado (GitHub Actions)
Cadastre TELEGRAM_BOT_TOKEN e TELEGRAM_CHAT_ID em Settings > Secrets and variables > Actions no seu repositório. O pipeline executará diariamente de forma autônoma.

## 👩‍💻 Autora
Tatiani Cristina Dalevedove — Engenheira de Produção & Cientista de Dados | Especialista em BI, SQL, Python e Automação de Processos.
