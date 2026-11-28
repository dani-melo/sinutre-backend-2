
# SiNutre 2.0 — Backend

Backend do **SiNutre — Sistema de Ingestão de Macronutrientes**, desenvolvido como projeto acadêmico para acompanhamento alimentar e nutricional.

## Sobre o projeto

O SiNutre é uma aplicação web que permite aos usuários registrar alimentos e refeições, acompanhar o consumo diário de calorias e macronutrientes, definir metas nutricionais e consultar indicadores relacionados à alimentação.

A versão 2.0 amplia as funcionalidades da versão inicial, oferecendo maior controle sobre os registros alimentares, novos indicadores nutricionais, melhorias na autenticação e persistência dos dados em um banco PostgreSQL hospedado no Supabase.

## Tecnologias utilizadas

- Node.js
- TypeScript
- Express.js
- Prisma ORM
- PostgreSQL
- Supabase
- GitHub OAuth
- JSON Web Token (JWT)
- CORS
- Dotenv
- TSX
- Git e GitHub
- Railway (plataforma de deploy)

## Funcionalidades

### Autenticação e segurança

- Autenticação utilizando GitHub OAuth.
- Geração e validação de tokens JWT.
- Proteção das rotas privadas.
- Identificação do usuário autenticado.
- Controle de acesso aos registros de cada usuário.
- Gerenciamento de variáveis de ambiente.

### Gerenciamento de alimentos

- Cadastro de alimentos.
- Consulta e busca de alimentos.
- Busca sem distinção entre letras maiúsculas e minúsculas.
- Edição de alimentos.
- Exclusão de alimentos.
- Validação dos dados nutricionais.
- Bloqueio da exclusão de alimentos vinculados às refeições.

### Gerenciamento de refeições

- Cadastro de refeições.
- Associação de alimentos às refeições.
- Registro da quantidade consumida em gramas.
- Classificação das refeições por categoria.
- Consulta das refeições cadastradas.
- Edição de refeições.
- Exclusão de refeições.
- Cálculo dos valores nutricionais conforme as quantidades consumidas.

### Perfil e acompanhamento nutricional

- Gerenciamento dos dados do perfil.
- Registro de peso e altura.
- Definição e atualização da meta calórica diária.
- Disponibilização dos dados utilizados pelo frontend para cálculo do IMC.
- Disponibilização dos dados para acompanhamento do consumo calórico.
- Disponibilização dos registros para consulta do histórico alimentar.

## Arquitetura

O backend foi desenvolvido utilizando uma arquitetura organizada em rotas, controllers e middlewares, com separação das responsabilidades relacionadas à autenticação, ao processamento das requisições e ao acesso ao banco de dados.

O Prisma ORM é utilizado para modelagem das entidades, gerenciamento das migrations e comunicação com o PostgreSQL.

### Fluxo de comunicação

Frontend (React)
        |
        v
API REST (Express + TypeScript)
        |
        v
Autenticação e regras de negócio
        |
        v
Prisma ORM
        |
        v
PostgreSQL (Supabase)

## Banco de dados

Na versão inicial, o SiNutre utilizava SQLite como banco de dados local.

Na versão 2.0, foi realizada a migração para PostgreSQL, utilizando o Supabase como plataforma de hospedagem do banco de dados.

### Principais entidades

| Entidade | Responsabilidade |
|---|---|
| User | Armazenamento dos dados dos usuários |
| Food | Cadastro de alimentos e valores nutricionais |
| Meal | Registro das refeições |
| MealFood | Associação entre alimentos e refeições |
| WeightLog | Registro de peso e altura |
| HealthData | Informações de saúde e metas nutricionais |

O relacionamento entre alimentos e refeições permite registrar as quantidades consumidas e seus respectivos valores nutricionais.

## Segurança

O sistema utiliza GitHub OAuth para autenticação dos usuários e JWT para autorização das requisições protegidas.

As credenciais e informações sensíveis são armazenadas em variáveis de ambiente e não devem ser incluídas no repositório.

Também foi habilitado o Row Level Security (RLS) nas tabelas do Supabase como medida adicional de proteção.

O controle de acesso aos registros dos usuários é realizado pelo backend.

## Pré-requisitos

Antes de executar o projeto, é necessário possuir:

- Node.js e npm instalados.
- Git instalado.
- Uma conta no GitHub.
- Um GitHub OAuth App configurado.
- Um banco PostgreSQL disponível no Supabase.

## Instalação

Clone o repositório:

```bash
git clone https://github.com/dani-melo/sinutre-backend-2.git
```

Acesse o diretório:

```bash
cd sinutre-backend-2
```

Instale as dependências:

```bash
npm install
```

## Configuração do ambiente

Crie um arquivo `.env` utilizando o `.env.example` como referência.

No Windows, utilizando PowerShell:

```powershell
Copy-Item .env.example .env
```

No Linux ou macOS:

```bash
cp .env.example .env
```

Configure as seguintes variáveis:

| Variável | Descrição |
|---|---|
| DATABASE_URL | URL de conexão com o PostgreSQL do Supabase |
| PORT | Porta utilizada pelo servidor |
| GITHUB_CLIENT_ID | Identificador do GitHub OAuth App |
| GITHUB_CLIENT_SECRET | Chave secreta do GitHub OAuth App |
| GITHUB_CALLBACK_URL | URL de retorno da autenticação |
| JWT_SECRET | Chave utilizada na assinatura dos tokens JWT |
| FRONTEND_URL | Endereço do frontend |

Nunca compartilhe ou publique o arquivo `.env`.

## Configuração do Prisma

Gere o Prisma Client:

```bash
npx prisma generate
```

Aplique as migrations existentes ao banco de dados:

```bash
npx prisma migrate deploy
```

Para desenvolvimento de novas alterações na estrutura do banco:

```bash
npx prisma migrate dev
```

## Executando o projeto

### Ambiente de desenvolvimento

```bash
npm run dev
```

O servidor estará disponível, por padrão, em:

http://localhost:3333

### Compilação

```bash
npm run build
```

### Execução da versão compilada

```bash
npm start
```

## API REST

A API utiliza os métodos HTTP GET, POST, PUT e DELETE para disponibilizar operações relacionadas à autenticação, aos alimentos, às refeições e ao perfil do usuário.

As rotas protegidas utilizam o token JWT no cabeçalho Authorization:

```http
Authorization: Bearer <token>
```

As respostas são disponibilizadas em formato JSON, respeitando os códigos de status HTTP correspondentes às operações realizadas.

## Integração com o frontend

O backend disponibiliza os dados necessários para as funcionalidades do frontend, incluindo:

- Dashboard nutricional.
- Progresso da meta calórica diária.
- Distribuição dos macronutrientes.
- Histórico de refeições com filtros.
- Indicadores de IMC.
- Gráfico de consumo calórico semanal.
- Média de consumo calórico diário.
- Gerenciamento de alimentos e refeições.

Repositório do frontend:

https://github.com/dani-melo/sinutre-frontend-2

## Deploy

A infraestrutura prevista para publicação do SiNutre 2.0 é composta por:

| Componente | Plataforma |
|---|---|
| Backend | Railway |
| Banco de dados | Supabase |
| Frontend | Vercel |

No ambiente de produção, as variáveis de ambiente devem ser configuradas diretamente na plataforma de hospedagem.

As URLs de autenticação e redirecionamento devem corresponder aos endereços utilizados em produção.

As migrations do Prisma devem ser aplicadas ao banco de dados antes da disponibilização da aplicação.

## Testes e validações

Foram realizados testes funcionais manuais em ambiente local, contemplando:

- Autenticação e proteção das rotas.
- Cadastro, edição e exclusão de alimentos.
- Validação dos dados nutricionais.
- Cadastro, edição e exclusão de refeições.
- Cálculo de calorias e macronutrientes.
- Atualização da meta calórica diária.
- Histórico de refeições e filtros.
- Cálculo do IMC.
- Consumo calórico semanal.
- Integridade dos registros associados às refeições.
- Persistência dos dados.

Os testes em ambiente de produção serão realizados após a publicação da versão 2.0.

## Evolução do projeto

| Funcionalidade | Versão inicial | Versão 2.0 |
|---|---|---|
| Autenticação GitHub | Sim | Aprimorada |
| Cadastro de refeições | Sim | Aprimorado |
| Gerenciamento de alimentos | Limitado | Ampliado |
| Edição e exclusão de refeições | Não | Sim |
| Banco de dados | SQLite | PostgreSQL |
| Hospedagem do banco | Local | Supabase |
| Histórico com filtros | Não | Sim |
| Indicadores nutricionais | Básicos | Ampliados |
| Proteção da integridade dos alimentos | Limitada | Aprimorada |

## Limitações conhecidas

- Os testes realizados são manuais, sem uma suíte automatizada de testes.
- A atualização dos valores nutricionais de um alimento pode afetar os totais apresentados em refeições anteriores.
- Os dados antigos do SQLite não foram importados para o PostgreSQL.

## Melhorias futuras

- Implementação de testes automatizados.
- Documentação interativa da API.
- Preservação dos valores nutricionais históricos.
- Acompanhamento nutricional mensal.
- Ampliação dos relatórios nutricionais.

## Finalidade acadêmica

O SiNutre foi desenvolvido como projeto acadêmico, aplicando conhecimentos relacionados ao desenvolvimento web, construção de APIs REST, autenticação, banco de dados, integração de sistemas e publicação de aplicações.

O sistema possui finalidade educativa e de acompanhamento alimentar, não substituindo a orientação de profissionais de saúde.

---

**SiNutre 2.0 — Sistema de Ingestão de Macronutrientes**
