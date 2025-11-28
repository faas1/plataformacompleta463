# ExecutiveAI Pro - Fontes de Dados Supabase

## Visão Geral da Arquitetura de Dados

O ExecutiveAI Pro utiliza uma arquitetura **híbrida de banco de dados**:

1. **PostgreSQL Local (Replit)** - Banco de dados principal para:
   - Autenticação e sessões
   - Configurações do sistema (`app_settings`, `supabase_config`)
   - Dados de usuários e tenants
   - Labels do WhatsApp
   - Filas de processamento

2. **Supabase Cliente** - Armazenamento externo por tenant para:
   - Workspace (páginas, boards, databases)
   - Formulários e submissões
   - Dados de clientes/dashboard
   - Arquivos e mídia
   - Produtos e inventário

3. **Supabase Master** - Cache global multi-tenant para:
   - Consultas de compliance CPF (BigDataCorp)
   - Logs de auditoria de compliance

---

## Tabelas no Supabase Cliente

### Workspace (Notion-style)
| Tabela | Descrição | Campos Principais |
|--------|-----------|-------------------|
| `workspace_pages` | Páginas do workspace | id, title, content, icon, parent_id, client_id, tenant_id, created_at, updated_at |
| `workspace_boards` | Quadros Kanban | id, title, columns, client_id, tenant_id, created_at, updated_at |
| `workspace_databases` | Bancos de dados | id, title, schema, rows, client_id, tenant_id, created_at, updated_at |

### Formulários
| Tabela | Descrição | Campos Principais |
|--------|-----------|-------------------|
| `forms` | Definições de formulários | id, title, slug, fields, settings, status, tenant_id |
| `form_submissions` | Submissões de formulários | id, form_id, data, status, tenant_id, created_at |
| `form_templates` | Templates de formulários | id, name, category, fields, is_active |

### Dashboard e Clientes
| Tabela | Descrição | Campos Principais |
|--------|-----------|-------------------|
| `dashboard_completo_v5_base` | Dados consolidados de clientes | telefone, nome_completo, email, status_atendimento, mensagens |
| `leads` | Leads capturados | id, name, email, phone, source, status, tenant_id |

### Produtos e Inventário
| Tabela | Descrição | Campos Principais |
|--------|-----------|-------------------|
| `products` | Cadastro de produtos | id, name, sku, price, stock, category_id |
| `suppliers` | Fornecedores | id, name, contact, email |
| `resellers` | Revendedores | id, name, commission_rate |
| `categories` | Categorias de produtos | id, name, parent_id |
| `print_queue` | Fila de impressão de etiquetas | id, label_id, status, copies |

### Arquivos
| Tabela | Descrição | Campos Principais |
|--------|-----------|-------------------|
| `files` | Metadados de arquivos | id, name, path, size, mime_type, tenant_id |

---

## Tabelas no Supabase Master

### Cache de Compliance CPF
| Tabela | Descrição | Campos Principais |
|--------|-----------|-------------------|
| `datacorp_checks` | Cache de consultas CPF | cpf_hash, cpf_encrypted, tenant_id, status, payload, api_cost, source |
| `compliance_audit_log` | Log de auditoria | id, action, tenant_id, cpf_hash, ip_address, user_agent |

---

## Fluxo de Dados

### Leitura de Dados
```
Frontend → API Backend → Supabase Cliente (credenciais do tenant)
                       → PostgreSQL Local (fallback)
```

### Escrita de Dados
```
Frontend → API Backend → Validação → Supabase Cliente (sync)
                                   → PostgreSQL Local (backup)
```

### Consulta de CPF (Cache Inteligente)
```
1. Busca cache do próprio tenant (Supabase Master)
2. Busca cache global (qualquer tenant)
3. Se não encontrar: Consulta BigDataCorp API
4. Salva resultado no Supabase Master
```

---

## Configuração de Credenciais

### Via Interface (/configuracoes)
Após login, configure em Configurações → Integrações:

1. **Supabase URL** - URL do projeto Supabase
2. **Supabase Anon Key** - Chave pública anônima
3. **Supabase Service Role Key** - Chave de serviço (opcional, para admin)

### Via Secrets (Fallback)
```
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ... (opcional)

# Supabase Master (para compliance)
SUPABASE_MASTER_URL=https://yyy.supabase.co
SUPABASE_MASTER_SERVICE_ROLE_KEY=eyJ...
```

---

## Migração SQL para Supabase

Execute os seguintes scripts no SQL Editor do Supabase:

### 1. Schema Completo
```sql
-- Arquivo: supabase-migrations/supabase-complete-schema.sql
-- Cria todas as tabelas necessárias
```

### 2. Tabelas de Formulários
```sql
-- Arquivo: supabase-migrations/supabase-migration-forms-COMPLETE.sql
-- Cria tabelas forms, form_submissions, form_templates
```

### 3. Tabelas do Master (Compliance)
```sql
-- Arquivo: supabase-migrations/supabase-master-compliance-schema.sql
-- Cria datacorp_checks e compliance_audit_log
```

### 4. App Settings
```sql
-- Arquivo: supabase-migrations/supabase-app-settings.sql
-- Cria tabela para configurações do app
```

---

## Notas Importantes

### Isolamento Multi-Tenant
- Todos os dados são filtrados por `tenant_id`
- Cada tenant vê APENAS seus próprios dados
- RLS (Row Level Security) habilitado nas tabelas críticas

### Fallback para PostgreSQL Local
- Se Supabase não estiver configurado, o sistema funciona com PostgreSQL local
- Dados do workspace não são sincronizados sem Supabase
- Formulários públicos requerem Supabase para funcionar

### Sincronização
- Workspace: Sincronização em background (não bloqueia UI)
- Formulários: Sincronização síncrona (garante consistência)
- Dashboard: Leitura direta do Supabase

---

## Setup Após Importação do GitHub

1. **Criar banco PostgreSQL** no Replit (Tools → Database)
2. **Configurar JWT_SECRET** nos Secrets
3. **Executar migrações** automaticamente no primeiro startup
4. **Configurar Supabase** via interface `/configuracoes`
5. **Executar SQL** no Supabase para criar tabelas

---

## Arquivos de Referência

| Arquivo | Descrição |
|---------|-----------|
| `src/lib/supabase.ts` | Cliente Supabase frontend |
| `server/lib/supabaseClient.ts` | Cliente Supabase backend |
| `server/lib/supabaseMaster.ts` | Cliente Supabase Master |
| `server/config/supabaseOwner.ts` | Configuração do owner |
| `server/lib/credentialsDb.ts` | Gerenciador de credenciais |
| `shared/db-schema.ts` | Schema PostgreSQL local |
| `supabase-migrations/` | Scripts SQL para Supabase |

---

**Última atualização:** 2025-11-26
