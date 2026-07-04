# Fluxos de Negócio

← [Voltar para Autenticação e Segurança](./02-Autenticacao-e-Seguranca.md)

Esta página descreve os três fluxos operacionais mais importantes do EsponJÁ: o **ciclo de vida de um agendamento**, a **automação de e-mail via n8n** e o **chatbot com IA generativa** que cria agendamentos por conversa.

## 1. Fluxo de Agendamento (`ServiceRequest`)

Um pedido de serviço pode nascer de duas formas: pelo formulário estruturado (`ServiceRequest.jsx`, acessado a partir do dashboard do cliente) ou pelo Chatbot (seção 3 desta página). Em ambos os casos, ele entra no sistema com `status = "Pendente"`.

```mermaid
flowchart TD
    A["Cliente cria ServiceRequest<br/>(formulário ou chatbot)"] -->|"status: Pendente"| B{"Profissional específico<br/>foi pré-selecionado?"}
    B -- Não --> C["Fica visível para todos<br/>os prestadores como 'Pendente'"]
    B -- "Sim (agendamento direto)" --> C

    C --> D{"Prestador decide"}
    D -- Aceita --> E["status: Em Andamento<br/>professional_id atribuído"]
    D -- Recusa --> F["Cria ServiceRequestRejection<br/>(some da lista deste prestador)"]
    F --> C

    E --> G{"Alguma parte quer<br/>mudar data/hora?"}
    G -- "Sim (com +24h de antecedência)" --> H["Cria ServiceRescheduleProposal<br/>status: Pendente"]
    H --> I{"Outra parte responde"}
    I -- Aceita --> J["Atualiza scheduled_date/time<br/>Proposal → Aceito"]
    I -- Recusa --> K["Proposal → Recusado"]
    J --> E
    K --> E

    E --> M{"Cliente ou prestador cancela<br/>(com +24h de antecedência)?"}
    M -- Sim --> N["status: Cancelado"]

    E --> O["Serviço é realizado"]
    O --> P["Admin marca status: Concluído<br/>(via AdminDashboard)"]
```

### Regras de negócio importantes

- **Aceitar** (`PATCH /api/service-requests/{id}` com `status="Em Andamento"` e `professional_id=self`) só é permitido se o pedido ainda estiver `Pendente` e sem profissional atribuído (ou já atribuído ao próprio profissional que está aceitando).
- **Recusar** (`POST /api/service-requests/{id}/reject`) não apaga nem cancela o pedido — apenas registra uma `ServiceRequestRejection`, para que aquele profissional específico deixe de vê-lo, enquanto ele continua disponível para os demais.
- **Reagendar** (`POST /api/service-requests/{id}/reschedule-proposals`) e **Cancelar** (`POST /api/service-requests/{id}/cancel`) só são aceitos se faltarem **pelo menos 24 horas** para o horário agendado — regra aplicada tanto na proposta quanto na aceitação/cancelamento, para proteger a outra parte de mudanças de última hora.
- Só pode existir **uma proposta de reagendamento pendente por vez** por `ServiceRequest`; e a parte que propôs não pode aceitar a própria proposta (isso é validado no backend, não só escondido na UI).
- A transição para `Concluído` é hoje **manual**, feita pelo Admin no `AdminDashboard.jsx` — não há (ainda) um gatilho automático baseado na data/hora do serviço.

## 2. Integração com n8n

O n8n roda localmente via `docker-compose.yml` (um container para o motor de automação e outro Postgres dedicado só para o estado interno do n8n — **não é o mesmo banco de dados da aplicação**). O workflow exportado em `n8n_workflows/automation_esponja.json` tem hoje dois nós:

1. **Webhook Waitlist** — escuta `POST /webhook/waitlist-esponja`.
2. **Send Waitlist Email** — monta e envia, via SMTP, um e-mail contendo o `first_access_password` recebido no corpo da requisição.

```mermaid
sequenceDiagram
    participant BE as Backend (FastAPI)
    participant N8N as n8n (container Docker)
    participant SMTP as Servidor SMTP
    participant U as Usuário

    BE->>N8N: POST /webhook/waitlist-esponja<br/>{ email, phone, first_access_password }
    activate N8N
    N8N->>N8N: Nó "Webhook Waitlist" recebe o payload
    N8N->>SMTP: Nó "Send Waitlist Email" monta e envia o e-mail
    SMTP-->>U: E-mail com o código de confirmação
    deactivate N8N
```

No backend, essa chamada acontece dentro de `join_waitlist` (`server/main.py`), de forma assíncrona com `httpx.AsyncClient`, e é resiliente a falhas: se o n8n estiver fora do ar, a inscrição na lista de espera **não é revertida** — o erro é apenas logado (`logging.error`), garantindo que uma automação de e-mail indisponível não quebre a experiência principal do usuário.

> **Nota para desenvolvedores:** o código de `register()` também tenta disparar um segundo webhook, em `/webhook/registro-esponja`, para notificar a criação de conta. Esse endpoint **ainda não existe** no workflow exportado em `n8n_workflows/automation_esponja.json` — hoje ele resulta em uma falha silenciosa (capturada por um `try/except` genérico e apenas impressa no console). Se seu time depende desse e-mail de boas-vindas, vale criar esse segundo nó de Webhook no n8n.

Para rodar localmente: suba os containers com `docker-compose up -d`, acesse `http://localhost:5678` (usuário/senha definidos em `docker-compose.yml`), importe o JSON do workflow, configure a credencial SMTP no nó de e-mail e publique o workflow.

## 3. Chatbot de Agendamento com IA (Gemini Function Calling)

O chatbot (`Chatbot.jsx`) é um **wizard guiado por botões**, não um chat de texto livre — o objetivo é coletar de forma estruturada as 9 informações necessárias para um agendamento (tipo de serviço, tipo de imóvel, quartos, banheiros, pets, CEP, endereço, data e hora), com validações no meio do caminho (ex.: regex de CEP).

O que torna esse fluxo "inteligente" é o que acontece **depois** que o wizard termina: em vez de o Frontend chamar diretamente `POST /api/service-requests`, ele monta um **histórico de conversa simulado** (as perguntas e respostas do wizard, reescritas como turnos de diálogo) e envia tudo para `POST /api/chat`. É o **Gemini** quem decide, a partir desse histórico, chamar a função `create_booking` — e é essa chamada de função que efetivamente grava o agendamento no banco.

```mermaid
sequenceDiagram
    participant U as Cliente
    participant FE as Chatbot.jsx
    participant BE as POST /api/chat
    participant GM as Gemini (gemini-2.5-flash)
    participant DB as PostgreSQL

    U->>FE: Responde ao wizard (serviço, imóvel, pets, CEP, endereço, data, hora)
    FE->>FE: Monta histórico de conversa simulado
    FE->>BE: POST /api/chat { history }
    BE->>GM: chat.send_message(última mensagem)<br/>tools=[create_booking]
    GM->>GM: Avalia se todos os<br/>dados necessários foram coletados
    GM->>BE: Chamada de função create_booking(args)
    BE->>DB: INSERT ServiceRequest (status: Pendente)
    DB-->>BE: OK
    BE-->>GM: Retorno da função (texto de sucesso)
    GM-->>BE: Resposta final em linguagem natural
    BE-->>FE: { reply, booked: true }
    FE-->>U: Mostra a confirmação + botão "Nova Reserva"
```

### Como o Function Calling é implementado (`server/app/utils/chatbot.py`)

O backend define uma função Python comum, com type hints e docstring — o SDK `google-genai` a converte automaticamente em uma *tool* que o modelo pode invocar:

```python
def create_booking(service_type: str, home_type: str, bedrooms: str, bathrooms: str,
                    has_pets: bool, cep: str, address: str,
                    scheduled_date: str, scheduled_time: str) -> str:
    """Cria um agendamento de serviço na plataforma EsponJÁ e retorna sucesso ou erro."""
    request = ServiceRequest(
        client_id=uuid.UUID(client_id),
        service_type=service_type,
        home_type=home_type,
        bedrooms=bedrooms,
        bathrooms=bathrooms,
        has_pets=has_pets,
        cep=cep,
        address=address,
        scheduled_date=datetime.strptime(scheduled_date, "%Y-%m-%d").date(),
        scheduled_time=datetime.strptime(scheduled_time, "%H:%M").time()
    )
    db_session.add(request)
    db_session.commit()
    booking_created["status"] = True
    return "Agendamento criado com sucesso!"
```

Essa função é passada para o modelo via `config=types.GenerateContentConfig(tools=[create_booking], ...)`. Um `SYSTEM_INSTRUCTION` guia o comportamento do Gemini: ele deve coletar as 9 informações fazendo no máximo duas perguntas por vez e **só então** chamar `create_booking` — o próprio SDK do Gemini executa a função automaticamente quando o modelo decide chamá-la, e injeta o resultado de volta na conversa antes de gerar a resposta final em texto.

Pontos importantes desse desenho:

- **O modelo nunca toca o banco diretamente.** A única "ação" que o Gemini pode de fato executar é chamar essa função específica, com argumentos tipados — ele não gera SQL nem tem acesso irrestrito à sessão do banco.
- **`booking_created["status"]`** é um dicionário mutável usado como flag de fechamento (closure) para sinalizar ao restante do backend que a função foi executada com sucesso, permitindo que a resposta da API inclua `"booked": true` e o Frontend saiba que deve travar o wizard e oferecer "Nova Reserva".
- O agendamento criado por essa via entra no sistema exatamente como qualquer outro: `status = "Pendente"`, sem `professional_id`, seguindo o mesmo fluxo de aceite/recusa descrito na Seção 1.
- O endpoint `/api/chat` é restrito a usuários com `role == "customer"` — se um provider ou visitante não logado tentar usá-lo, recebe uma mensagem informativa em vez de erro técnico. Um visitante deslogado, inclusive, já vê o campo de input do chatbot desabilitado no Frontend (`isCustomer` em `Chatbot.jsx`).
