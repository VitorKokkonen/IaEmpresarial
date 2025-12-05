# InflyIA - Sistema de Assistente Inteligente para Negócios

Um aplicativo web moderno de gerenciamento empresarial com inteligência artificial integrada, desenvolvido com **React**, **TypeScript** e **Tailwind CSS**. O sistema oferece análise financeira, gestão comercial e um assistente IA conversacional para otimizar processos de negócio.

---

## 📋 Sumário

- [Visão Geral](#visão-geral)
- [Funcionalidades Principais](#funcionalidades-principais)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Instalação e Setup](#instalação-e-setup)
- [Como Executar](#como-executar)
- [Configuração de Ambiente](#configuração-de-ambiente)
- [Componentes Principais](#componentes-principais)
- [Páginas](#páginas)
- [Sistema de Autenticação](#sistema-de-autenticação)
- [Styling e Design](#styling-e-design)
- [Scripts Disponíveis](#scripts-disponíveis)
- [Próximos Passos](#próximos-passos)

---

## 🎯 Visão Geral

O **InflyIA** é uma plataforma empresarial que combina dashboards analíticos com um assistente IA conversacional. Permite que usuários acessem dados financeiros, comerciais e educacionais em tempo real, enquanto utilizam um chatbot inteligente para análises, relatórios e sugestões estratégicas.

**Público-alvo:** Empresas, gestores educacionais e consultores de negócio.

---

## ✨ Funcionalidades Principais

### 1. **Autenticação e Autorização**
- Login com email e senha
- Persistência de sessão via localStorage
- Context API para gerenciamento de estado de autenticação
- Redirecionamento automático para login

### 2. **Dashboard Principal (Home)**
- Visualização de estatísticas em tempo real
- Cards informativos com KPIs financeiros, comerciais e educacionais
- Navegação rápida para seções especializadas
- Acesso ao assistente IA

### 3. **Análise Financeira**
- Gráficos de receita e inadimplência
- Relatórios mensais e anuais
- Seletor de períodos customizável
- Exportação de relatórios (em desenvolvimento)

### 4. **Gestão Comercial**
- Dashboard de conversão de leads
- Análise de matrículas
- Acompanhamento de desempenho comercial
- Visualização em grid responsivo

### 5. **Assistente IA (ChatBot)**
- Interface de chat moderna com tema azul Infly
- Histórico de conversas (mock data)
- Sidebar com sessões anteriores
- Suporte a digitação em tempo real
- Pronto para integração com API Python de IA

---

## 🛠️ Tecnologias Utilizadas

### Frontend
| Tecnologia | Versão | Propósito |
|-----------|--------|----------|
| **React** | 19.1.1 | Framework UI |
| **TypeScript** | 4.9.5 | Tipagem estática |
| **React Router DOM** | 7.9.3 | Roteamento |
| **Tailwind CSS** | 3.4.17 | Estilização utilitária |
| **Radix UI** | ^1.x | Componentes acessíveis |
| **Recharts** | 3.2.1 | Gráficos |
| **Lucide React** | 0.544.0 | Ícones SVG |
| **React Hook Form** | 7.62.0 | Gerenciamento de formulários |
| **Sonner** | 2.0.7 | Toast notifications |
| **Axios** | 1.12.2 | HTTP client |

### Desenvolvimento
| Ferramenta | Propósito |
|-----------|----------|
| **React Scripts** | Build e dev server |
| **PostCSS** | Processamento de CSS |
| **Autoprefixer** | Compatibilidade de navegadores |
| **Testing Library** | Testes unitários |

---

## 📁 Estrutura do Projeto

```
ia/
├── public/
│   ├── images/
│   │   ├── full-fade-logo.png      # Logo Infly (usada no avatar)
│   │   └── white-logo.png          # Logo branca
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
│
├── src/
│   ├── pages/
│   │   ├── Login.tsx               # Tela de autenticação
│   │   ├── Home.tsx                # Dashboard inicial
│   │   ├── Chat.tsx                # Página principal do assistente IA
│   │   ├── Comercial.tsx           # Dashboard comercial
│   │   └── Financeiro.tsx          # Dashboard financeiro
│   │
│   ├── components/
│   │   ├── chat-area.tsx           # Área de exibição de mensagens
│   │   ├── chat-header.tsx         # Cabeçalho do chat
│   │   ├── chat-input.tsx          # Campo de entrada de mensagens
│   │   ├── chat-message.tsx        # Componente de mensagem individual
│   │   ├── chat-sidebar.tsx        # Barra lateral com histórico
│   │   ├── figma/
│   │   │   └── ImageWithFallback.tsx
│   │   └── ui/                     # Componentes reutilizáveis (Radix UI)
│   │       ├── button.tsx
│   │       ├── avatar.tsx
│   │       ├── card.tsx
│   │       ├── input.tsx
│   │       ├── scroll-area.tsx
│   │       ├── separator.tsx
│   │       └── ... (30+ componentes UI)
│   │
│   ├── auth/
│   │   ├── AuthContext.tsx         # Context API para autenticação
│   │   └── ProtectedRoute.tsx      # HOC para rotas protegidas
│   │
│   ├── App.tsx                     # Roteamento principal
│   ├── index.tsx                   # Entry point
│   ├── App.css
│   ├── Home.css
│   ├── Chat.css
│   ├── Comercial.css
│   ├── Financeiro.css
│   ├── login.css                   # Estilos do login e classes reutilizáveis
│   └── tw.css                      # Arquivo compilado do Tailwind
│
├── package.json                    # Dependências e scripts
├── tsconfig.json                   # Configuração TypeScript
├── tailwind.config.cjs             # Configuração Tailwind CSS
├── postcss.config.cjs              # Configuração PostCSS
└── README.md                       # Documentação padrão CRA
```

---

## 🚀 Instalação e Setup

### Pré-requisitos
- **Node.js** 16+ e **npm** 8+
- Navegador moderno (Chrome, Firefox, Safari, Edge)

### Passos de Instalação

1. **Clone o repositório:**
```bash
git clone https://github.com/gabrielkras1/ia.git
cd ia
```

2. **Instale as dependências:**
```bash
npm install
```

3. **Configure as variáveis de ambiente** (se necessário):
Crie um arquivo `.env` na raiz do projeto:
```env
REACT_APP_API_URL=http://localhost:8000
REACT_APP_CHAT_API=http://localhost:5000
```

---

## ▶️ Como Executar

### Desenvolvimento
```bash
# Inicia o servidor de desenvolvimento
npm start
```
O aplicativo abrirá em `http://localhost:3000` automaticamente.

### Build para Produção
```bash
# Cria uma build otimizada
npm run build
```
A pasta `build/` conterá os arquivos prontos para deploy.

### Compilar Tailwind (se necessário)
```bash
npm run dev:tw
```
Observa mudanças em CSS e compila para `src/tw.css`.

### Testes
```bash
npm test
```
Executa testes unitários com Jest.

---

## ⚙️ Configuração de Ambiente

### Tailwind CSS
- **Arquivo de config:** `tailwind.config.cjs`
- **Cores principais:**
  - Azul Infly: `#005EFF` (--primary)
  - Rosa: `#ff3366` (--secondary)
  - Fundo claro: `#f4f6fc` (--background)

### TypeScript
- **Target:** ES5 (compatibilidade com navegadores antigos)
- **JSX:** react-jsx
- **Strict Mode:** Habilitado

### PostCSS
Configurado para otimizar CSS com Autoprefixer.

---

## 🧩 Componentes Principais

### Chat Components (`src/components/`)

#### **ChatHeader**
```tsx
<ChatHeader onToggleSidebar={() => {}} />
```
- Exibe logo Infly como Avatar
- Botão de menu para mobile
- Gradiente azul com identidade visual

#### **ChatSidebar**
```tsx
<ChatSidebar />
```
- Lista histórico de conversas
- Botão "Nova Conversa"
- Configurações e histórico
- Gradiente azul com texto branco

#### **ChatArea**
```tsx
<ChatArea messages={messages} isLoading={isLoading} />
```
- Exibe mensagens de usuário e IA
- Suporta loading state com animação
- Fundo branco com bordas sutis

#### **ChatMessage**
```tsx
<ChatMessage message={{ id, content, sender, timestamp }} />
```
- Mensagem individual com avatar
- Distinção visual: IA (branca) vs Usuário (azul com logo)
- Timestamp e remetente

#### **ChatInput**
```tsx
<ChatInput onSendMessage={(msg) => {}} isLoading={false} />
```
- Campo de entrada com Enter para enviar
- Desabilita durante loading
- Validação de mensagem vazia

---

## 📄 Páginas

### **Login** (`src/pages/Login.tsx`)
- Autenticação com email/senha
- Formulário responsivo
- Context API para gerenciar estado
- Persistência de sessão

### **Home** (`src/pages/Home.tsx`)
- Dashboard inicial com KPIs
- Estatísticas financeiras, comerciais e educacionais
- Links para seções especializadas
- Botão rápido para ChatBot

### **Chat** (`src/pages/Chat.tsx`)
- Assistente IA conversacional
- Integra ChatHeader, ChatSidebar, ChatArea, ChatInput
- Mock data (pronto para API Python)
- Responsivo (sidebar colapsável em mobile)

### **Comercial** (`src/pages/Comercial.tsx`)
- Análise de conversão de leads
- Grid de gráficos responsivo
- Períodos configuráveis
- Relatórios exportáveis

### **Financeiro** (`src/pages/Financeiro.tsx`)
- Dashboard financeiro com gráficos
- Receita mensal, inadimplência, pagamentos
- Seletor de período
- Relatórios consolidados

---

## 🔐 Sistema de Autenticação

### **AuthContext** (`src/auth/AuthContext.tsx`)
Gerencia estado de autenticação globalmente:
```tsx
const { user, token, isAuthenticated, login, logout } = useAuth();
```

### **ProtectedRoute** (`src/auth/ProtectedRoute.tsx`)
HOC para rotas que requerem autenticação:
```tsx
<Route path="/admin" element={<ProtectedRoute><Admin /></ProtectedRoute>} />
```

### **Fluxo de Login**
1. Usuário preenche formulário com email/senha
2. `AuthContext.login()` chamada
3. Dados salvos em localStorage
4. Redireciona para `/home`
5. Em logout, limpa estado e localStorage

---

## 🎨 Styling e Design

### Paleta de Cores (Infly)
```css
--primary: #005EFF;      /* Azul principal */
--secondary: #ff3366;    /* Rosa/magenta */
--background: #f4f6fc;   /* Fundo claro */
--text: #1e1e2f;         /* Texto escuro */
--white: #fff;
--gray: #777;
--error: #e63946;
--success: #10b981;
--warning: #f59e0b;
```

### Classes CSS Customizadas (`src/login.css`)
- `.chat-header` — Cabeçalho do chat com gradiente
- `.chat-sidebar` — Sidebar com gradiente azul
- `.chat-gradient` — Fundo branco para área do chat
- `.chat-msg-ai` — Estilo de mensagem da IA (branca com borda sutil)
- `.chat-msg-user` — Estilo de mensagem do usuário (branca com borda azul)

### Tailwind CSS
- **Responsive:** Mobile-first com breakpoints `md:`, `lg:`, `xl:`
- **Utilities:** Classes como `flex`, `gap-3`, `p-4`, `bg-primary`, etc.
- **Custom Config:** Integração com cores Infly

---

## 📋 Scripts Disponíveis

| Script | Descrição |
|--------|-----------|
| `npm start` | Inicia servidor de desenvolvimento |
| `npm run build` | Cria build de produção |
| `npm test` | Executa testes |
| `npm run eject` | Ejetar configuração CRA (irreversível) |
| `npm run dev:tw` | Observar e compilar Tailwind CSS |

---

## 🔮 Próximos Passos

### Curto Prazo (v0.2)
- [ ] **Integração com API Python:** Conectar ChatBot à API IA real
- [ ] **Autenticação Real:** Implementar login com backend (JWT, OAuth)
- [ ] **Persistência de Mensagens:** Salvar histórico de chats em BD
- [ ] **Testes Unitários:** Cobertura com React Testing Library
- [ ] **Dark Mode:** Adicionar tema escuro

### Médio Prazo (v0.3-v0.5)
- [ ] **Exportação de Relatórios:** PDF, Excel
- [ ] **Notificações em Tempo Real:** WebSocket para atualizações
- [ ] **Integração de Calendário:** Agendamentos e lembretes
- [ ] **Multi-idioma:** i18n (português, inglês, espanhol)
- [ ] **Performance:** Code splitting, lazy loading

### Longo Prazo (v1.0)
- [ ] **PWA:** Suporte offline e instalação
- [ ] **Mobile App:** React Native ou Flutter
- [ ] **Analytics:** Rastreamento de comportamento de usuários
- [ ] **API GraphQL:** Alternativa ou complemento ao REST
- [ ] **SSO Empresarial:** Integração LDAP/Active Directory

---

## 📱 Responsividade

O projeto é **mobile-first** e suporta:
- 📱 **Mobile:** < 640px
- 📱 **Tablet:** 640px - 1024px
- 💻 **Desktop:** > 1024px

Componentes do chat (ChatSidebar) são colapsáveis em mobile com toggle button.

---

## 🐛 Troubleshooting

### Problema: "Cannot find module"
**Solução:** Execute `npm install` para garantir todas as dependências.

### Problema: Tailwind CSS não está sendo compilado
**Solução:** Execute `npm run dev:tw` em outro terminal.

### Problema: Porta 3000 já em uso
**Solução:** 
```bash
# Windows PowerShell
netstat -ano | findstr :3000
taskkill /PID <PID> /F
npm start
```

### Problema: localStorage não funciona em ambiente de testes
**Solução:** Use mock de localStorage ou localStorage.setItem polyfill.

---

## 📚 Recursos Adicionais

### Documentação Externa
- [React 19 Docs](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Radix UI Components](https://www.radix-ui.com/docs/primitives/overview/introduction)
- [React Router](https://reactrouter.com)
- [Recharts](https://recharts.org)

### Padrões de Código
- **Componentes:** Functional components com Hooks
- **Estado:** Context API (global), useState (local)
- **Formulários:** React Hook Form
- **Estilo:** Tailwind + CSS custom classes
- **Roteamento:** React Router v7

---

## 👨‍💼 Autor e Contribuições

**Desenvolvedor:** Vitor Santos  
**Repositório:** [github.com/gabrielkras1/ia](https://github.com/gabrielkras1/ia)  
**Licença:** Privada (Infly)

Para contribuir ou reportar bugs, entre em contato com o time de desenvolvimento.

---

## 📞 Suporte

- **Issues:** Abra uma issue no GitHub
- **Email:** Contate o desenvolvedor
- **Documentação:** Consulte `/src` e componentes individuais

---

**Versão atual:** 0.1.0  
**Última atualização:** Dezembro 2025  
**Status:** Em desenvolvimento ativo

