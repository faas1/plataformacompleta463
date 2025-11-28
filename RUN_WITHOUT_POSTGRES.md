# ExecutiveAI Pro - Modo Supabase-Only

Este documento explica como rodar o ExecutiveAI Pro usando **apenas Supabase**, sem necessidade de criar um banco PostgreSQL local no Replit.

## Visão Geral

O ExecutiveAI Pro suporta dois modos de operação:

1. **Modo Híbrido (Padrão):** PostgreSQL local + Supabase
2. **Modo Supabase-Only:** Apenas Supabase como banco de dados

Este guia foca no **Modo Supabase-Only**.

---

## Configuração Rápida (3 Passos)

### Passo 1: Obter Credenciais do Supabase

No [Supabase Dashboard](https://app.supabase.com):

1. Vá em **Settings → Database**
2. Role até **Connection String**
3. Clique em **URI** (não "Connection pooling")
4. Copie a URL completa

A URL deve parecer assim:
```
postgresql://postgres.[PROJECT-REF]:[SUA-SENHA]@aws-0-sa-east-1.pooler.supabase.com:6543/postgres
```

### Passo 2: Configurar Secrets no Replit

No Replit, vá em **Secrets** (ícone de cadeado) e adicione:

| Secret | Onde Encontrar | Exemplo |
|--------|----------------|---------|
| `DATABASE_URL` | Settings → Database → Connection String (URI) | `postgresql://postgres.xxx:senha@aws-0-sa-east-1.pooler.supabase.com:6543/postgres` |
| `REACT_APP_SUPABASE_URL` | Settings → API → Project URL | `https://xxx.supabase.co` |
| `REACT_APP_SUPABASE_ANON_KEY` | Settings → API → anon/public key | `eyJhbGci...` |
| `JWT_SECRET` | Gere você mesmo | Qualquer string de 32+ caracteres |

### Passo 3: Criar Tabelas no Supabase

Execute o comando para criar as tabelas:

```bash
npm run db:push
```

Isso cria automaticamente todas as 60+ tabelas necessárias no Supabase.

---

## Verificação

Após configurar, o servidor deve mostrar:

```
╔════════════════════════════════════════════════════════════════╗
║  ✅ CONFIGURAÇÃO VALIDADA!                                    ║
╚════════════════════════════════════════════════════════════════╝
🔐 Segurança & Autenticação:
   ✅ JWT_SECRET: Configurado
📊 Database & Storage:
   ✅ Supabase (Secrets): https://xxx.supabase.co
   📝 Sistema irá sincronizar Secrets → Banco de dados
🚀 Iniciando servidor integrado (Express + Vite) na porta 5000...
✅ Database connection configured (Supabase PostgreSQL)
```

---

## Erros Comuns

### "getaddrinfo ENOTFOUND base"

**Causa:** DATABASE_URL está com formato incorreto.

**Solução:** Verifique se a URL tem o formato correto:
```
postgresql://postgres.[PROJECT-REF]:[SENHA]@aws-0-[REGIÃO].pooler.supabase.com:6543/postgres
```

### "relation does not exist"

**Causa:** Tabelas não foram criadas no Supabase.

**Solução:** Execute `npm run db:push` para criar as tabelas.

### "password authentication failed"

**Causa:** Senha do banco está incorreta.

**Solução:** 
1. No Supabase Dashboard, vá em **Settings → Database**
2. Clique em **Reset database password**
3. Atualize a DATABASE_URL com a nova senha

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│                    ExecutiveAI Pro                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────┐      ┌──────────────────────────────┐   │
│  │   Frontend       │      │   Backend (Express)          │   │
│  │   (React/Vite)   │ ───▶ │   - API Routes               │   │
│  │   Port 5000      │      │   - Drizzle ORM              │   │
│  └──────────────────┘      │   - Background Jobs          │   │
│                            └────────────┬─────────────────┘   │
│                                         │                      │
│                                         ▼                      │
│                          ┌──────────────────────────────┐     │
│                          │   Supabase                    │     │
│                          │   - PostgreSQL (Drizzle)      │     │
│                          │   - JS Client (Realtime)      │     │
│                          │   - Storage                   │     │
│                          └──────────────────────────────┘     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tabelas Criadas

O comando `npm run db:push` cria automaticamente:

### Sistema (15 tabelas)
- `users`, `tenants`, `sessions`
- `app_settings`, `supabase_config`
- `sentry_config`, `redis_config`, `resend_config`
- E mais...

### Workspace (3 tabelas)
- `workspace_pages`
- `workspace_boards`
- `workspace_databases`

### Formulários (10+ tabelas)
- `forms`, `form_submissions`
- `standard_form_fields`, `form_field_templates`
- E mais...

### WhatsApp (5+ tabelas)
- `whatsapp_labels`, `whatsapp_chats`
- `evolution_api_config`
- E mais...

### Total: 60+ tabelas

---

## Endpoints de Configuração

### Verificar Status do Supabase
```bash
GET /api/config/supabase-setup
```

Resposta:
```json
{
  "configured": true,
  "source": "environment",
  "urlMasked": "https://xxx...supabase.co",
  "hasDatabaseUrl": true
}
```

### Testar Conexão
```bash
GET /api/config/supabase-setup/test
```

Resposta:
```json
{
  "success": true,
  "message": "Conexão com Supabase estabelecida com sucesso",
  "url": "https://xxx...supabase.co"
}
```

---

## Dicas de Performance

1. **Use o Connection Pooler do Supabase** para melhor performance
2. **Configure Redis (Upstash)** para cache
3. **Ative rate limiting** para proteger o banco

---

## Suporte

- **Documentação Completa:** [DOCUMENTATION.md](DOCUMENTATION.md)
- **Setup Supabase:** [SUPABASE_SETUP_REQUIRED.md](SUPABASE_SETUP_REQUIRED.md)
- **Fontes de Dados:** [SUPABASE_DATA_SOURCES.md](SUPABASE_DATA_SOURCES.md)

---

**Última Atualização:** Novembro 2025
