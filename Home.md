# EsponJÁ — Wiki Oficial do Projeto

Bem-vindo(a) à wiki técnica do **EsponJÁ**! Este espaço documenta a arquitetura, o modelo de dados, a segurança e os fluxos de negócio da plataforma. O objetivo é que qualquer pessoa nova no time consiga entender o sistema de ponta a ponta sem precisar ler o código-fonte inteiro primeiro.

**Páginas da Wiki:**
1. [Home / Overview](./00-Home-Overview.md) — você está aqui
2. [Modelagem de Dados](./01-Modelagem-de-Dados.md)
3. [Autenticação e Segurança](./02-Autenticacao-e-Seguranca.md)
4. [Fluxos de Negócio](./03-Fluxos-de-Negocio.md)

---

## 1. O Problema e a Proposta de Valor

O mercado de serviços domésticos no Brasil (faxina, limpeza pesada, pós-obra etc.) ainda é, em grande parte, informal: contratações via grupos de WhatsApp, indicações de boca a boca, sem verificação de identidade, sem garantia de comparecimento e sem recurso caso o serviço seja malfeito.

Isso gera dois problemas simétricos:

- **Para o cliente**: insegurança em deixar um desconhecido entrar em casa, incerteza sobre pontualidade e qualidade, e nenhuma garantia formal em caso de problema.
- **Para o profissional**: dificuldade de construir uma reputação verificável e de conseguir uma demanda recorrente fora do boca a boca.

O **EsponJÁ** é um MVP de marketplace *trust-first* (confiança em primeiro lugar) que resolve isso conectando clientes urbanos a profissionais pré-verificados, substituindo a indicação informal por uma contratação curada e segura. Os pilares de valor (ver `Features.jsx`) são:

| Pilar | O que significa na prática |
|---|---|
| **Verificação de Identidade** | Todo profissional passa por checagem de antecedentes/identidade antes de entrar na base ativa (`Professional.is_verified`). |
| **Confirmação Ativa** | O sistema formaliza e rastreia o agendamento (`ServiceRequest`), reduzindo faltas e permitindo penalização. |
| **Avaliações Verificadas** | `rating` e `review_count` do profissional só existem a partir de serviços de fato realizados na plataforma. |
| **Garantia de Refação** | Suporte ativo em caso de serviço malfeito (processo operacional, hoje gerido fora do sistema). |

## 2. Stack Tecnológico

| Camada | Tecnologia |
|---|---|
| **Frontend** | React 18 + Vite, React Router DOM v7, Axios, Lucide Icons, React Markdown |
| **Backend** | Python 3.11+, FastAPI, SQLModel (SQLAlchemy + Pydantic), Uvicorn |
| **Banco de Dados** | PostgreSQL gerenciado via **Neon** (produção) / SQLite (desenvolvimento local) |
| **Autenticação** | JWT (`PyJWT`) transportado em Cookie `HttpOnly`, senhas com hash `bcrypt` |
| **Automação de E-mails** | **n8n** (self-hosted via Docker) + credencial SMTP |
| **IA / Chatbot** | Google Gemini API (`gemini-2.5-flash`) via SDK `google-genai`, com **Function Calling** |
| **Rate Limiting** | `slowapi` |
| **Hospedagem Frontend** | Vercel |
| **Hospedagem Backend** | Render |
| **Containers locais** | Docker / `docker-compose` (n8n + Postgres do n8n) |
| **Licença** | AGPL-3.0 |

## 3. Arquitetura Macro

O diagrama abaixo mostra como as peças se conectam. O Frontend nunca fala diretamente com o n8n ou com o Gemini — tudo passa pelo Backend, que atua como orquestrador central.

```mermaid
flowchart LR
    subgraph ClientSide["Cliente / Navegador"]
        FE["React + Vite<br/>(hospedado na Vercel)"]
    end

    subgraph ServerSide["Backend"]
        API["FastAPI + SQLModel<br/>(hospedado no Render)"]
    end

    subgraph DataLayer["Persistência"]
        DB[("PostgreSQL<br/>via Neon")]
    end

    subgraph Automation["Automação de E-mail"]
        N8N["n8n<br/>(container Docker)"]
        SMTP["Servidor SMTP"]
    end

    subgraph AI["Inteligência Artificial"]
        GEMINI["Google Gemini API<br/>(gemini-2.5-flash)"]
    end

    FE -- "HTTPS + Cookie HttpOnly<br/>/api/*" --> API
    API -- "SQL via SQLModel/SQLAlchemy" --> DB
    API -- "POST /webhook/waitlist-esponja" --> N8N
    N8N -- "Envio de e-mail (código de acesso)" --> SMTP
    API -- "Function Calling<br/>tools=[create_booking]" --> GEMINI
    GEMINI -- "Texto de resposta + chamada de função" --> API
```

**Pontos-chave da arquitetura:**

- O Frontend nunca guarda token em `localStorage`. A sessão vive em um cookie `HttpOnly`, o que reduz a superfície de ataque a XSS (detalhes na página de [Autenticação e Segurança](./02-Autenticacao-e-Seguranca.md)).
- O `n8n` é hoje o único serviço de automação e cuida do envio de e-mails transacionais (ex.: código de "Primeiro Acesso" da lista de espera).
- O Gemini não conversa livremente com o banco: ele só consegue efetivamente criar um agendamento através de uma função Python explícita e controlada (`create_booking`), exposta como *tool* — o modelo nunca executa SQL diretamente.
- Existe também um caminho de deploy alternativo via `api/index.py` + `vercel.json`, que permite rodar o FastAPI como função serverless na própria Vercel (montando o Frontend e a API sob o mesmo domínio). O deploy "oficial" documentado no `client/README.md`, porém, usa **Render** para o backend e **Neon** para o banco, com o Frontend na Vercel consumindo a API via `VITE_API_URL`.

## 4. Estrutura de Pastas (visão geral)

```text
esponja/
├── client/            # Frontend React + Vite
│   └── src/
│       ├── components/  # Blocos reutilizáveis (Navbar, Hero, CTA, Chatbot...)
│       ├── pages/        # Telas ligadas a rotas (Login, ClientHome, ProviderHome...)
│       └── services/     # api.js — instância Axios central
├── server/            # Backend FastAPI
│   ├── main.py          # Rotas da API
│   └── app/
│       ├── auth.py        # Criação/validação de JWT
│       ├── database.py    # Engine SQLModel + criação de tabelas
│       ├── models.py      # Entidades (tabelas)
│       ├── schemas.py     # Modelos de resposta (Pydantic)
│       └── utils/chatbot.py  # Integração com Gemini
├── n8n_workflows/     # Export do workflow de automação de e-mail
└── docker-compose.yml # Sobe n8n + Postgres do n8n localmente
```

Continue para [Modelagem de Dados →](./01-Modelagem-de-Dados.md)
