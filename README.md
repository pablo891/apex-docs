# 🏪 APEX IMPORTS — Sistema ERP

> **Sistema ERP completo para loja de vestuários esportivos**  
> Desenvolvido com React + Vite (Frontend) e Express + SQLite (Backend)

---

## 📌 Índice

- [O que é o Apex Imports?](#-o-que-é-o-apex-imports)
- [Como funciona o sistema?](#-como-funciona-o-sistema)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas e Suas Funções](#-tecnologias-utilizadas-e-suas-funções)
- [Arquitetura do Projeto](#-arquitetura-do-projeto)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação e Configuração](#-instalação-e-configuração)
- [Executando o Projeto](#-executando-o-projeto)
- [Módulos do Sistema](#-módulos-do-sistema)
  - [E-commerce (Cliente)](#-e-commerce-cliente)
  - [Painel Administrativo](#-painel-administrativo)
- [Endpoints da API](#-endpoints-da-api)
- [Banco de Dados](#-banco-de-dados)
- [Autenticação e Segurança](#-autenticação-e-segurança)
- [Design System](#-design-system)
- [Regras de Negócio e Automações](#-regras-de-negócio-e-automações)
- [Scripts Disponíveis](#-scripts-disponíveis)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Credenciais Padrão](#-credenciais-padrão)
- [Roadmap e Propostas Futuras](#-roadmap-e-propostas-futuras)
- [Licença](#-licença)

---

## 🎯 O que é o Apex Imports?

O **Apex Imports** é um **sistema ERP (Enterprise Resource Planning)** — ou seja, um sistema de gestão empresarial — desenvolvido sob medida para a **Apex Imports™**, uma loja especializada em vestuários esportivos (camisas, shorts, tênis, bonés e acessórios de marcas como Nike, Adidas, Puma e Jordan).

### O problema que ele resolve

Gerenciar uma loja de roupas esportivas envolve diversos desafios simultâneos: controlar o estoque de centenas de variações de produtos (cada camisa pode ter 4 tamanhos × 3 cores = 12 variações), registrar vendas, acompanhar pedidos, gerenciar clientes e controlar as finanças. Fazer isso manualmente ou com planilhas é ineficiente e propenso a erros.

O Apex Imports **centraliza toda essa gestão em um único sistema web**, acessível de qualquer dispositivo com um navegador.

### As duas interfaces do sistema

O sistema possui **duas interfaces** que trabalham juntas:

1. **🛍️ E-commerce (para o cliente)** — Uma vitrine online onde os clientes navegam pelos produtos, visualizam detalhes, e são direcionados para finalizar a compra diretamente pelo **WhatsApp** da loja. Funciona como uma "loja virtual de catálogo", sem carrinho de compras — o contato é humano e personalizado.

2. **📊 Painel Administrativo (para o dono/funcionário)** — Um painel completo de gestão onde o administrador controla tudo: cadastra produtos, registra vendas, gerencia estoque, acompanha pedidos através de um quadro Kanban, controla despesas e visualiza relatórios financeiros com gráficos.

### Como as duas interfaces se conectam

Quando o administrador cadastra um produto no painel e o marca como "ativo", esse produto aparece automaticamente na vitrine do e-commerce. Quando uma venda é registrada, o estoque é decrementado automaticamente. Se um produto fica sem estoque, ele é ocultado da vitrine. Tudo funciona de forma **integrada e automatizada**.

---

## 🔗 Como funciona o sistema?

O projeto é um **monorepo** — ou seja, um único repositório que contém dois projetos independentes que trabalham juntos:

| Aplicação | O que é | Porta | Tecnologias principais |
|-----------|---------|-------|----------------------|
| `apex-imports-front` | O **Frontend** — tudo o que o usuário vê e interage (telas, botões, formulários) | `3000` | React, Vite, CSS |
| `apex-imports-backend` | O **Backend** — a "inteligência" por trás do sistema (lógica, banco de dados, segurança) | `3001` | Express, SQLite, JWT |

**Na prática, funciona assim:**

1. O usuário acessa `http://localhost:3000` no navegador
2. O **Vite** serve a aplicação React (as telas e componentes)
3. Quando a tela precisa de dados (ex.: listar produtos), o React faz uma requisição para `/api/produtos`
4. O **proxy do Vite** redireciona essa requisição para o backend em `http://localhost:3001`
5. O **Express** processa a requisição, consulta o **banco de dados SQLite** e retorna os dados
6. O React recebe os dados e renderiza na tela

> 💡 **O que é um monorepo?** É uma estratégia de organização onde frontend e backend vivem no mesmo repositório Git, facilitando o desenvolvimento e a manutenção do projeto como um todo. As dependências são gerenciadas pelo sistema de **NPM Workspaces**.

---

## ✨ Funcionalidades

### 🛍️ E-commerce (Interface do Cliente)
- **Landing Page** com design responsivo e animações sofisticadas (seções dark/light intercaladas)
- **Catálogo de Produtos** com filtros por categoria, marca, preço e busca textual
- **Página de Detalhes** do produto com galeria de imagens e seleção de variações (tamanho/cor)
- **Integração WhatsApp** — botão CTA gera mensagem pré-formatada com dados do produto
- **Botão flutuante WhatsApp** — acesso rápido em todas as páginas
- **Design 100% responsivo** (mobile-first)

### 📊 Painel Administrativo
- **Dashboard** com métricas em tempo real (vendas, faturamento, lucro, ticket médio)
- **Gestão de Produtos** com variações (tamanho + cor), upload de fotos e controle de estoque
- **Gestão de Vendas** com cálculo automático, desconto e múltiplas formas de pagamento
- **Gestão de Clientes** com histórico de compras e total gasto
- **Painel Kanban** de atendimento com drag-and-drop para gerenciar status de pedidos
- **Gestão de Despesas** com categorias e resumo mensal
- **Relatórios** com gráficos comparativos e exportação em PDF
- **Configurações** da loja (dados, categorias, marcas, WhatsApp)
- **Autenticação JWT** com rotas protegidas

---

## 🛠️ Tecnologias Utilizadas e Suas Funções

Abaixo está a explicação de **cada tecnologia** usada no projeto e **por que ela é necessária** — qual papel ela exerce no funcionamento do sistema.

### 🖥️ Frontend (o que o usuário vê)

#### ⚛️ React `v18.3`
**O que é:** Biblioteca JavaScript criada pelo Facebook para construir interfaces de usuário.  
**Função no projeto:** É o coração de toda a interface. Cada tela que o usuário vê — a landing page, o catálogo de produtos, o dashboard do admin, os formulários — são **componentes React**. Ele permite criar interfaces dinâmicas que atualizam automaticamente quando os dados mudam, sem precisar recarregar a página.

#### ⚡ Vite `v6.2`
**O que é:** Ferramenta moderna de build e servidor de desenvolvimento para projetos web.  
**Função no projeto:** É o "motor" que roda o frontend durante o desenvolvimento. Ele compila o código React instantaneamente, recarrega o navegador automaticamente a cada alteração (Hot Module Replacement), e também atua como **proxy reverso** — redirecionando as chamadas `/api/*` do frontend para o backend na porta 3001. Em produção, ele gera o build otimizado e minificado.

#### 🧭 React Router DOM `v7.2`
**O que é:** Biblioteca de roteamento para aplicações React.  
**Função no projeto:** Permite que o sistema funcione como uma **SPA (Single Page Application)** — ou seja, ao navegar entre `/`, `/produtos`, `/admin/dashboard`, etc., a página não recarrega por completo. Ele gerencia todas as rotas, incluindo as **rotas protegidas** do painel administrativo (que exigem login).

#### 📊 Recharts `v2.15`
**O que é:** Biblioteca de gráficos para React, baseada em SVG.  
**Função no projeto:** Responsável por renderizar todos os **gráficos e visualizações de dados** no Dashboard do administrador — gráficos de linha (vendas diárias), barras (produtos mais vendidos), pizza (vendas por categoria) e os cards de métricas com comparativos.

#### 🖱️ @dnd-kit `(Core v6.3 + Sortable v10.0)`
**O que é:** Kit de drag-and-drop (arrastar e soltar) para React.  
**Função no projeto:** É a tecnologia por trás do **Painel Kanban de Atendimento**. Permite que o administrador arraste os cards de pedidos entre as colunas (Novo Pedido → Confirmado → Em Separação → Enviado → Entregue) de forma visual e intuitiva, atualizando o status do pedido automaticamente no banco de dados.

#### 🎨 Lucide React `v0.475`
**O que é:** Biblioteca de ícones SVG otimizados.  
**Função no projeto:** Fornece todos os **ícones** usados na interface — ícones de menu, botões, indicadores de status, categorias, ações (editar, excluir, salvar), etc. São ícones vetoriais leves e consistentes.

#### 🎨 CSS Vanilla (com Design Tokens)
**O que é:** CSS puro (sem frameworks como Tailwind ou Bootstrap), usando variáveis CSS.  
**Função no projeto:** Toda a estilização visual do sistema — cores, espaçamentos, tipografia, animações, responsividade — é feita com CSS customizado. As **variáveis CSS** (Design Tokens) garantem consistência visual, como `--primary: #E31B23` (vermelho Apex) usado em todo o projeto.

---

### ⚙️ Backend (a lógica por trás)

#### 🟢 Node.js
**O que é:** Ambiente de execução que permite rodar JavaScript fora do navegador, no servidor.  
**Função no projeto:** É a base sobre a qual o servidor roda. Permite que todo o backend seja escrito em JavaScript — a mesma linguagem do frontend — facilitando o desenvolvimento.

#### 🚂 Express `v5.2`
**O que é:** Framework web minimalista para Node.js.  
**Função no projeto:** É o framework que cria e gerencia a **API REST** do sistema. Ele recebe as requisições do frontend (ex.: "listar produtos", "registrar venda"), processa a lógica de negócio, consulta o banco de dados e retorna as respostas em formato JSON. Toda rota `/api/*` passa pelo Express.

#### 🗄️ better-sqlite3 `v12.6`
**O que é:** Driver nativo para banco de dados SQLite em Node.js, com alto desempenho.  
**Função no projeto:** É o **banco de dados** do sistema. Todas as informações — produtos, clientes, vendas, despesas, configurações — são armazenadas em um único arquivo (`database.sqlite`). Usa o **modo WAL** (Write-Ahead Logging) para permitir leituras e escritas simultâneas com melhor performance. Diferente de bancos como PostgreSQL ou MySQL, não precisa de um servidor separado.

#### 🔐 JSON Web Token (JWT) `v9.0`
**O que é:** Padrão para criar tokens de autenticação seguros e stateless.  
**Função no projeto:** Cuida da **autenticação do administrador**. Quando o admin faz login, o servidor gera um token JWT criptografado. Esse token é enviado pelo frontend em todas as requisições às rotas protegidas (via header `Authorization: Bearer <token>`). O servidor valida o token para garantir que apenas usuários autenticados acessem o painel admin.

#### 🔒 bcryptjs `v3.0`
**O que é:** Biblioteca para hash seguro de senhas.  
**Função no projeto:** **Protege as senhas dos administradores.** Em vez de salvar a senha em texto puro no banco de dados, o bcrypt transforma ela em um hash irreversível (ex.: `admin123` → `$2a$10$x8Kz...`). Na hora do login, ele compara o hash armazenado com a senha digitada.

#### 📁 Multer `v2.1`
**O que é:** Middleware para lidar com upload de arquivos em Node.js.  
**Função no projeto:** Gerencia o **upload de fotos dos produtos**. Quando o administrador envia uma imagem pelo formulário de cadastro de produto, o Multer recebe o arquivo, valida o formato (aceita JPG, PNG, WebP, até 5MB), gera um nome único (UUID) e salva no diretório `uploads/`.

#### 📄 PDFKit `v0.15`
**O que é:** Biblioteca para geração de documentos PDF em Node.js.  
**Função no projeto:** Gera os **relatórios e comprovantes de pedidos em PDF**. Quando o administrador solicita um relatório ou precisa de um comprovante de venda, o sistema monta o documento PDF dinamicamente com os dados do banco de dados.

#### 🆔 UUID `v13.0`
**O que é:** Gerador de identificadores únicos universais.  
**Função no projeto:** Todo registro no banco de dados (produto, cliente, venda, etc.) recebe um **ID único gerado por UUID v4** em vez de IDs sequenciais numéricos. Isso garante que os IDs sejam únicos globalmente e não previsíveis.

#### 🔧 dotenv `v17.3`
**O que é:** Biblioteca para carregar variáveis de ambiente a partir de um arquivo `.env`.  
**Função no projeto:** Permite **configurar o sistema sem alterar o código-fonte**. Informações sensíveis ou configuráveis — como a porta do servidor, a chave secreta JWT e o caminho do banco de dados — ficam no arquivo `.env` e são lidas em tempo de execução.

#### 🌐 CORS `v2.8`
**O que é:** Middleware para configurar Cross-Origin Resource Sharing.  
**Função no projeto:** Controla **quais origens (domínios) podem acessar a API**. Por padrão, permite acesso de `localhost:3000` (frontend em desenvolvimento) e `apeximports.com.br` (produção). Sem essa configuração, o navegador bloquearia as requisições do frontend para o backend por questões de segurança.

---

### 🧰 Ferramentas de Desenvolvimento

#### 📦 NPM Workspaces
**Função:** Gerencia o **monorepo** — permite que `apex-imports-front` e `apex-imports-backend` compartilhem o mesmo `node_modules` e sejam instalados com um único `npm install` na raiz do projeto. Também permite executar scripts de qualquer workspace a partir da raiz (ex.: `npm run dev:front`).

#### 📝 Git
**Função:** **Controle de versão** do código-fonte, permitindo rastrear alterações, criar branches e colaborar no desenvolvimento.

---

## 🏗️ Arquitetura do Projeto

```
┌─────────────────────────────────────────────────────────┐
│                      MONOREPO                           │
│                (NPM Workspaces + Git)                   │
├──────────────────────┬──────────────────────────────────┤
│                      │                                  │
│   apex-imports-front │    apex-imports-backend          │
│   ┌──────────────┐   │    ┌──────────────────┐         │
│   │   Vite Dev   │   │    │   Express 5 API  │         │
│   │   Server     │───┼───▶│   (port 3001)    │         │
│   │  (port 3000) │   │    │                  │         │
│   │              │   │    │  ┌─────────────┐ │         │
│   │  ┌────────┐  │   │    │  │ better-     │ │         │
│   │  │ React  │  │   │    │  │ sqlite3     │ │         │
│   │  │ 18 SPA │  │   │    │  │ (WAL mode)  │ │         │
│   │  └────────┘  │   │    │  └─────────────┘ │         │
│   │              │   │    │                  │         │
│   │  Proxy:      │   │    │  ┌─────────────┐ │         │
│   │  /api → 3001 │   │    │  │  Multer     │ │         │
│   │  /uploads →  │   │    │  │  (uploads/) │ │         │
│   │    3001      │   │    │  └─────────────┘ │         │
│   └──────────────┘   │    └──────────────────┘         │
│                      │                                  │
└──────────────────────┴──────────────────────────────────┘
```

### Fluxo de Dados

```
Usuário (Browser) ──▶ Vite Dev Server (:3000) ──proxy──▶ Express API (:3001) ──▶ SQLite DB
                           │                                    │
                     React SPA (CSR)                  JWT Auth + CORS
                     React Router                     Multer (uploads)
                     Recharts                         PDFKit (relatórios)
                     @dnd-kit (Kanban)                UUID (IDs)
```

---

## 📂 Estrutura de Pastas

```
apex-imports/
├── package.json                          # Monorepo root (NPM Workspaces)
├── logo-apex-imports.png                 # Logo da marca
├── APEX_IMPORTS_ERP_PLAN.md              # Documento de planejamento do ERP
│
├── apex-imports-front/                   # 🖥️ Frontend (Vite + React)
│   ├── package.json
│   ├── vite.config.js                    # Config: proxy, porta 3000
│   ├── index.html                        # Entry HTML
│   └── src/
│       ├── principal.jsx                 # Ponto de entrada React (main)
│       ├── Aplicativo.jsx                # Rotas e layout principal
│       ├── estilos/
│       │   └── global.css                # Design System (CSS tokens)
│       ├── contexto/
│       │   └── ContextoAutenticacao.jsx  # Context API — autenticação
│       ├── servicos/
│       │   └── api.js                    # Camada de serviço HTTP (fetch)
│       ├── componentes/
│       │   ├── LogoApex.jsx              # Componente SVG do logo
│       │   ├── interface/
│       │   │   ├── JanelaModal.jsx       # Modal reutilizável
│       │   │   └── Notificacao.jsx       # Sistema de notificações toast
│       │   └── administracao/
│       │       └── LayoutAdministracao.jsx  # Layout sidebar + header (admin)
│       └── paginas/
│           ├── Inicio.jsx                # Landing page (e-commerce)
│           ├── pagina-inicial.css        # Estilos da landing page
│           ├── Catalogo.jsx              # Catálogo de produtos
│           ├── DetalheProduto.jsx        # Detalhes do produto
│           └── administracao/
│               ├── Entrar.jsx            # Login administrativo
│               ├── Painel.jsx            # Dashboard com métricas
│               ├── Produtos.jsx          # CRUD de produtos
│               ├── Vendas.jsx            # CRUD de vendas
│               ├── Clientes.jsx          # CRUD de clientes
│               ├── QuadroKanban.jsx      # Painel Kanban (drag-and-drop)
│               ├── Despesas.jsx          # CRUD de despesas
│               ├── Relatorios.jsx        # Relatórios e gráficos
│               └── Configuracoes.jsx     # Configurações da loja
│
├── apex-imports-backend/                 # ⚙️ Backend (Express + SQLite)
│   ├── package.json
│   ├── .env                              # Variáveis de ambiente
│   ├── database.sqlite                   # Banco de dados SQLite
│   ├── uploads/                          # Diretório de imagens enviadas
│   └── src/
│       ├── servidor.js                   # Server Express (entry point)
│       ├── banco-dados.js                # Schema e inicialização do DB
│       ├── semente.js                    # Seed: dados iniciais
│       ├── intermediarios/
│       │   ├── autenticacao.js           # Middleware JWT
│       │   └── envio.js                  # Middleware Multer (upload)
│       ├── rotas/
│       │   ├── autenticacao.js           # POST /api/auth/login, GET /me
│       │   ├── produtos.js              # CRUD + upload de fotos
│       │   ├── clientes.js              # CRUD de clientes
│       │   ├── vendas.js                # CRUD + automações de estoque
│       │   ├── despesas.js              # CRUD de despesas
│       │   ├── entradas.js             # Entrada de produtos (fornecedor)
│       │   ├── painel.js               # Métricas agregadas do dashboard
│       │   ├── categorias.js           # CRUD de categorias
│       │   ├── marcas.js               # CRUD de marcas
│       │   └── configuracoes.js        # Configurações chave-valor
│       └── utils/
│           └── pdf-pedido.js            # Geração de PDF de pedidos
```

---

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- **Node.js** — versão 18 ou superior
- **npm** — versão 8 ou superior (vem com o Node.js)
- **Git** — para clonar o repositório

---

## 🚀 Instalação e Configuração

### 1. Clone o repositório

```bash
git clone https://github.com/pablo891/apex-imports-backend.git apex-imports
cd apex-imports
```

### 2. Instale as dependências

Na raiz do monorepo, um único comando instala as dependências de ambos os workspaces:

```bash
npm install
```

### 3. Configure as variáveis de ambiente

O arquivo `.env` já existe em `apex-imports-backend/` com valores padrão:

```env
PORT=3001
JWT_SECRET=apex-imports-secret-key-2026
DB_PATH=./database.sqlite
UPLOAD_DIR=./uploads
```

> ⚠️ **Para produção**, altere o `JWT_SECRET` para uma chave segura e única.

### 4. Popule o banco de dados (Seed)

Para criar dados iniciais (admin, categorias, marcas, produtos de exemplo, clientes):

```bash
npm run seed
```

---

## ▶️ Executando o Projeto

### Desenvolvimento

Execute frontend e backend em terminais separados:

```bash
# Terminal 1 — Backend (API)
npm run dev:backend

# Terminal 2 — Frontend (React)
npm run dev:front
```

Ou utilize ferramentas como `concurrently` para rodar ambos simultaneamente.

| Serviço | URL |
|---------|-----|
| **Frontend (E-commerce + Admin)** | http://localhost:3000 |
| **API Backend** | http://localhost:3001 |
| **Health Check** | http://localhost:3001/api/health |

### Produção (Build)

```bash
# Gerar build otimizado do frontend
npm run build:front

# Iniciar backend em produção
npm run start:backend
```

---

## 📦 Módulos do Sistema

### 🛍️ E-commerce (Cliente)

| Página | Rota | Descrição |
|--------|------|-----------|
| **Landing Page** | `/` | Hero section, categorias, produtos em destaque, diferenciais, promoções, footer |
| **Catálogo** | `/produtos` | Grid de produtos com filtros, busca, ordenação e paginação |
| **Detalhes do Produto** | `/produto/:id` | Galeria de fotos, variações, preço, botão WhatsApp com mensagem pré-formatada |

**Componentes globais:**
- Navbar com logo, links e busca
- Botão flutuante do WhatsApp
- Footer com informações de contato e redes sociais

---

### 🔐 Painel Administrativo

Acesso via `/admin/login` → rotas protegidas com JWT.

| Módulo | Rota | Descrição |
|--------|------|-----------|
| **Login** | `/admin/login` | Autenticação com email e senha |
| **Dashboard** | `/admin/dashboard` | Cards de métricas, gráficos de vendas (Recharts), alertas de estoque |
| **Produtos** | `/admin/produtos` | CRUD completo com variações, upload de fotos, controle de estoque |
| **Vendas** | `/admin/vendas` | Registro de vendas com busca de clientes/produtos, desconto, formas de pagamento |
| **Clientes** | `/admin/clientes` | Cadastro completo com CPF, endereço, histórico de compras |
| **Atendimento** | `/admin/atendimento` | Painel Kanban com drag-and-drop (@dnd-kit) para gerenciar status dos pedidos |
| **Despesas** | `/admin/despesas` | Controle financeiro por categoria com resumo mensal |
| **Relatórios** | `/admin/relatorios` | Relatórios de vendas, financeiro e estoque com exportação PDF |
| **Configurações** | `/admin/configuracoes` | Dados da loja, WhatsApp, categorias e marcas |

**Colunas do Kanban:**

| Status | Fluxo |
|--------|-------|
| 📥 Novo Pedido | → ✅ Confirmado → 📦 Em Separação → 🚚 Enviado → ✔️ Entregue |
| ❌ Cancelado | (qualquer etapa) |

---

## 🌐 Endpoints da API

Base URL: `http://localhost:3001/api`

### Autenticação
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `POST` | `/auth/login` | ❌ | Login com email/senha → retorna JWT |
| `GET` | `/auth/me` | ✅ | Dados do usuário autenticado |

### Produtos
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/produtos` | ✅ | Lista todos os produtos (admin) |
| `GET` | `/produtos/publicos` | ❌ | Lista produtos ativos (e-commerce) |
| `GET` | `/produtos/:id` | ❌ | Detalhes de um produto |
| `POST` | `/produtos` | ✅ | Criar produto |
| `PUT` | `/produtos/:id` | ✅ | Atualizar produto |
| `DELETE` | `/produtos/:id` | ✅ | Excluir produto |
| `POST` | `/produtos/:id/foto` | ✅ | Upload de foto (Multer) |

### Clientes
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/clientes` | ✅ | Listar clientes |
| `GET` | `/clientes/:id` | ✅ | Detalhes do cliente |
| `POST` | `/clientes` | ✅ | Criar cliente |
| `PUT` | `/clientes/:id` | ✅ | Atualizar cliente |
| `DELETE` | `/clientes/:id` | ✅ | Excluir cliente |

### Vendas
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/vendas` | ✅ | Listar vendas |
| `GET` | `/vendas/:id` | ✅ | Detalhes da venda |
| `POST` | `/vendas` | ✅ | Registrar nova venda (decrementa estoque) |
| `PUT` | `/vendas/:id` | ✅ | Atualizar venda |
| `PATCH` | `/vendas/:id/status` | ✅ | Atualizar status do pedido (Kanban) |
| `DELETE` | `/vendas/:id` | ✅ | Cancelar venda (estorna estoque) |

### Despesas
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/despesas` | ✅ | Listar despesas |
| `GET` | `/despesas/resumo/mensal` | ✅ | Resumo mensal por categoria |
| `POST` | `/despesas` | ✅ | Registrar despesa |
| `PUT` | `/despesas/:id` | ✅ | Atualizar despesa |
| `DELETE` | `/despesas/:id` | ✅ | Excluir despesa |

### Entradas de Produtos
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/entradas` | ✅ | Listar entradas |
| `POST` | `/entradas` | ✅ | Registrar entrada (atualiza estoque automaticamente) |

### Dashboard
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/dashboard` | ✅ | Métricas agregadas (vendas, faturamento, lucro, top produtos) |

### Categorias / Marcas
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/categorias` | ❌ | Listar categorias |
| `POST` | `/categorias` | ✅ | Criar categoria |
| `PUT` | `/categorias/:id` | ✅ | Atualizar categoria |
| `DELETE` | `/categorias/:id` | ✅ | Excluir categoria |
| `GET` | `/marcas` | ❌ | Listar marcas |
| `POST` | `/marcas` | ✅ | Criar marca |
| `DELETE` | `/marcas/:id` | ✅ | Excluir marca |

### Configurações
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/configuracoes` | ✅ | Obter todas as configurações |
| `GET` | `/configuracoes/whatsapp` | ❌ | Número do WhatsApp (público) |
| `PUT` | `/configuracoes` | ✅ | Atualizar configurações |

### Utilitários
| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/health` | ❌ | Health check da API |

---

## 🗃️ Banco de Dados

O projeto utiliza **SQLite** via `better-sqlite3` com **WAL mode** habilitado para melhor performance de leitura/escrita concorrente. As foreign keys estão ativadas (`PRAGMA foreign_keys = ON`).

### Tabelas

| Tabela | Descrição | Campos Principais |
|--------|-----------|-------------------|
| `usuarios` | Administradores do sistema | id, nome, email, senha (bcrypt), role |
| `categorias` | Categorias de produtos | id, nome, descricao, icone, ativo |
| `marcas` | Marcas de produtos | id, nome, ativo |
| `produtos` | Catálogo de produtos | id, nome, sku (único), preço custo/venda, margem, fotos, tags, ativo |
| `variacoes` | Variações por tamanho + cor | id, produto_id (FK), tamanho, cor, estoque |
| `clientes` | Cadastro de clientes | id, nome, cpf (único), telefone, email, endereço, total_gasto |
| `vendas` | Registro de vendas | id, numero_pedido, cliente_id (FK), valor_total, status_pagamento, status_pedido |
| `venda_itens` | Itens de cada venda | id, venda_id (FK), produto_id (FK), variacao_id (FK), quantidade, preco_unitario |
| `despesas` | Controle financeiro | id, descricao, categoria, valor, data, recorrente, status |
| `entradas` | Entradas de fornecedor | id, produto_id (FK), variacao_id (FK), quantidade, preco_custo_unitario, fornecedor |
| `configuracoes` | Configurações chave-valor | chave (PK), valor |

### Diagrama de Relacionamentos

```
categorias ◀─── produtos ───▶ marcas
                    │
                    ├──▶ variacoes
                    │
                    ├──▶ venda_itens ◀── vendas ──▶ clientes
                    │
                    └──▶ entradas
```

---

## 🔐 Autenticação e Segurança

| Recurso | Implementação |
|---------|---------------|
| **Autenticação** | JWT (JSON Web Token) via header `Authorization: Bearer <token>` |
| **Hash de Senhas** | bcryptjs com salt rounds = 10 |
| **Middleware** | `authMiddleware` valida token em rotas protegidas |
| **CORS** | Origens permitidas: `localhost:5173`, `localhost:3000`, `apeximports.com.br` |
| **Upload** | Multer com filtro de extensões (JPG, PNG, WebP) e limite de 5MB |
| **Armazenamento de Token** | `localStorage` no frontend (`apex_token`) |

---

## 🎨 Design System

A identidade visual é implementada com **CSS Custom Properties** (variáveis CSS) no arquivo `global.css`.

### Paleta de Cores

| Token | Cor | Uso |
|-------|-----|-----|
| `--primary` | `#E31B23` (vermelho) | CTAs, destaques, acentos |
| `--bg-dark` | `#0A0A0A` (preto) | Fundo principal (admin) |
| `--bg-card` | `#1A1A1A` | Cards e painéis |
| `--bg-surface` | `#242424` | Superfícies secundárias |
| `--text-primary` | `#FFFFFF` | Texto principal |
| `--success` | `#22C55E` | Status positivo, lucro |
| `--warning` | `#F59E0B` | Alertas, pendências |
| `--danger` | `#EF4444` | Erros, exclusão |
| `--info` | `#3B82F6` | Informações, links |

### Tipografia
- **Títulos:** Montserrat (bold, uppercase)
- **Corpo:** Inter / Roboto

### Estilo
- **Tema escuro** no Painel Administrativo
- **Tema claro com seções dark** na Landing Page
- **Glassmorphism** sutil em cards
- **Micro-animações** em hover e transições
- **Ícones:** Lucide React

---

## ⚙️ Regras de Negócio e Automações

### Automação de Estoque
- ✅ Registro de venda → **decrementa** estoque da variação automaticamente
- ✅ Cancelamento de venda → **estorna** estoque automaticamente
- ✅ Entrada de produto (fornecedor) → **incrementa** estoque se o SKU existir
- ✅ Produto com estoque 0 → ocultado do e-commerce

### Automação de Precificação
- ✅ Margem de lucro calculada automaticamente: `(venda - custo) / venda × 100`
- ✅ Recálculo automático ao alterar preço de custo ou venda

### Automação de Tags
- 🔥 **Best Seller** — mais vendido do mês
- 🆕 **Novidade** — cadastrado há menos de 15 dias
- 📉 **Encalhado** — sem vendas há mais de 30 dias
- ⚡ **Promoção** — preço abaixo do original
- ⚠️ **Estoque Crítico** — abaixo do limite configurável

### Vinculação entre Módulos
- Venda registrada → atualiza Estoque, Histórico do Cliente, Dashboard, Kanban
- Entrada registrada → atualiza Estoque
- Status alterado no Kanban → sincroniza com módulo de Vendas
- Dashboard calcula lucro: `Faturamento - Despesas = Lucro Líquido`

---

## 📜 Scripts Disponíveis

Execute todos os scripts a partir da **raiz do monorepo**:

| Comando | Descrição |
|---------|-----------|
| `npm run dev:front` | Inicia o frontend em modo desenvolvimento (porta 3000) |
| `npm run build:front` | Gera build de produção do frontend |
| `npm run dev:backend` | Inicia o backend em modo desenvolvimento (porta 3001) |
| `npm run start:backend` | Inicia o backend em modo produção |
| `npm run seed` | Popula o banco de dados com dados iniciais |

---

## 🔧 Variáveis de Ambiente

Arquivo: `apex-imports-backend/.env`

| Variável | Valor Padrão | Descrição |
|----------|-------------|-----------|
| `PORT` | `3001` | Porta do servidor Express |
| `JWT_SECRET` | `apex-imports-secret-key-2026` | Chave secreta para assinar tokens JWT |
| `DB_PATH` | `./database.sqlite` | Caminho para o arquivo do banco de dados |
| `UPLOAD_DIR` | `./uploads` | Diretório para armazenar imagens enviadas |
| `CORS_ORIGINS` | *(opcional)* | Origens adicionais para CORS (separadas por vírgula) |

O frontend suporta a variável opcional:
| Variável | Valor Padrão | Descrição |
|----------|-------------|-----------|
| `VITE_API_BASE` | `/api` | URL base da API (para deploy custom) |

---

## 🔑 Credenciais Padrão

Após executar o seed (`npm run seed`):

| Campo | Valor |
|-------|-------|
| **E-mail** | `admin@apexmports.com` |
| **Senha** | `admin123` |

> ⚠️ **Altere essas credenciais antes de qualquer deploy em produção.**

---

## 🚀 Propostas Futuras

O Apex Imports foi construído com uma base sólida e modular, pensada para crescer. Abaixo estão as **evoluções planejadas** para o sistema, organizadas por prioridade e complexidade.

---

### 🔴 Fase 1 — Infraestrutura (Prioridade Alta)

Melhorias fundamentais que preparam o sistema para crescer com segurança.

#### 🐘 Migração para PostgreSQL
**O que muda:** Substituir o SQLite (banco em arquivo) por PostgreSQL (banco profissional com servidor dedicado).  
**Por que é importante:** O SQLite não suporta bem múltiplos acessos simultâneos. Conforme a loja crescer com mais clientes, vendedores e integrações, o PostgreSQL garante estabilidade, transações robustas (essenciais para pagamentos) e suporte a dados flexíveis com JSONB.  
**Tecnologias:** `pg` (driver PostgreSQL para Node.js) ou **Prisma ORM** (abstrai o banco e facilita futuras migrações).  
**Serviços recomendados:** Supabase, Neon ou Railway (todos com plano gratuito).

#### 🔄 Atualizações em Tempo Real (WebSocket)
**O que muda:** O cliente recebe notificações instantâneas sobre o status do pedido, sem precisar atualizar a página.  
**Por que é importante:** Hoje, para ver se o pedido mudou de status, o cliente precisa recarregar a tela. Com WebSocket + PostgreSQL LISTEN/NOTIFY, o sistema "empurra" a informação para o navegador do cliente automaticamente.  
**Tecnologias:** `Socket.io` ou `ws` (WebSocket nativo) no backend + cliente WebSocket no React.  
**Exemplo prático:** Vendedor arrasta card no Kanban de "Em Separação" → "Enviado" → cliente recebe no celular: *"Seu pedido foi enviado! 🚚 Rastreio: BR123456789"*.

#### ☁️ Armazenamento de Imagens na Nuvem
**O que muda:** As fotos dos produtos deixam de ser salvas no servidor local (`/uploads`) e passam para um serviço de armazenamento na nuvem.  
**Por que é importante:** Se o servidor for reinstalado ou migrado, as imagens não se perdem. Além disso, serviços de nuvem oferecem CDN (entrega as imagens mais rápido para o cliente).  
**Tecnologias:** AWS S3, Cloudflare R2, Supabase Storage ou Firebase Storage.

---

### 🟡 Fase 2 — Funcionalidades de Negócio (Prioridade Média-Alta)

Recursos que agregam valor direto ao negócio e à experiência do cliente.

#### 💳 Integração com Gateways de Pagamento
**O que muda:** O cliente poderá pagar diretamente pelo e-commerce (Pix, cartão de crédito/débito, boleto), sem precisar ir ao WhatsApp.  
**Por que é importante:** Reduz a fricção na compra — quanto menos passos, mais vendas. Permite também pagamento parcelado e gera comprovantes automáticos.  
**Tecnologias:** Mercado Pago API, Stripe, PagSeguro ou Asaas.  
**Funcionalidades:**
- Checkout integrado no e-commerce
- Pix com QR Code gerado automaticamente
- Confirmação automática de pagamento (webhooks)
- Atualização automática do status do pedido para "Confirmado"
- Comprovantes e notas fiscais

#### 👥 Sistema Multi-Vendedor
**O que muda:** Múltiplos vendedores podem acessar o painel admin com diferentes níveis de permissão.  
**Por que é importante:** Conforme a equipe crescer, cada vendedor precisa ter acesso apenas ao que compete a ele (ex.: um vendedor pode registrar vendas, mas não pode alterar configurações ou excluir produtos).  
**Funcionalidades:**
- Perfis de acesso: Administrador, Gerente, Vendedor
- Registro de qual vendedor realizou cada venda
- Dashboard individual por vendedor (metas, comissões)
- Log de atividades (auditoria de quem fez o quê)

#### 📱 Área do Cliente ("Minha Conta")
**O que muda:** O cliente cria uma conta no e-commerce e pode acompanhar seus pedidos, histórico de compras e dados pessoais.  
**Por que é importante:** Hoje o cliente só consegue informações pelo WhatsApp. Com uma área logada, ele tem autonomia para verificar o status do pedido, reimprimir comprovantes e atualizar seu endereço.  
**Funcionalidades:**
- Cadastro/login do cliente (email + senha ou login social com Google)
- Timeline de status do pedido em tempo real
- Histórico de compras com detalhes
- Lista de favoritos / desejos
- Endereços salvos

#### 📦 Rastreamento de Entregas
**O que muda:** Integração com APIs de rastreamento (Correios, transportadoras) para acompanhar a entrega em tempo real.  
**Por que é importante:** Reduz drasticamente a quantidade de mensagens no WhatsApp perguntando "cadê meu pedido?".  
**Tecnologias:** API dos Correios, Melhor Envio ou Frenet.

---

### 🟢 Fase 3 — Experiência e Engajamento (Prioridade Média)

Melhorias que elevam a experiência do cliente e aumentam a retenção.

#### 📲 Progressive Web App (PWA)
**O que muda:** O e-commerce poderá ser "instalado" no celular do cliente como se fosse um app nativo, com ícone na tela inicial.  
**Por que é importante:** PWAs carregam mais rápido, funcionam offline (cache) e podem enviar **notificações push** (ex.: "Promoção relâmpago! 20% off em camisas Nike").  
**Tecnologias:** Service Worker + Web App Manifest (já suportados pelo Vite).

#### 🔔 Sistema de Notificações Push
**O que muda:** O sistema envia notificações diretamente no celular/navegador do cliente.  
**Exemplos de uso:**
- "Seu pedido foi enviado! 🚚"
- "Promoção: 30% off em toda a linha Adidas!"
- "O produto que você favoritou voltou ao estoque!"
- "Parabéns pelo aniversário! 🎂 Use o cupom APEX15"

#### 🎟️ Sistema de Cupons e Promoções
**O que muda:** O administrador cria cupons de desconto com regras configuráveis.  
**Funcionalidades:**
- Cupons por porcentagem ou valor fixo
- Validade por data, quantidade de usos ou valor mínimo
- Cupons exclusivos por cliente (fidelização)
- Promoções automáticas (ex.: "Compre 3, leve 4")

#### ⭐ Avaliações e Depoimentos
**O que muda:** Clientes podem avaliar os produtos que compraram com nota e comentário.  
**Por que é importante:** Avaliações geram **prova social** — outros clientes confiam mais ao ver que outros já compraram e aprovaram. Também ajuda no SEO do site.

---

### 🔵 Fase 4 — Inteligência e Escala (Prioridade para o Futuro)

Recursos avançados para quando o sistema estiver maduro e a operação consolidada.

#### 📊 Business Intelligence e Relatórios Avançados
**O que muda:** Relatórios mais sofisticados com previsões, tendências e insights automáticos.  
**Funcionalidades:**
- Previsão de demanda (baseada em histórico de vendas)
- Análise de sazonalidade (quais meses vendem mais?)
- CLV — Customer Lifetime Value (valor total que cada cliente trará ao longo do tempo)
- Relatório de ABC de estoque (quais produtos geram 80% da receita?)
- Exportação avançada e dashboards customizáveis

#### 🔗 Integrações com Sistemas Externos
**O que muda:** O Apex Imports se conecta a outras plataformas e ferramentas.  
**Integrações sugeridas:**

| Integração | Função |
|-----------|--------|
| **Mercado Livre / Shopee** | Publicar produtos automaticamente em marketplaces |
| **Bling / Tiny ERP** | Emissão de notas fiscais (NF-e) |
| **Correios / Melhor Envio** | Cálculo de frete e rastreamento automático |
| **Google Analytics** | Métricas de acesso e comportamento do cliente no e-commerce |
| **WhatsApp Business API** | Mensagens automáticas de status do pedido (não apenas o link wa.me) |
| **Instagram Shopping** | Sincronizar catálogo do e-commerce com a loja do Instagram |
| **Planilhas Google** | Exportação automática de relatórios para Google Sheets |

#### 🧪 Testes Automatizados
**O que muda:** O sistema passa a ter testes automáticos que verificam se tudo funciona corretamente antes de cada atualização.  
**Por que é importante:** Sem testes, cada mudança no código pode quebrar algo que estava funcionando. Testes automatizados detectam problemas antes que o cliente veja.  
**Tecnologias:** Jest (testes unitários do backend), React Testing Library (testes do frontend), Playwright ou Cypress (testes end-to-end que simulam o usuário clicando na tela).

#### 🚀 CI/CD — Deploy Automatizado
**O que muda:** Cada vez que você fizer um `git push`, o sistema é automaticamente testado e publicado (deploy) sem intervenção manual.  
**Tecnologias:** GitHub Actions (gratuito) + Vercel (frontend) + Railway/Render (backend).

#### 🌐 Internacionalização (i18n)
**O que muda:** O e-commerce suporta múltiplos idiomas (português, inglês, espanhol).  
**Por que é importante:** Se a Apex Imports crescer para vender para outros países ou atender turistas, o site se adapta automaticamente ao idioma do visitante.

---

### 📋 Resumo do Roadmap

| Fase | Foco | Principais Entregas |
|------|------|--------------------|
| 🔴 **Fase 1** | Infraestrutura | PostgreSQL, WebSocket (tempo real), armazenamento em nuvem |
| 🟡 **Fase 2** | Negócio | Pagamentos online, multi-vendedor, área do cliente, rastreamento |
| 🟢 **Fase 3** | Experiência | PWA, notificações push, cupons, avaliações |
| 🔵 **Fase 4** | Inteligência | BI avançado, integrações externas, testes automatizados, CI/CD |

> 💡 **Nota:** As fases são sugestões de priorização, não dependências rígidas. Algumas funcionalidades podem ser implementadas em paralelo conforme a necessidade do negócio.

---

## 📄 Licença

ISC

---

<p align="center">
  <strong>🔴 APEX IMPORTS™</strong> — <em>Vista-se como um campeão.</em>
</p>