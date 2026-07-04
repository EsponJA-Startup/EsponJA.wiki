📋 O Problema e a Proposta de Valor
No cenário brasileiro atual, a contratação de serviços domésticos (como faxinas e limpezas gerais) sofre com profundas ineficiências estruturais decorrentes da informalidade. Os principais gargalos incluem:

Insegurança Crônica: Clientes enfrentam o receio de abrir suas residências para indivíduos desconhecidos sem qualquer tipo de checagem de antecedentes ou validação civil.

Volatilidade Operacional (Faltas): A ausência de compromisso formal resulta em taxas alarmantes de absenteísmo (as chamadas "faltas sem aviso"), desestruturando a rotina dos contratantes.

Assimetria de Informação: Avaliações e indicações costumam circular em canais informais (como grupos de WhatsApp), impossibilitando a validação de que os depoimentos são reais e baseados em transações legítimas.

O EsponJÁ elimina esses riscos por meio de uma plataforma baseada na cultura de "Trust-First" (Confiança em Primeiro Lugar). Nossa proposta de valor se apoia em quatro pilares fundamentais:

Verificação Rigorosa: Todo profissional parceiro passa por uma triagem criteriosa de documentação e antecedentes antes de ser ativado no catálogo.

Confirmação Ativa e Penalização de Absenteísmo: Monitoramento em tempo real dos agendamentos, aplicando regras rígidas de reputação para garantir assiduidade.

Avaliações 100% Verificadas: Histórico de desempenho transparente onde apenas clientes que efetivamente pagaram por um serviço específico podem avaliar o prestador.

Garantia de Refação de Serviço: Caso a entrega seja inadequada ou incompleta, a plataforma assegura o suporte imediato e a correção sem custos adicionais.

🛠️ Stack Tecnológico Completo
A stack do EsponJÁ foi projetada seguindo os princípios de desenvolvimento enxuto (Lean Startup), alta performance, tipagem estática opcional e escalabilidade serverless.

Frontend
React 18.3 (JavaScript / JSX): Biblioteca base para a construção da interface do usuário por meio de componentes modulares reutilizáveis.

Vite 8.0: Ferramenta de build de última geração que substitui os antigos bundlers (como Webpack), utilizando módulos ES nativos para oferecer Hot Module Replacement (HMR) instantâneo durante o desenvolvimento.

React Router DOM 7.14: Gerenciamento de rotas e navegação declarativa no lado do cliente.

Axios 1.15: Cliente HTTP para comunicação com a API do backend, configurado com interceptores globais para controle de sessões.

Lucide React: Biblioteca de ícones vetoriais consistentes em SVG.

Backend
Python 3.11: Linguagem de programação robusta escolhida por sua vasta gama de bibliotecas de inteligência artificial e ecossistema de servidores.

FastAPI 0.110: Framework web moderno de alta performance para a construção de APIs robustas. Garante validação nativa de dados via Pydantic e documentação interativa automatizada (/docs) via Swagger UI.

Uvicorn 0.29: Servidor web ASGI de alta velocidade para a execução da aplicação Python.

Slowapi: Mecanismo de Rate Limiting baseado no algoritmo Token Bucket para proteção de endpoints críticos contra abusos e ataques de força bruta.

Banco de Dados e Persistência
SQLModel 0.0.16: ORM (Object-Relational Mapping) moderno que une o poder do SQLAlchemy Core/ORM com a validação de tipos do Pydantic. Permite definir o schema uma única vez, servindo simultaneamente como tabela física e schema de validação de requisições.

PostgreSQL (Neon.tech) em Produção: Banco de dados relacional serverless com escalabilidade automatizada até o zero (scale-to-zero) para otimização de custos de infraestrutura.

SQLite em Desenvolvimento: Banco local em arquivo para agilidade de desenvolvimento e isolamento de testes sem dependências externas.

Automação e IA
n8n (Auto-hospedado via Docker): Motor de orquestração de fluxos de trabalho assíncronos e integrações de mensagens (como disparo de e-mails via SMTP estruturado).

Google GenAI SDK 0.5 (Gemini 2.5 Flash): Modelo de linguagem avançado utilizado para o assistente de inteligência artificial da plataforma, empregando técnicas de Function Calling para interagir nativamente com o banco de dados.

Cloud & Deployment
Vercel: Hospedagem da aplicação SPA frontend, com deploy contínuo integrado ao repositório e configurações customizadas de reescrita de rotas (vercel.json).

Render: Hospedagem do Web Service do backend em Python, conectado de maneira segura às credenciais de banco e variáveis de ambiente globais.

📐 Arquitetura Macro do Sistema
O diagrama abaixo ilustra o fluxo de dados, acoplamentos e conexões entre os módulos do ecossistema EsponJÁ. O Frontend atua isolado, comunicando-se com a API do Backend via chamadas REST restritas por regras de proxies e interceptores. O Backend atua como a central de inteligência corporativa, orquestrando persistência no Neon, acionando fluxos assíncronos no n8n via Webhooks dedicados, e fechando a lógica de negócios inteligentes por meio de chamadas bi-direcionais de Function Calling com a API do Gemini.

Snippet de código
graph TD
    subgraph Cliente_Browser [Ambiente do Cliente - Vercel]
        FE[React + Vite SPA]
        AX[Axios Service Layer]
        FE --> AX
    end

    subgraph API_Gateway_Server [Backend App - Render]
        FA[FastAPI App Engine]
        SM[SQLModel ORM Layer]
        CB[Chatbot Engine Python]
        AU[Auth Core JWT & Bcrypt]
        
        AX -- "Requests /api (HttpOnly Cookies)" --> FA
        FA --> AU
        FA --> CB
        FA --> SM
    end

    subgraph Automacoes [Orquestração Assíncrona - Docker/Local]
        N8N[n8n Workflow Engine]
        SMTP[Provedor SMTP Mail]
        N8N --> SMTP
    end

    subgraph Servicos_Externos [Provedores Cloud & Cloud AI]
        GEM[API do Gemini 2.5 Flash]
        NEON[(Neon Serverless PostgreSQL)]
    end

    %% Conexões de Integração Externa
    SM -- "Pool de Conexão SQL" --> NEON
    FA -- "Webhooks HTTP POST (Async HTTPX)" --> N8N
    CB -- "Orquestração de Prompt & Tools" --> GEM
    GEM -- "Function Call Execution (create_booking)" --> CB