<div align="center">

# DrillTrack – Telemetria de Perfurações

**Monitoramento em tempo real de sondas de perfuração: temperatura, vibração, rotação e profundidade, com alertas por limite e registro de operações.**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-<TIPO_DA_LICENCA>-blue?style=for-the-badge)

</div>

---

## 📑 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Arquitetura](#-arquitetura)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Funcionalidades](#-funcionalidades)
- [Pré-requisitos e Instalação](#-pré-requisitos-e-instalação)
- [Uso e Exemplos](#-uso-e-exemplos)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Contribuição](#-contribuição)
- [Autores](#-autores)
- [Licença](#-licença)

---

## 📖 Sobre o Projeto

O **DrillTrack** é um projeto desenvolvido no SENAI a partir de um desafio proposto pela **GEOSOL**, empresa de perfuração. O sistema coleta dados de sensores das sondas, armazena o histórico e exibe tudo em um dashboard web, destacando leituras que ultrapassam os limites configurados. Também permite gerenciar usuários (operadores e controladores) e registrar as operações de cada sonda.

---

## 🏗️ Arquitetura

O sistema é dividido em dois serviços de backend com responsabilidades distintas:

- **serial-api (Python/FastAPI):** lê o JSON enviado pelo Arduino via porta serial, salva as leituras em CSV particionado por dia e expõe os dados e estatísticas ao frontend.
- **back_end (Java/Spring Boot):** API REST com persistência em MySQL para usuários, sondas e operações.

```text
┌───────────┐  Serial (JSON)  ┌──────────────────────┐   HTTP :8001    ┌──────────────┐
│  Arduino  │────────────────▶│ serial-api (FastAPI) │────────────────▶│              │
│ (sensores)│                 │ CSV em dados/AAAA-MM-DD                │   Frontend   │
└───────────┘                 └──────────────────────┘                │ React + Vite │
                                                                      │   :5173      │
                              ┌──────────────────────┐   HTTP :8080   │              │
                              │ back_end (Spring Boot)│◀──────────────▶│              │
                              └──────────┬───────────┘                └──────────────┘
                                         │ JDBC
                                         ▼
                                  ┌──────────────┐
                                  │   MySQL 8.4  │
                                  └──────────────┘
```

O Arduino deve enviar uma linha JSON por leitura com as chaves `id`, `temperatura`, `vibracao`, `rotacao` e `profundidade`. Linhas inválidas ou incompletas são descartadas.

---

## 🛠️ Tecnologias Utilizadas

- **Backend:** Java 21, Spring Boot 4.1.2 (Web MVC, Data JPA, Validation, Actuator), Flyway, Spring Security Crypto (BCrypt)
- **Banco de dados:** MySQL 8.4
- **API de telemetria:** Python, FastAPI, Uvicorn, PySerial, Pandas
- **Frontend:** React 19, Vite, Bootstrap, Recharts, Lucide React e React Icons
- **Infraestrutura:** Docker e Docker Compose (MySQL e backend)
- **Desenvolvimento:** `mock-api` com json-server

---

## ✨ Funcionalidades

- Login de usuários com senha criptografada (BCrypt)
- Cadastro e listagem de usuários, com cargos **Operador** e **Controlador** e ativação/inativação
- Cadastro e listagem de sondas, com alteração de status
- Registro de operações (usuário + sonda + status: Operando, Manutenção ou Desligado)
- Dashboard em tempo real com atualização periódica, estatísticas (atual, média, mediana e moda) e alertas por limite
- Tabela de **Dados Brutos** com filtros por máquina e período
- Armazenamento das leituras em CSV particionado por dia
- Migrações de banco versionadas com Flyway

---

## 🚀 Pré-requisitos e Instalação

### Pré-requisitos

- Git
- Docker e Docker Compose
- JDK 21 (apenas para rodar o backend fora do Docker)
- Node.js e npm
- Python 3 e pip
- Arduino conectado via USB (opcional, para leituras reais)

### 1. Clonar o repositório

```bash
git clone https://github.com/gok2001/telemetria-perfuracoes.git
cd telemetria-perfuracoes
```

### 2. Configurar o arquivo `.env` (raiz do projeto)

```env
DB_PASSWORD=<SUA_SENHA_AQUI>
MYSQL_ROOT_PASSWORD=<SUA_SENHA_ROOT_AQUI>
```

### 3. Subir o MySQL e o backend

```bash
docker compose up -d --build
```

O Compose publica o MySQL em `127.0.0.1:3307` e o backend em `127.0.0.1:8081`. As migrações do Flyway rodam automaticamente na inicialização.

### 4. Subir a serial-api

```bash
cd serial-api
pip install -r requirements.txt
python main.py
```

A API sobe em `http://localhost:8001`. Variáveis opcionais:

| Variável      | Padrão    | Descrição                  |
| ------------- | --------- | -------------------------- |
| `SERIAL_PORT` | `COM3`    | Porta serial do Arduino    |
| `BAUD_RATE`   | `115200`  | Taxa de transmissão        |
| `API_HOST`    | `0.0.0.0` | Host da API                |
| `API_PORT`    | `8001`    | Porta da API               |

### 5. Subir o frontend

```bash
cd front_end
npm install
npm run dev
```

O frontend usa estas variáveis (opcionais, com os padrões abaixo). Como o Compose expõe o backend em `8081`, ajuste `VITE_API_URL` se usar Docker:

```env
VITE_API_URL=http://localhost:8080/api
VITE_SERIAL_API_URL=http://localhost:8001
```

> O CORS do backend aceita apenas `http://localhost:5173` e `http://127.0.0.1:5173`.

### Alternativa: backend sem Docker

```bash
cd back_end
./mvnw spring-boot:run
```

Variáveis lidas pelo backend: `DB_URL`, `DB_USER` e `DB_PASSWORD`.

### API simulada (opcional, desenvolvimento)

```bash
cd mock-api
npm install
npm start   # json-server na porta 3001
```

---

## 💡 Uso e Exemplos

Acesse `http://localhost:5173`, faça login e navegue pelo menu lateral: Dashboard, Dados Brutos, Usuários, Cadastrar Usuário e Registro de Operações.

### Endpoints – back_end (Spring Boot)

| Método  | Rota                         | Descrição                       |
| ------- | ---------------------------- | ------------------------------- |
| `POST`  | `/api/usuarios`              | Cadastra usuário                |
| `GET`   | `/api/usuarios`              | Lista usuários                  |
| `PATCH` | `/api/usuarios/{id}/status`  | Altera status do usuário        |
| `POST`  | `/api/usuarios/login`        | Autentica com e-mail e senha    |
| `POST`  | `/api/sondas`                | Cadastra sonda                  |
| `GET`   | `/api/sondas`                | Lista sondas                    |
| `PATCH` | `/api/sondas/{id}/status`    | Altera status da sonda          |
| `POST`  | `/api/operacoes`             | Registra operação               |
| `GET`   | `/api/operacoes`             | Lista operações                 |
| `GET`   | `/api/operacoes/{id}`        | Busca operação por id           |
| `PATCH` | `/api/operacoes/{id}/status` | Altera status da operação       |

### Endpoints – serial-api (FastAPI)

| Método | Rota                | Descrição                                                         |
| ------ | ------------------- | ----------------------------------------------------------------- |
| `GET`  | `/api/telemetria`   | Últimas leituras e estatísticas (`limite`, `machine_id`)          |
| `GET`  | `/api/dashboard`    | Dados agrupados por máquina, com estatísticas e alertas           |
| `GET`  | `/api/dados-brutos` | Histórico completo (`limite`, `machine_id`, `data_inicio`, `data_fim`) |

A documentação interativa do FastAPI fica em `http://localhost:8001/docs`.

### Exemplos de requisição

```bash
# Cadastrar usuário
curl -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"<NOME>","email":"<EMAIL>","cpf":"<11_DIGITOS>","senha":"<MIN_8_CARACTERES>","cargo":"OPERADOR"}'

# Registrar operação
curl -X POST http://localhost:8080/api/operacoes \
  -H "Content-Type: application/json" \
  -d '{"usuarioId":1,"sondaId":1,"status":"OPERANDO"}'

# Dados do dashboard
curl "http://localhost:8001/api/dashboard?limite=20"
```

### Formato esperado do Arduino (linha serial)

```json
{"id": 1, "temperatura": 26.0, "vibracao": 1.34, "rotacao": 37.4, "profundidade": 0.0}
```

### Limites de alerta (serial-api)

| Medição       | Limite   |
| ------------- | -------- |
| Temperatura   | 40 °C    |
| Rotação       | 45 RPM   |
| Vibração      | 40 Hz    |
| Profundidade  | sem limite |

---

## 📂 Estrutura do Projeto

```text
telemetria-perfuracoes/
├── back_end/                 # API Spring Boot
│   ├── src/main/java/br/com/senai/telemetria/
│   │   ├── config/           # CORS
│   │   ├── controller/       # Usuário, Sonda, Operação
│   │   ├── dto/              # request e response
│   │   ├── entity/
│   │   ├── enums/
│   │   ├── exception/
│   │   ├── repository/
│   │   └── service/
│   ├── src/main/resources/db/migration/   # Migrações Flyway (V1, V2)
│   └── Dockerfile
├── front_end/                # React + Vite
│   └── src/
│       ├── components/       # Dashboard, DadosBrutos, Operacao, Usuarios...
│       ├── hooks/
│       ├── services/
│       ├── styles/
│       └── utils/
├── serial-api/               # FastAPI + leitura serial + CSV diário
│   └── dados/AAAA-MM-DD/dados_sonda.csv
├── mock-api/                 # json-server para desenvolvimento
├── compose.yaml              # MySQL + backend
└── README.md
```

---

## 🤝 Contribuição

Este é um projeto em grupo. Para contribuir:

1. Faça um fork do projeto
2. Crie uma branch: `git checkout -b feature/<NOME_DA_FEATURE>`
3. Faça o commit: `git commit -m "feat: <DESCRICAO>"`
4. Envie a branch: `git push origin feature/<NOME_DA_FEATURE>`
5. Abra um Pull Request

Evite alterar arquivos compartilhados (como `App.css`) sem alinhar com o grupo.

---

## 👤 Autores

- [@gok2001](https://github.com/gok2001)
- [@Davimazoti](https://github.com/Davimazoti)
- [@joaopaulo-arabia](https://github.com/joaopaulo-arabia)
- [@joaoguilhermean26-star](https://github.com/joaoguilhermean26-star)
- [@Dagnoni](https://github.com/Dagnoni)

---

## 📄 Licença

Este projeto está licenciado sob a licença **<TIPO_DA_LICENCA>**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.