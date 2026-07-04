# Modelagem de Dados

← [Voltar para Home / Overview](./00-Home-Overview.md)

Todas as entidades do EsponJÁ são definidas como classes **SQLModel** em `server/app/models.py`. O SQLModel une, na mesma classe, o papel de tabela do banco (SQLAlchemy) e de schema de validação (Pydantic) — por isso os tipos Python (`str`, `bool`, `date`, `Decimal`, `uuid.UUID`) já carregam a validação da API.

## 1. Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    CLIENT ||--o{ SERVICE_REQUEST : "solicita"
    PROFESSIONAL ||--o{ SERVICE_REQUEST : "atende (opcional)"
    PROFESSIONAL ||--o{ SERVICE_REQUEST_REJECTION : "recusa"
    SERVICE_REQUEST ||--o{ SERVICE_REQUEST_REJECTION : "é recusado em"
    SERVICE_REQUEST ||--o{ SERVICE_RESCHEDULE_PROPOSAL : "recebe propostas de"

    CLIENT {
        uuid id PK
        string name
        string whatsapp_number
        string email
        string password
        bool email_verified
        string verification_token
        datetime created_at
    }

    PROFESSIONAL {
        uuid id PK
        string name
        string whatsapp_number
        string email
        string password
        string specialty
        string profile_picture_url
        float rating
        int review_count
        bool is_verified
        json badges
        decimal wallet_available
        decimal wallet_escrow
    }

    SERVICE_REQUEST {
        uuid id PK
        uuid client_id FK
        uuid professional_id FK "nullable"
        string status
        string service_type
        string home_type
        string bedrooms
        string bathrooms
        bool has_pets
        string cep
        string address
        date scheduled_date
        time scheduled_time
        decimal price
        string payment_status
    }

    SERVICE_REQUEST_REJECTION {
        uuid id PK
        uuid professional_id FK
        uuid service_request_id FK
        datetime created_at
    }

    SERVICE_RESCHEDULE_PROPOSAL {
        uuid id PK
        uuid service_request_id FK
        date proposed_date
        time proposed_time
        string requested_by_role
        string status
        datetime created_at
    }

    WAITLIST {
        uuid id PK
        string email
        string phone
        string intended_role
        string requested_service
        string first_access_password
        bool is_registered
        datetime created_at
    }
```

> **Nota:** `WAITLIST` aparece isolada no diagrama porque, no schema atual, ela **não possui foreign key** para `CLIENT` ou `PROFESSIONAL`. A ligação entre um convite da lista de espera e o usuário criado é feita apenas em tempo de execução (via `waitlist_id` enviado no payload de registro) e marcada com a flag `is_registered`. Isso é suficiente para o fluxo de convite único, mas significa que não há rastreabilidade histórica via join direto — vale considerar adicionar uma FK opcional em `Client`/`Professional` caso essa auditoria vire um requisito.

## 2. As Entidades em Detalhe

### `Client`
Representa o consumidor final do serviço.

- `id`: UUID gerado automaticamente, chave primária.
- `whatsapp_number`: único campo de contato obrigatório desde a concepção original do schema.
- `email` / `password`: usados para login; a senha é sempre armazenada como hash `bcrypt`, nunca em texto puro.
- `email_verified` / `verification_token`: suporte a um fluxo de verificação de e-mail por link (`VerifyEmail.jsx` + `POST /api/auth/verify`). **Nota para desenvolvedores:** no fluxo de registro atual (`POST /api/auth/register`), `email_verified` já é definido como `True` e `verification_token` como `None` no momento da criação — ou seja, a verificação por e-mail está implementada no código, mas não é exigida no caminho de cadastro em uso hoje (que depende do "Primeiro Acesso" via lista de espera, explicado na próxima página).
- Relacionamento 1\:N com `ServiceRequest` — um cliente pode ter vários pedidos de serviço ao longo do tempo.

### `Professional`
Representa o prestador de serviço.

- `specialty`: string livre (ex.: "Faxina / Limpeza", "Eletricista"), escolhida em uma lista fechada no formulário de cadastro (`Register.jsx`).
- `rating` / `review_count`: usados no matching do cliente. O Frontend (`ClientHome.jsx`) aplica um **Bayesian average** (`getWeightedRating`) para não deixar um profissional com poucas avaliações e nota alta dominar o topo da lista:

  ```js
  const getWeightedRating = (pro) => {
    const v = pro.review_count || 0;
    const R = pro.rating || 0;
    const C = 4.0; // Nota base (baseline)
    const m = 10;  // Peso mínimo de avaliações
    return (v * R + m * C) / (v + m);
  };
  ```

- `badges`: lista de strings armazenada como coluna `JSON` — flexível para adicionar selos (ex.: "Verificado", "Top Rated") sem migração de schema.
- `wallet_available` / `wallet_escrow`: campos `Decimal` (precisão monetária) que modelam, respectivamente, o saldo já liberado para saque e o valor retido em custódia (escrow) até a confirmação do serviço. **Estado atual:** o schema e a exibição no `ProviderHome.jsx` já existem, mas ainda não há endpoints que movimentem automaticamente esses saldos — a lógica de liberação de pagamento é um próximo passo do roadmap.

### `ServiceRequest`
O coração do marketplace — representa um pedido de serviço, do agendamento à conclusão.

- `client_id`: obrigatório.
- `professional_id`: **anulável de propósito**. Um pedido nasce sem profissional (`status="Pendente"`) e é preenchido quando alguém aceita, ou pode já nascer direcionado a um profissional específico escolhido pelo cliente.
- `status`: string livre, mas com valores convencionados usados em toda a aplicação:

  | Valor | Significado |
  |---|---|
  | `Pendente` | Aguardando aceite de um profissional |
  | `Em Andamento` | Profissional aceitou e o serviço está agendado |
  | `Concluído` | Serviço realizado (hoje, marcado manualmente pelo Admin) |
  | `Cancelado` | Cancelado por cliente ou profissional |

- `price` / `payment_status`: campos opcionais preenchidos manualmente (o desenho original do produto previa preenchimento pelo Admin — ver `prompts.md`). Não há hoje um motor de precificação automática.
- Relacionamentos: pertence a um `Client` e, opcionalmente, a um `Professional`.

### `ServiceRequestRejection`
Tabela de junção que registra quando um profissional recusa explicitamente um pedido pendente (`POST /api/service-requests/{id}/reject`). Ela existe para que o pedido recusado **suma da lista daquele profissional específico**, mas continue visível para os demais — sem esse registro, a recusa de um profissional esconderia a oportunidade de todo mundo.

### `ServiceRescheduleProposal`
Modela uma negociação assíncrona de nova data/hora para um `ServiceRequest` já em andamento.

- `requested_by_role`: guarda quem propôs (`"customer"` ou `"provider"`), para impedir que a mesma parte aceite a própria proposta (checado em `accept_reschedule_proposal`).
- `status`: `Pendente` → `Aceito` ou `Recusado`. Só pode existir **uma proposta pendente por vez** para o mesmo `ServiceRequest` (regra aplicada em `create_reschedule_proposal`).

### `Waitlist`
Armazena os interessados que ainda não têm conta — capturados pelo formulário de "Lista de Espera" (`CTA.jsx`) na landing page.

- `intended_role`: `"customer"` ou `"provider"`, captura a intenção de uso antes mesmo do cadastro.
- `requested_service`: implementação de um **Painted Door Test** (teste de porta pintada) — um campo de texto livre onde o cliente descreve um serviço que gostaria de contratar além de limpeza (ex.: "Eletricista"). Serve para validar demanda por novas categorias antes de construir a oferta.
- `first_access_password`: código de 6 caracteres hexadecimais (`secrets.token_hex(3)`) gerado no momento da inscrição, usado como chave do fluxo de "Primeiro Acesso" (detalhado na página de Segurança).
- `is_registered`: flag que impede que o mesmo convite seja usado duas vezes.

Continue para [Autenticação e Segurança →](./02-Autenticacao-e-Seguranca.md)
