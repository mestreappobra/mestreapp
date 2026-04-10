# MestrApp — Guia de Deploy e Roadmap Multiusuário

---

## 1. DEPLOY NO VERCEL (Gratuito — 10 minutos)

### Passo a Passo

**Opção A — Via GitHub (recomendado)**

1. Crie uma conta no GitHub: https://github.com
2. Crie um repositório novo chamado `mestreapp`
3. Faça upload de todos os arquivos desta pasta
4. Crie uma conta no Vercel: https://vercel.com
5. Clique em "Add New Project" → importe o repositório do GitHub
6. Clique em "Deploy" — pronto!

Seu app estará em: `https://mestreapp-seuusuario.vercel.app`

**Opção B — Via Vercel CLI**

```bash
npm install -g vercel
cd pasta-do-mestreapp
vercel
# Siga as instruções no terminal
```

### Domínio Personalizado (opcional)
- No Vercel: Settings → Domains → Add Domain
- Exemplos: `mestreapp.com.br`, `app.mestreapp.com.br`
- Domínios .com.br custam ~R$40/ano no registro.br

### Instalar no Celular (após deploy)
1. Abra o link no **Chrome** (Android) ou **Safari** (iPhone)
2. Android: Menu → "Adicionar à tela inicial"
3. iPhone: Compartilhar → "Adicionar à Tela de Início"
4. O app fica no celular como um app nativo, funciona offline!

---

## 2. BANCO DE DADOS REAL — SUPABASE

### O que é o Supabase?
- Banco de dados PostgreSQL na nuvem, gratuito até 500MB
- Autenticação de usuários pronta
- API REST automática para cada tabela
- Feito para apps como o MestrApp

### Conta gratuita: https://supabase.com

---

## 3. ARQUITETURA MULTIUSUÁRIO

### Estrutura do Banco de Dados

```sql
-- Usuários (gerenciado pelo Supabase Auth)
-- auth.users (automático)

-- Obras
CREATE TABLE obras (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id     UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  nome        TEXT NOT NULL,
  endereco    TEXT,
  cliente     TEXT,
  data_inicio DATE,
  status      TEXT DEFAULT 'ativa',
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Registros Diários
CREATE TABLE registros (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  obra_id     UUID REFERENCES obras(id) ON DELETE CASCADE,
  data        DATE NOT NULL,
  atividades  TEXT,
  obs         TEXT,
  clima       TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Fotos (armazenadas no Supabase Storage)
CREATE TABLE fotos (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  registro_id UUID REFERENCES registros(id) ON DELETE CASCADE,
  url         TEXT NOT NULL,  -- URL do Supabase Storage
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Trabalhadores
CREATE TABLE trabalhadores (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id     UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  nome        TEXT NOT NULL,
  funcao      TEXT,
  diaria      DECIMAL(10,2),
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Frequência
CREATE TABLE frequencia (
  id              UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  obra_id         UUID REFERENCES obras(id) ON DELETE CASCADE,
  trabalhador_id  UUID REFERENCES trabalhadores(id) ON DELETE CASCADE,
  data            DATE NOT NULL,
  status          CHAR(1) CHECK (status IN ('P','M','F')),
  UNIQUE(obra_id, trabalhador_id, data)
);

-- Orçamento
CREATE TABLE orcamentos (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  obra_id     UUID REFERENCES obras(id) ON DELETE CASCADE,
  descricao   TEXT NOT NULL,
  qtd         DECIMAL(10,3),
  unidade     TEXT,
  valor_unit  DECIMAL(10,2),
  categoria   TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### Segurança (Row Level Security)
```sql
-- Cada usuário só vê os seus próprios dados
ALTER TABLE obras ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Usuário vê só suas obras" ON obras
  FOR ALL USING (auth.uid() = user_id);

-- Aplicar em todas as tabelas...
```

---

## 4. FASES DE DESENVOLVIMENTO

### Fase 1 — MVP Atual ✅
- App PWA funcionando offline
- localStorage (dados no celular)
- Câmera, diário, equipe, orçamento, relatórios PDF
- Deploy no Vercel

### Fase 2 — Autenticação (2 semanas)
- Login/cadastro com Supabase Auth
- Cada mestre tem sua conta
- Dados na nuvem (não perdem se trocar de celular)

### Fase 3 — Multiusuário (4 semanas)
- Convidar encarregados para uma obra
- Permissões: Admin / Encarregado / Somente Leitura
- Notificações push de novos registros

### Fase 4 — SaaS (2-3 meses)
- Planos: Grátis (1 obra) / Pro R$49/mês / Empresa R$199/mês
- Portal do construtor (dashboard web desktop)
- Integração com SINAPI para composição de preços
- Relatórios automatizados por e-mail

---

## 5. INTEGRAÇÃO SUPABASE — CÓDIGO

### Instalar SDK
```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
```

### Inicializar
```javascript
const { createClient } = supabase;
const sb = createClient(
  'https://SEU_PROJETO.supabase.co',
  'SUA_ANON_KEY'
);
```

### Login
```javascript
const { data, error } = await sb.auth.signInWithPassword({
  email: 'mestre@email.com',
  password: '123456'
});
```

### Salvar Obra
```javascript
const { data, error } = await sb
  .from('obras')
  .insert({ nome: 'Residencial Andrade', endereco: 'Rua X, 123' });
```

### Buscar Registros
```javascript
const { data: registros } = await sb
  .from('registros')
  .select('*, fotos(*)')
  .eq('obra_id', obraId)
  .order('data', { ascending: false });
```

### Upload de Foto
```javascript
const { data } = await sb.storage
  .from('fotos-obra')
  .upload(`obras/${obraId}/${Date.now()}.jpg`, fotoBlob);
const url = sb.storage.from('fotos-obra').getPublicUrl(data.path).data.publicUrl;
```

---

## 6. MONETIZAÇÃO

| Plano      | Preço      | Recursos                                |
|------------|------------|-----------------------------------------|
| Grátis     | R$ 0/mês   | 1 obra, 2 usuários, 100MB fotos        |
| Mestre     | R$ 49/mês  | 10 obras, 10 usuários, 5GB fotos       |
| Construtora| R$ 199/mês | Ilimitado, relatórios Excel, API       |
| Enterprise | Sob consulta| White label, integração ERP, SINAPI   |

---

*MestrApp — Feito para quem constrói o Brasil* 🏗️
