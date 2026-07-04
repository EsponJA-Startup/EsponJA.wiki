# Autenticação e Segurança

← [Voltar para Modelagem de Dados](./01-Modelagem-de-Dados.md)

O EsponJÁ não usa um provedor de autenticação de terceiros — a sessão é implementada com **JWT armazenado em cookie `HttpOnly`**, e o cadastro só é possível através de um convite validado da Lista de Espera (fluxo de **"Primeiro Acesso"**, ou *Two-Phase Registration*). Esta página explica os dois fluxos e como o Frontend/Backend impõem controle de acesso por papel (RBAC).

## 1. Sessão via JWT em Cookie `HttpOnly`

### Por que cookie e não `localStorage`?

Guardar o token em `localStorage` expõe a sessão a qualquer script injetado via XSS. Um cookie `HttpOnly` **não pode ser lido por JavaScript** — o navegador o anexa automaticamente às requisições, e o Frontend nunca precisa (nem consegue) tocar no token diretamente. É por isso que `client/src/services/api.js` não injeta nenhum header de `Authorization`: a autenticação é 100% transportada pelo cookie.

### O ciclo de vida do token

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend (Axios)
    participant BE as Backend (FastAPI)

    Note over U,BE: Login
    U->>FE: E-mail + senha
    FE->>BE: POST /api/auth/login
    BE->>BE: bcrypt.checkpw() valida a senha
    BE->>BE: create_access_token() gera JWT (exp: 24h)
    BE-->>FE: Set-Cookie: access_token<br/>(HttpOnly; Secure; SameSite=Lax)

    Note over FE,BE: Requisições subsequentes
    FE->>BE: Qualquer chamada a /api/*<br/>(cookie enviado automaticamente pelo navegador)
    BE->>BE: get_current_user() lê request.cookies["access_token"]<br/>e decodifica com PyJWT
    BE-->>FE: 200 OK (se válido) ou 401 (se ausente/expirado)

    Note over FE: Interceptor global do Axios
    FE->>FE: Se resposta for 401/403 → limpa estado local<br/>e redireciona para /login
```

Trechos relevantes do código (`server/app/auth.py`):

```python
def create_access_token(data: dict):
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(hours=ACCESS_TOKEN_EXPIRE_HOURS)  # 24h
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm="HS256")

def get_current_user(request: Request):
    token = request.cookies.get("access_token")
    if not token:
        raise HTTPException(status_code=401, detail="Not authenticated")
    payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    return {"user_id": payload.get("sub"), "role": payload.get("role")}
```

O payload do JWT carrega apenas `sub` (ID do usuário, ou `"admin"`) e `role` (`customer`, `provider` ou `admin`) — o mínimo necessário para autorizar as rotas, sem dados sensíveis dentro do token.

O **logout** (`POST /api/auth/logout`) simplesmente chama `response.delete_cookie(...)` com as mesmas flags do cookie original, garantindo que o navegador o remova.

### Boas práticas de segurança já aplicadas no login

- **Hash de senha com `bcrypt`**, nunca texto puro.
- **Mitigação de user enumeration / timing attack**: quando o e-mail informado não existe, o backend ainda executa `verify_password` contra um `DUMMY_PASSWORD_HASH` fixo, para que o tempo de resposta seja parecido entre "e-mail não existe" e "senha errada" — impedindo que alguém descubra quais e-mails têm conta apenas medindo o tempo de resposta.
- **Login de Admin por variáveis de ambiente** (`ADMIN_EMAIL` / `ADMIN_PASSWORD`), comparado com `hmac.compare_digest()` em vez de `==`, para evitar timing attacks na comparação de string.
- **Rate limiting** via `slowapi`: `login` e `register` estão limitados a `5/minuto` por IP; `first-access` e `waitlist` a `10/minuto`; o `chat` a `20/minuto` — uma primeira barreira contra força bruta e abuso.

### Nota técnica: CORS e `allow_credentials`

Vale registrar um detalhe documentado no `client/README.md` que qualquer pessoa mexendo em CORS deve conhecer: em produção, combinar `allow_credentials=True` com `allow_origins=["*"]` causou uma falha silenciosa na inicialização do Uvicorn (essa combinação é proibida pela especificação CORS). A correção aplicada foi manter `allow_origins=["*"]` e definir `allow_credentials=False` em `main.py`. Isso funciona no ambiente atual, mas é importante ter em mente que, para cookies funcionarem de fato entre domínios diferentes (Vercel ↔ Render), normalmente é necessário `allow_credentials=True` combinado com uma lista explícita de origens confiáveis — algo a revisitar caso o app cresça para múltiplos domínios de frontend.

## 2. Fluxo de "Primeiro Acesso" (Two-Phase Registration)

O EsponJÁ **não permite cadastro aberto**. Toda conta nasce de um convite validado, em duas fases, originado da Lista de Espera. Isso dá controle sobre quem entra na plataforma durante o MVP e garante que o e-mail informado é, de fato, alcançável (já que o código de acesso é enviado por e-mail).

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend (React)
    participant BE as Backend (FastAPI)
    participant N8N as n8n
    participant DB as PostgreSQL

    Note over U,DB: Fase 0 — Entrada na Lista de Espera
    U->>FE: Preenche e-mail/telefone (CTA da Landing Page)
    FE->>BE: POST /api/waitlist
    BE->>DB: INSERT Waitlist<br/>(first_access_password gerado com secrets.token_hex(3))
    BE->>N8N: POST /webhook/waitlist-esponja
    N8N-->>U: E-mail com o código de confirmação

    Note over U,DB: Fase 1 — Primeiro Acesso
    U->>FE: Acessa /primeiro-acesso, informa e-mail + código
    FE->>BE: POST /api/auth/first-access
    BE->>DB: Busca Waitlist por e-mail
    BE->>BE: Confere código e is_registered == false
    BE-->>FE: waitlist_id, email, phone, intended_role

    Note over U,DB: Fase 2 — Registro Restrito
    FE->>U: Redireciona para /register (dados pré-preenchidos)
    U->>FE: Completa nome, senha, especialidade (se provider)
    FE->>BE: POST /api/auth/register<br/>(+ waitlist_id + first_access_password)
    BE->>DB: Revalida Waitlist (id + código + e-mail + is_registered)
    BE->>DB: Cria Client ou Professional (senha com hash bcrypt)
    BE->>DB: UPDATE Waitlist SET is_registered = true
    BE-->>FE: 200 OK { role, user_id }
    FE-->>U: Tela de sucesso → redireciona para /login
```

**Por que revalidar o convite duas vezes?** A primeira checagem (`/api/auth/first-access`) existe só para dar feedback rápido ao usuário e liberar a navegação para a tela de cadastro. A segunda checagem, dentro de `/api/auth/register`, é a que realmente importa: é ela que impede que alguém pule a Fase 1 chamando o endpoint de registro diretamente, e é ela que marca `is_registered = True` — de forma atômica, dentro da mesma transação que cria o usuário — para que o código não possa ser reaproveitado.

No Frontend, a página `Register.jsx` reforça essa regra: se alguém tentar acessar `/register` sem ter vindo do fluxo de Primeiro Acesso (ou seja, sem `location.state.waitlist_id`), é redirecionado de volta para `/primeiro-acesso` via `useEffect`.

## 3. Proteção de Rotas no Frontend

O componente `ProtectedRoute.jsx` é um guard client-side simples, usado em `App.jsx` para embrulhar rotas sensíveis:

```jsx
export default function ProtectedRoute({ children, allowedRoles }) {
  const userRole = localStorage.getItem('user_role');

  if (!userRole) {
    return <Navigate to="/login" replace />;
  }

  if (allowedRoles && !allowedRoles.includes(userRole)) {
    if (userRole === 'customer') return <Navigate to="/client/home" replace />;
    if (userRole === 'provider') return <Navigate to="/provider/home" replace />;
    if (userRole === 'admin') return <Navigate to="/admin" replace />;
    return <Navigate to="/" replace />;
  }

  return children;
}
```

**Importante:** isso é uma otimização de UX, não a camada de segurança real. `user_role` fica em `localStorage` apenas para o React decidir o que renderizar — qualquer pessoa poderia editar esse valor no navegador. A segurança de verdade está no Backend: cada endpoint sensível recebe `current_user: dict = Depends(get_current_user)`, que decodifica o JWT do cookie (impossível de falsificar sem a `SECRET_KEY`) e devolve o papel real do usuário.

## 4. RBAC (Role-Based Access Control) no Backend

Existem três papéis: `customer`, `provider` e `admin` (este último não tem linha em nenhuma tabela — é definido puramente pelas variáveis de ambiente `ADMIN_EMAIL`/`ADMIN_PASSWORD` no momento do login).

Cada rota decide o que cada papel pode fazer, e também aplica checagens de **IDOR** (Insecure Direct Object Reference) para impedir que um usuário manipule dados de outro só trocando um ID na URL. Exemplo em `update_service_request`:

```python
if role == "customer" and str(db_request.client_id) != user_id:
    raise HTTPException(status_code=403, detail="Not authorized")
elif role == "provider":
    if db_request.professional_id and str(db_request.professional_id) != user_id:
        raise HTTPException(status_code=403, detail="Not authorized to modify another professional's request")
    elif not db_request.professional_id:
        if db_request.status != "Pendente":
            raise HTTPException(status_code=400, detail="Este serviço já foi aceito por outro profissional.")
        if update_data.professional_id != uuid.UUID(user_id) or update_data.status != "Em Andamento":
            raise HTTPException(status_code=403, detail="Providers can only accept pending requests")
```

Resumo das permissões por recurso:

| Recurso | Customer | Provider | Admin |
|---|---|---|---|
| Criar `ServiceRequest` | ✅ (para si mesmo) | ❌ | ✅ (para qualquer cliente) |
| Ver `ServiceRequest` | Apenas os seus | Os seus + pendentes em aberto | Todos |
| Aceitar/Recusar `ServiceRequest` | ❌ | ✅ (apenas pendentes) | — |
| Editar dados de um pedido já atribuído | Apenas o próprio | Apenas o seu | ✅ |
| Ver lista de `Professional` | ✅ | — | ✅ |
| Ver lista de `Client` | ❌ | ❌ | ✅ |
| Usar o Chatbot (`/api/chat`) | ✅ | ❌ | ❌ |

Continue para [Fluxos de Negócio →](./03-Fluxos-de-Negocio.md)
