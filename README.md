# 🎓 Sistema de Gestão Escolar para Guiné-Bissau

![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-blue)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)
![Express](https://img.shields.io/badge/express-4.18-blue)

## 📋 Visão Geral

Sistema SaaS de gestão escolar desenvolvido especificamente para o contexto educacional da Guiné-Bissau, oferecendo soluções completas para:

- **Gestão Pedagógica**: Controle de alunos, notas e frequência
- **Gestão Administrativa**: Matrículas, documentos e históricos
- **Gestão Financeira**: Registro manual de mensalidades e pagamentos

### 🇬🇼 Contexto da Guiné-Bissau

- **Ano Letivo**: Setembro a Julho
- **Estrutura Educacional**:
  - Ensino Básico (1ª a 6ª classe)
  - Ensino Secundário (7ª a 12ª classe)
- **Sistema de Avaliação**: Escala de 0-20 pontos
- **Períodos**: 3 trimestres por ano letivo
- **Idioma**: Português (com suporte futuro para Crioulo)

---

## 🚀 Stack Tecnológica

- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Linguagem**: JavaScript (ES6+)
- **ORM**: Prisma
- **Banco de Dados**: PostgreSQL 15
- **Validação**: Zod
- **Autenticação**: JWT + bcrypt
- **Upload**: Multer
- **Multi-tenancy**: Soft (isolamento por school_id)
- **Containerização**: Docker & Docker Compose

---

## 📁 Estrutura do Projeto

```
school-management-api/
├── prisma/
│   ├── schema.prisma          # Schema do banco de dados
│   ├── migrations/            # Migrations do Prisma
│   └── seed.js                # Dados iniciais
│
├── src/
│   ├── config/
│   │   ├── database.js        # Configuração Prisma Client
│   │   ├── env.js             # Variáveis de ambiente
│   │   └── jwt.js             # Configuração JWT
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── school.controller.js
│   │   ├── user.controller.js
│   │   ├── student.controller.js
│   │   ├── class.controller.js
│   │   ├── teacher.controller.js
│   │   ├── enrollment.controller.js
│   │   ├── attendance.controller.js
│   │   ├── grade.controller.js
│   │   ├── payment.controller.js
│   │   └── report.controller.js
│   │
│   ├── middlewares/
│   │   ├── auth.middleware.js      # Autenticação JWT
│   │   ├── tenant.middleware.js    # Isolamento multi-tenant
│   │   ├── permission.middleware.js # Controle de permissões RBAC
│   │   ├── validation.middleware.js # Validação com Zod
│   │   ├── upload.middleware.js    # Upload de arquivos
│   │   └── error.middleware.js     # Tratamento de erros
│   │
│   ├── repositories/
│   │   ├── school.repository.js
│   │   ├── user.repository.js
│   │   ├── student.repository.js
│   │   ├── class.repository.js
│   │   ├── teacher.repository.js
│   │   ├── enrollment.repository.js
│   │   ├── attendance.repository.js
│   │   ├── grade.repository.js
│   │   └── payment.repository.js
│   │
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── school.service.js
│   │   ├── user.service.js
│   │   ├── student.service.js
│   │   ├── class.service.js
│   │   ├── teacher.service.js
│   │   ├── enrollment.service.js
│   │   ├── attendance.service.js
│   │   ├── grade.service.js
│   │   ├── payment.service.js
│   │   └── report.service.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── school.routes.js
│   │   ├── user.routes.js
│   │   ├── student.routes.js
│   │   ├── class.routes.js
│   │   ├── teacher.routes.js
│   │   ├── enrollment.routes.js
│   │   ├── attendance.routes.js
│   │   ├── grade.routes.js
│   │   ├── payment.routes.js
│   │   ├── report.routes.js
│   │   └── index.js
│   │
│   ├── schemas/
│   │   ├── auth.schema.js
│   │   ├── school.schema.js
│   │   ├── user.schema.js
│   │   ├── student.schema.js
│   │   ├── class.schema.js
│   │   ├── enrollment.schema.js
│   │   ├── attendance.schema.js
│   │   ├── grade.schema.js
│   │   └── payment.schema.js
│   │
│   ├── utils/
│   │   ├── prisma.js          # Prisma Client singleton
│   │   ├── jwt.js             # Helpers JWT
│   │   ├── bcrypt.js          # Helpers bcrypt
│   │   ├── errors.js          # Classes de erro personalizadas
│   │   ├── validators.js      # Validadores customizados
│   │   └── helpers.js         # Funções auxiliares
│   │
│   └── index.js               # Entry point da aplicação
│
├── uploads/                   # Arquivos enviados
│   ├── students/              # Fotos dos alunos
│   └── documents/             # Documentos
│
├── tests/                     # Testes (futuro)
│   ├── unit/
│   └── integration/
│
├── .env                       # Variáveis de ambiente
├── .env.example              # Exemplo de variáveis
├── .gitignore
├── docker-compose.yml
├── Dockerfile
├── package.json
├── package-lock.json
└── README.md
```

---

## 👥 Tipos de Usuários

### 1. SUPER_ADMIN (Administrador da Plataforma)

- Gerencia múltiplas escolas
- Cria e configura escolas no sistema
- Acesso irrestrito a todas funcionalidades
- **Não pertence a nenhuma escola específica**

### 2. DIRETOR (Diretor da Escola)

- Direção geral da escola
- Acesso total aos dados da sua escola
- Aprova matrículas e transferências
- Gerencia equipe e professores
- Visualiza relatórios gerenciais

### 3. PRESIDENTE_CONSELHO_TECNICO

- Coordenação pedagógica
- Supervisiona professores e disciplinas
- Aprova planos de aula e avaliações
- Acesso a relatórios pedagógicos
- Gerencia turmas e distribuição de professores

### 4. SECRETARIO (Secretário Escolar)

- Gestão administrativa diária
- Matrículas de alunos
- Emissão de documentos
- Registro de pagamentos
- Manutenção de históricos escolares

### 5. PROFESSOR

- Lança notas e frequência
- Visualiza alunos das suas turmas
- Gera relatórios de desempenho
- **Acesso restrito às suas turmas/disciplinas**

### 6. ALUNO

- Visualiza próprias notas
- Consulta frequência
- Acessa horários
- Visualiza boletim
- **Acesso exclusivo aos próprios dados**

### 7. ENCARREGADO_EDUCACAO (Fase 2)

- Visualiza dados dos educandos
- Recebe notificações
- Comunica com a escola

---

## 🔐 Sistema de Permissões (RBAC)

| Funcionalidade    | SUPER_ADMIN | DIRETOR | PRES_CONSELHO | SECRETARIO | PROFESSOR | ALUNO  |
| ----------------- | :---------: | :-----: | :-----------: | :--------: | :-------: | :----: |
| **ESCOLAS**       |
| Criar escola      |     ✅      |   ❌    |      ❌       |     ❌     |    ❌     |   ❌   |
| Editar escola     |     ✅      |   ✅    |      ❌       |     ❌     |    ❌     |   ❌   |
| Listar escolas    |     ✅      |   ❌    |      ❌       |     ❌     |    ❌     |   ❌   |
| **USUÁRIOS**      |
| Criar usuário     |     ✅      |   ✅    |      ✅       |     ❌     |    ❌     |   ❌   |
| Editar usuário    |     ✅      |   ✅    |      ✅       |     ❌     |    ❌     |   ❌   |
| Listar usuários   |     ✅      |   ✅    |      ✅       |     ✅     |    ❌     |   ❌   |
| **ALUNOS**        |
| Criar aluno       |     ✅      |   ✅    |      ❌       |     ✅     |    ❌     |   ❌   |
| Editar aluno      |     ✅      |   ✅    |      ❌       |     ✅     |    ❌     |   ❌   |
| Listar alunos     |     ✅      |   ✅    |      ✅       |     ✅     |   ✅\*    |   ❌   |
| Ver detalhes      |     ✅      |   ✅    |      ✅       |     ✅     |   ✅\*    | ✅\*\* |
| **TURMAS**        |
| Criar turma       |     ✅      |   ✅    |      ✅       |     ❌     |    ❌     |   ❌   |
| Editar turma      |     ✅      |   ✅    |      ✅       |     ❌     |    ❌     |   ❌   |
| Listar turmas     |     ✅      |   ✅    |      ✅       |     ✅     |   ✅\*    | ✅\*\* |
| **FREQUÊNCIA**    |
| Lançar frequência |     ✅      |   ✅    |      ✅       |     ✅     |   ✅\*    |   ❌   |
| Ver frequência    |     ✅      |   ✅    |      ✅       |     ✅     |   ✅\*    | ✅\*\* |
| **NOTAS**         |
| Lançar notas      |     ✅      |   ✅    |      ✅       |     ❌     |   ✅\*    |   ❌   |
| Ver notas         |     ✅      |   ✅    |      ✅       |     ✅     |   ✅\*    | ✅\*\* |
| **PAGAMENTOS**    |
| Registrar         |     ✅      |   ✅    |      ❌       |     ✅     |    ❌     |   ❌   |
| Ver pagamentos    |     ✅      |   ✅    |      ❌       |     ✅     |    ❌     | ✅\*\* |
| **RELATÓRIOS**    |
| Gerenciais        |     ✅      |   ✅    |      ✅       |     ✅     |    ❌     |   ❌   |
| Pedagógicos       |     ✅      |   ✅    |      ✅       |     ✅     |   ✅\*    |   ❌   |
| Boletim           |     ✅      |   ✅    |      ✅       |     ✅     |    ✅     | ✅\*\* |

**Legenda:**

- ✅ = Acesso total
- ✅\* = Acesso limitado às suas turmas/disciplinas
- ✅\*\* = Acesso apenas aos próprios dados
- ❌ = Sem acesso

---

## 🛠️ Instalação e Configuração

### Pré-requisitos

- Node.js 18+ instalado
- Docker e Docker Compose
- Git

### 1. Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/school-management-api.git
cd school-management-api
```

### 2. Instalar Dependências

```bash
npm install
```

### 3. Configurar Variáveis de Ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env`:

```env
# Database
DATABASE_URL="postgresql://school_user:school_pass@localhost:5432/school_management?schema=public"

# JWT
JWT_SECRET="seu-super-secret-key-aqui-muito-seguro-e-aleatorio"
JWT_EXPIRES_IN="7d"

# Server
PORT=3000
NODE_ENV="development"

# Upload
MAX_FILE_SIZE=5242880  # 5MB em bytes
UPLOAD_DIR="./uploads"

# Email (configurar quando implementar)
# SMTP_HOST=
# SMTP_PORT=
# SMTP_USER=
# SMTP_PASS=
```

### 4. Iniciar o Banco de Dados

```bash
# Subir PostgreSQL com Docker
docker-compose up -d postgres

# Aguardar o banco inicializar (cerca de 10 segundos)
```

### 5. Executar Migrations

```bash
# Gerar Prisma Client
npx prisma generate

# Rodar migrations
npx prisma migrate dev --name init
```

### 6. Popular Banco com Dados Iniciais (Opcional)

```bash
npm run seed
```

### 7. Iniciar a Aplicação

```bash
# Modo desenvolvimento
npm run dev

# Modo produção
npm start
```

A API estará rodando em `http://localhost:3000`

---

## 🐳 Docker

### Subir toda a aplicação com Docker

```bash
# Subir todos os serviços
docker-compose up -d

# Ver logs
docker-compose logs -f

# Parar serviços
docker-compose down

# Parar e remover volumes (CUIDADO: apaga dados)
docker-compose down -v
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: school_db
    restart: always
    environment:
      POSTGRES_USER: school_user
      POSTGRES_PASSWORD: school_pass
      POSTGRES_DB: school_management
    ports:
      - '5432:5432'
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - school_network
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U school_user']
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build: .
    container_name: school_api
    restart: always
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DATABASE_URL: postgresql://school_user:school_pass@postgres:5432/school_management?schema=public
      JWT_SECRET: ${JWT_SECRET}
      PORT: 3000
      NODE_ENV: production
    ports:
      - '3000:3000'
    volumes:
      - ./uploads:/app/uploads
    networks:
      - school_network

volumes:
  postgres_data:

networks:
  school_network:
    driver: bridge
```

---

## 📝 Scripts NPM

```json
{
  "scripts": {
    "dev": "nodemon src/index.js",
    "start": "node src/index.js",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev",
    "prisma:migrate:prod": "prisma migrate deploy",
    "prisma:studio": "prisma studio",
    "prisma:seed": "node prisma/seed.js",
    "seed": "npm run prisma:seed",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

---

## 🎯 Escopo do MVP

### ✅ Fase 1 - Core (Semanas 1-2)

#### Autenticação & Multi-tenancy

- [x] Login/Logout com JWT
- [ ] Recuperação de senha via email
- [x] Middleware de isolamento por escola
- [x] Sistema de permissões RBAC

#### Gestão de Escolas

- [ ] CRUD de escolas (SUPER_ADMIN)
- [ ] Ativação/desativação
- [ ] Configurações básicas

#### Gestão de Usuários

- [ ] CRUD de usuários
- [ ] Atribuição de roles
- [ ] Primeiro acesso com mudança de senha
- [ ] Ativação/desativação de contas

#### Estrutura Académica

- [ ] CRUD de Anos Letivos
- [ ] CRUD de Disciplinas
- [ ] CRUD de Turmas/Classes
- [ ] Vinculação Professor → Disciplina → Turma

### ✅ Fase 2 - Gestão de Alunos (Semanas 3-4)

- [ ] Cadastro completo de alunos
- [ ] Geração automática de código
- [ ] Upload de fotos
- [ ] Dados do encarregado
- [ ] Sistema de matrículas
- [ ] Upload de documentos
- [ ] Histórico escolar

### ✅ Fase 3 - Gestão Pedagógica (Semanas 5-6)

#### Frequência

- [ ] Registro diário individual
- [ ] Registro em lote por turma
- [ ] Justificativas de faltas
- [ ] Relatórios de frequência
- [ ] Alertas de faltas excessivas

#### Avaliações e Notas

- [ ] Registro de notas por trimestre
- [ ] Lançamento individual e em lote
- [ ] Tipos: Prova, Trabalho, Exame, Participação
- [ ] Cálculo automático de médias
- [ ] Boletim escolar

### ✅ Fase 4 - Gestão Financeira (Semanas 7-8)

- [ ] Cadastro de valores de mensalidade
- [ ] Registro manual de pagamentos
- [ ] Histórico de pagamentos
- [ ] Relatório de inadimplência
- [ ] Taxas diversas (matrícula, exame)

### ✅ Fase 5 - Portal do Aluno (Semanas 9-10)

- [ ] Login de aluno
- [ ] Visualização de boletim
- [ ] Visualização de frequência
- [ ] Visualização de mensalidades
- [ ] Horário de aulas

### ✅ Fase 6 - Testes e Deploy (Semanas 11-12)

- [ ] Testes de integração
- [ ] Correção de bugs
- [ ] Otimização de queries
- [ ] Documentação da API
- [ ] Deploy em produção

---

## 🗄️ Modelagem do Banco de Dados

### Entidades Principais

```
School (Escolas)
├── User (Usuários)
│   ├── Teacher (Professores)
│   └── Student (Alunos - opcional)
│
├── AcademicYear (Anos Letivos)
│   └── Class (Turmas)
│       ├── ClassSubject (Disciplinas da Turma)
│       │   └── Grade (Notas)
│       ├── Enrollment (Matrículas)
│       └── Attendance (Frequência)
│
├── Subject (Disciplinas)
├── Student (Alunos)
│   ├── Document (Documentos)
│   └── Payment (Pagamentos)
└── Payment (Pagamentos)
```

### Diagrama ER Simplificado

```
┌─────────────┐
│   School    │
└──────┬──────┘
       │
       ├─────────────┬─────────────┬─────────────┐
       │             │             │             │
┌──────▼──────┐ ┌───▼────────┐ ┌──▼──────┐ ┌───▼────────┐
│    User     │ │  Student   │ │ Subject │ │AcademicYear│
└──────┬──────┘ └─────┬──────┘ └────┬────┘ └─────┬──────┘
       │              │              │            │
┌──────▼──────┐ ┌─────▼──────┐      │      ┌─────▼──────┐
│   Teacher   │ │ Enrollment │      │      │   Class    │
└─────────────┘ └────────────┘      │      └─────┬──────┘
                                     │            │
                              ┌──────▼────────────▼──────┐
                              │    ClassSubject          │
                              └──────┬────────────┬──────┘
                                     │            │
                              ┌──────▼──────┐ ┌───▼────────┐
                              │    Grade    │ │ Attendance │
                              └─────────────┘ └────────────┘
```

---

## 🔌 Rotas da API

### Autenticação

```javascript
POST   /api/auth/login              # Login
POST   /api/auth/logout             # Logout
POST   /api/auth/refresh            # Refresh token
POST   /api/auth/forgot-password    # Recuperar senha
POST   /api/auth/reset-password     # Resetar senha
PUT    /api/auth/change-password    # Alterar senha
```

### Escolas

```javascript
POST   /api/schools                 # Criar escola (SUPER_ADMIN)
GET    /api/schools                 # Listar escolas (SUPER_ADMIN)
GET    /api/schools/:id             # Buscar escola
PUT    /api/schools/:id             # Atualizar escola
DELETE /api/schools/:id             # Deletar escola
PATCH  /api/schools/:id/activate    # Ativar/desativar
```

### Usuários

```javascript
POST   /api/users                   # Criar usuário
GET    /api/users                   # Listar usuários
GET    /api/users/:id               # Buscar usuário
PUT    /api/users/:id               # Atualizar usuário
DELETE /api/users/:id               # Deletar usuário
PATCH  /api/users/:id/activate      # Ativar/desativar
```

### Alunos

```javascript
POST   /api/students                # Criar aluno
GET    /api/students                # Listar alunos
GET    /api/students/:id            # Buscar aluno
PUT    /api/students/:id            # Atualizar aluno
DELETE /api/students/:id            # Deletar aluno
POST   /api/students/:id/photo      # Upload foto
GET    /api/students/:id/history    # Histórico escolar
```

### Turmas

```javascript
POST   /api/classes                 # Criar turma
GET    /api/classes                 # Listar turmas
GET    /api/classes/:id             # Buscar turma
PUT    /api/classes/:id             # Atualizar turma
DELETE /api/classes/:id             # Deletar turma
GET    /api/classes/:id/students    # Alunos da turma
```

### Frequência

```javascript
POST   /api/attendances             # Registrar frequência
POST   /api/attendances/bulk        # Registrar em lote
GET    /api/attendances             # Listar frequências
GET    /api/attendances/:id         # Buscar frequência
PUT    /api/attendances/:id         # Atualizar frequência
DELETE /api/attendances/:id         # Deletar frequência
```

### Notas

```javascript
POST   /api/grades                  # Registrar nota
POST   /api/grades/bulk             # Registrar em lote
GET    /api/grades                  # Listar notas
GET    /api/grades/:id              # Buscar nota
PUT    /api/grades/:id              # Atualizar nota
DELETE /api/grades/:id              # Deletar nota
```

### Matrículas

```javascript
POST   /api/enrollments             # Criar matrícula
GET    /api/enrollments             # Listar matrículas
GET    /api/enrollments/:id         # Buscar matrícula
PUT    /api/enrollments/:id         # Atualizar matrícula
DELETE /api/enrollments/:id         # Cancelar matrícula
```

### Pagamentos

```javascript
POST   /api/payments                # Registrar pagamento
GET    /api/payments                # Listar pagamentos
GET    /api/payments/:id            # Buscar pagamento
PUT    /api/payments/:id            # Atualizar pagamento
DELETE /api/payments/:id            # Deletar pagamento
GET    /api/payments/student/:id    # Pagamentos do aluno
```

### Relatórios

```javascript
GET    /api/reports/school          # Relatório da escola
GET    /api/reports/class/:id       # Relatório da turma
GET    /api/reports/student/:id     # Boletim do aluno
GET    /api/reports/attendance      # Relatório de frequência
GET    /api/reports/grades          # Relatório de notas
GET    /api/reports/financial       # Relatório financeiro
```

---

## 🧪 Testes

```bash
# Executar todos os testes
npm test

# Executar em modo watch
npm run test:watch

# Gerar coverage
npm run test:coverage
```

---

## 📊 Monitoramento e Logs

### Health Check

```bash
GET /api/health
```

Resposta:

```json
{
  "status": "ok",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "uptime": 3600,
  "database": "connected"
}
```

---

## 🔒 Segurança

### Implementações de Segurança

- ✅ Autenticação JWT
- ✅ Senha hash com bcrypt (salt rounds: 10)
- ✅ Middleware de isolamento multi-tenant
- ✅ RBAC (Role-Based Access Control)
- ✅ Validação de inputs com Zod
- ✅ Rate limiting (futuro)
- ✅ CORS configurado
- ✅ Helmet para headers de segurança (futuro)
- ✅ Sanitização de dados

### Boas Práticas

- Nunca commitar `.env`
- Usar HTTPS em produção
- Backup regular do banco de dados
- Logs de auditoria para ações críticas
- Limitar tamanho de uploads

---

## 🚀 Deploy

### Preparação para Produção

1. **Configurar variáveis de ambiente de produção**
2. **Executar migrations em produção**

```bash
npm run prisma:migrate:prod
```

3. **Build da aplicação (se necessário)**
4. **Configurar reverse proxy (Nginx)**
5. **Configurar SSL/TLS**
6. **Configurar PM2 ou similar**

### Exemplo PM2

```bash
# Instalar PM2
npm install -g pm2

# Iniciar aplicação
pm2 start src/index.js --name school-api

# Ver logs
pm2 logs school-api

# Restart
pm2 restart school-api

# Parar
pm2 stop school-api
```

---

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👨‍💻 Autor

**Mamadu Sama**

- GitHub: [@mamadusamadev](https://github.com/mamadusamadev)
- LinkedIn: [Mamadu Sama](https://linkedin.com/in/seu-perfil)
- Email: mamadusama19@example.com

---

## 🙏 Agradecimentos

- Comunidade educacional da Guiné-Bissau
- Ministério da Educação de Guiné-Bissau
- Todos os contribuidores do projeto

---

## 📞 Suporte

Para suporte, envie um email para suporte@mastecdev.com ou abra uma issue no GitHub.

---

## 🗺️ Roadmap

### Versão 1.0 (MVP)

- [x] Sistema de autenticação
- [ ] Gestão de escolas
- [ ] Gestão de usuários
- [ ] Gestão de alunos
- [ ] Frequência e notas
- [ ] Pagamentos básicos

### Versão 1.1

- [ ] Portal do aluno mobile
- [ ] Notificações por SMS
- [ ] Exportação de relatórios PDF
- [ ] Dashboard com gráficos

### Versão 2.0

- [ ] Portal do encarregado
- [ ] Comunicação escola-encarregado
- [ ] Sistema de mensagens
- [ ] App mobile nativo
- [ ] Integração com sistemas de pagamento
- [ ] Suporte a idioma Crioulo

---

**Desenvolvido com ❤️ para a educação na Guiné-Bissau 🇬🇼**
