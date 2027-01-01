#  MozScape

### Descubra. Compre. Venda.

O **MozScape** é uma plataforma digital moçambicana concebida para conectar fotógrafos e pessoas interessadas em adquirir fotografias. O projecto pretende criar um espaço onde fotógrafos possam divulgar e comercializar os seus trabalhos, enquanto os clientes descobrem e adquirem fotografias de diferentes categorias e estilos.

A plataforma procura valorizar o talento dos fotógrafos moçambicanos, facilitar o acesso à fotografia profissional e criar novas oportunidades de rendimento através do comércio digital de conteúdo fotográfico.

---

## Objectivos do Projecto

- Criar um marketplace digital de fotografias.
- Promover e valorizar o trabalho dos fotógrafos moçambicanos.
- Facilitar a comercialização de fotografias através da Internet.
- Permitir que fotógrafos tenham uma fonte adicional de rendimento.
- Disponibilizar aos clientes um ambiente simples e seguro para descobrir e adquirir fotografias.
- Implementar um sistema de pagamentos que permita direccionar os rendimentos aos respectivos proprietários das fotografias.

---

## Funcionalidades

### Gestão de Utilizadores
- Registo e autenticação de utilizadores.
- Gestão de perfis pessoais.
- Diferenciação entre clientes e fotógrafos.

###  Gestão de Fotografias
- Publicação e carregamento de fotografias.
- Edição e remoção de publicações.
- Organização por categorias.
- Visualização de fotografias.
- Pesquisa e filtragem de conteúdo.

### Marketplace
- Exploração do catálogo de fotografias.
- Visualização de detalhes e preços.
- Aquisição de fotografias.
- Histórico de compras.

### Sistema de Pagamentos
- Integração com serviços externos de pagamento.
- Processamento de transacções.
- Associação dos pagamentos às fotografias adquiridas.
- Gestão dos rendimentos dos fotógrafos.

###  Segurança
- Autenticação e autorização.
- Protecção dos recursos da plataforma.
- Controlo de acesso às fotografias adquiridas.
- Validação das operações de pagamento.

---

##  Tecnologias

| Tecnologia | Finalidade |
|---|---|
| Laravel | Desenvolvimento do Backend e API |
| React | Desenvolvimento da interface Web |
| MySQL | Gestão da base de dados |
| Git | Controlo de versões |
| GitHub | Colaboração e gestão do código |
| API de pagamentos | Processamento de pagamentos |

---

##  Arquitectura do Projecto

O MozScape adopta uma arquitectura separada entre Backend e Frontend.

```text
                 MOZSCAPE
                    |
          +---------+---------+
          |                   |
       FRONTEND             BACKEND
          |                   |
        React              Laravel
          |                   |
          +------ REST API ---+
                    |
                  MySQL
                    |
             Serviços externos
                    |
              API de Pagamentos
```

O Backend será responsável pelas regras de negócio, autenticação, gestão dos dados, processamento das operações e comunicação com os serviços externos.

O Frontend será responsável pela interface e experiência dos utilizadores.

---

## Estrutura dos Repositórios

O projecto será organizado em dois repositórios principais:

```text
MozScape/
│
├── backend/
│   ├── app/
│   ├── database/
│   ├── routes/
│   ├── tests/
│   └── ...
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── services/
    │   ├── hooks/
    │   └── ...
    └── ...
```

---

## Organização da Equipa

A equipa de desenvolvimento está organizada em três áreas:

| Área | Número de membros | Responsabilidade |
|---|---:|---|
| Backend | 3 | API, lógica de negócio e base de dados |
| Frontend | 4 | Interface e integração com a API |
| Testers | 2 | Testes, identificação e documentação de erros |

### Fluxo de Desenvolvimento

O projecto utiliza Git e GitHub para colaboração e controlo de versões.

**Branches principais:**

- `main` — versão estável do projecto.
- `develop` — integração das funcionalidades em desenvolvimento.
- `feature/*` — desenvolvimento de funcionalidades específicas.
- `fix/*` — correcção de erros.

**Fluxo de trabalho:**

1. Cada programador recebe uma tarefa.
2. Cria uma branch a partir de `develop`.
3. Implementa a funcionalidade atribuída.
4. Realiza commits com mensagens descritivas.
5. Abre um Pull Request para `develop`.
6. A equipa analisa e aprova as alterações.
7. Após os testes e validação, as funcionalidades são integradas.

---

## Instalação e Execução Local

Esta secção apresenta os procedimentos necessários para configurar e executar o MozScape num ambiente de desenvolvimento local.

###  Pré-requisitos

Antes de iniciar, certifica-te de que tens instalado:

- PHP 8.3 ou superior.
- Composer.
- Node.js e npm.
- MySQL 8.0 ou superior.
- Git.
- Um editor de código (recomendado: Visual Studio Code).

### 1. Clonar os Repositórios

Clona os repositórios do Backend e Frontend:

```bash
git clone <URL_DO_REPOSITORIO_BACKEND>
git clone <URL_DO_REPOSITORIO_FRONTEND>
```

### 2. Configuração do Backend (Laravel)

Entra na pasta do Backend:

```bash
cd mozscape-backend
```

Instala as dependências:

```bash
composer install
```

Cria o ficheiro de configuração:

```bash
cp .env.example .env
```

Gera a chave da aplicação:

```bash
php artisan key:generate
```

### 3. Configuração da Base de Dados

Cria uma base de dados MySQL:

```sql
CREATE DATABASE mozscape;
```

Abre o ficheiro `.env` e configura as credenciais:

```env
APP_NAME=MozScape
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=mozscape
DB_USERNAME=root
DB_PASSWORD=
```

Ajusta as credenciais de acordo com a tua instalação do MySQL.

Executa as migrações:

```bash
php artisan migrate
```

Inicia o servidor Laravel:

```bash
php artisan serve
```

O Backend estará disponível em `http://localhost:8000`.

### 4. Configuração do Frontend (React)

Abre outro terminal e entra na pasta do Frontend:

```bash
cd mozscape-frontend
```

Instala as dependências:

```bash
npm install
```

Cria o ficheiro `.env` na raiz do Frontend:

```env
VITE_API_URL=http://localhost:8000/api
```

Inicia o servidor de desenvolvimento:

```bash
npm run dev
```

O Frontend estará disponível em `http://localhost:5173`.

### 5. Comunicação entre Frontend e Backend

O Frontend comunica com o Backend através de uma API REST.

Exemplo de configuração com Axios:

```javascript
import axios from "axios";

const api = axios.create({
    baseURL: import.meta.env.VITE_API_URL,
    headers: {
        "Content-Type": "application/json",
        "Accept": "application/json"
    }
});

export default api;
```

### 6. Verificação da Instalação

Depois de concluir os procedimentos:

1. Confirma que o MySQL está em execução.
2. Confirma que o servidor Laravel está activo.
3. Confirma que o servidor React está activo.
4. Abre `http://localhost:5173` no navegador.
5. Verifica se o Frontend consegue comunicar com a API.

###  Notas Importantes

- Nunca partilhes o ficheiro `.env` no GitHub.
- O ficheiro `.env.example` deve estar actualizado, sem credenciais privadas.
- Antes de executar migrações, confirma se estás a utilizar a base de dados correcta.
- Todas as alterações ao código devem respeitar o fluxo de branches definido pela equipa.
- Cada programador deve manter o seu ambiente local actualizado com a branch `develop`.

---

##  Visão do Projecto

O MozScape pretende evoluir para uma plataforma de referência na comercialização de fotografias em Moçambique, oferecendo aos fotógrafos ferramentas para divulgar e rentabilizar os seus trabalhos e aos clientes uma experiência acessível de descoberta e aquisição de conteúdo fotográfico.

Mais do que uma plataforma de venda de fotografias, o MozScape pretende contribuir para o desenvolvimento do mercado fotográfico digital moçambicano.

---

##  Estado do Projecto

**Estado actual:** Em desenvolvimento.

As funcionalidades e componentes da plataforma serão implementados progressivamente.

---

##  Licença

A licença do projecto será definida pela equipa responsável pelo desenvolvimento.

---

**MozScape — Descubra. Compre. Venda.**

*Uma nova perspectiva sobre a fotografia em Moçambique.*
