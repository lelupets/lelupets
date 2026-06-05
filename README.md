# ML OAuth Publisher Pro — Servidor Vercel

Servidor OAuth 2.0 para integração com a API do Mercado Livre.
Deploy gratuito na Vercel com URL fixa e HTTPS nativo.

## Estrutura

```
ml-oauth-vercel/
├── api/
│   ├── auth.js       → GET  /api/auth      — inicia o fluxo OAuth (gera PKCE + redireciona)
│   ├── callback.js   → GET  /api/callback  — recebe o code e troca pelo access_token
│   ├── refresh.js    → POST /api/refresh   — renova o access_token com o refresh_token
│   └── ml.js         → *    /api/ml        — proxy autenticado para a API do ML
├── public/
│   └── index.html    → página de status e instruções
├── .env.example      → template de variáveis de ambiente
├── vercel.json       → configuração do projeto Vercel
└── package.json
```

## Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/auth` | Inicia OAuth — gera PKCE e redireciona para o ML |
| GET | `/api/callback` | Recebe `?code=` do ML e retorna os tokens |
| POST | `/api/refresh` | Renova o access_token via refresh_token |
| * | `/api/ml?path=/...` | Proxy autenticado para qualquer endpoint ML |

## Deploy na Vercel (passo a passo)

### 1. Clonar e instalar

```bash
git clone https://github.com/seu-usuario/ml-oauth-vercel
cd ml-oauth-vercel
npm install
```

### 2. Criar app no DevCenter ML

Acesse https://developers.mercadolivre.com.br/devcenter e crie uma aplicação com:
- Escopos: `read`, `write`, `offline_access`
- Redirect URI: `https://SEU-PROJETO.vercel.app/api/callback`

### 3. Fazer deploy na Vercel

```bash
# Instala a CLI da Vercel
npm i -g vercel

# Faz login
vercel login

# Deploy (responda as perguntas do wizard)
vercel

# Após o deploy, configure as variáveis de ambiente:
vercel env add ML_CLIENT_ID
vercel env add ML_CLIENT_SECRET
vercel env add ML_REDIRECT_URI
vercel env add ALLOWED_ORIGIN

# Re-deploy com as variáveis
vercel --prod
```

Ou configure as variáveis direto no painel Vercel:
`https://vercel.com/seu-usuario/ml-oauth-vercel/settings/environment-variables`

### 4. Atualizar a Redirect URI no DevCenter ML

Após o deploy, copie a URL do projeto Vercel (ex: `https://ml-oauth.vercel.app`) e:
1. Acesse o DevCenter ML → sua aplicação → Editar
2. Em "URIs de redirect" adicione: `https://ml-oauth.vercel.app/api/callback`
3. Salve.

### 5. Testar o fluxo

```bash
# Abre a página de status
open https://ml-oauth.vercel.app

# Clique em "Conectar com Mercado Livre"
# Após autorizar, você verá o access_token e refresh_token na tela
```

### 6. Desenvolvimento local

```bash
cp .env.example .env.local
# edite .env.local com suas credenciais

vercel dev
# servidor local em http://localhost:3000
```

## Uso do Proxy ML (/api/ml)

```bash
# Buscar dados do usuário autenticado
curl -H "Authorization: Bearer APP_USR-xxxxx" \
  "https://ml-oauth.vercel.app/api/ml?path=/users/me"

# Buscar detalhes de um anúncio
curl -H "Authorization: Bearer APP_USR-xxxxx" \
  "https://ml-oauth.vercel.app/api/ml?path=/items/MLB123456789"

# Publicar um anúncio
curl -X POST \
  -H "Authorization: Bearer APP_USR-xxxxx" \
  -H "Content-Type: application/json" \
  -d '{"title":"Produto Teste","category_id":"MLB1051","price":99.90,...}' \
  "https://ml-oauth.vercel.app/api/ml?path=/items"
```

## Renovação automática do token

O access_token do ML expira em 6 horas. Para renovar:

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"refresh_token":"TG-xxxxxxxx"}' \
  "https://ml-oauth.vercel.app/api/refresh"
```

Resposta:
```json
{
  "success": true,
  "access_token": "APP_USR-novo-token",
  "refresh_token": "TG-novo-refresh",
  "expires_in": 21600,
  "expires_at": "2025-06-05T18:00:00.000Z",
  "user_id": 123456789
}
```

## Segurança em produção

- [ ] Remova `access_token` e `refresh_token` dos query params do redirect — use Vercel KV
- [ ] Restrinja `ALLOWED_ORIGIN` ao domínio do seu frontend
- [ ] Adicione rate limiting nos endpoints `/api/auth` e `/api/refresh`
- [ ] Valide o parâmetro `state` no callback para prevenir CSRF
- [ ] Armazene tokens criptografados em banco de dados (Vercel KV, Supabase, etc.)

## Suporte

Documentação oficial ML: https://developers.mercadolivre.com.br/pt_br/autenticacao-e-autorizacao
