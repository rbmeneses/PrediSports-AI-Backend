
# PrediSports AI Backend

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python&logoColor=yellow)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-05998b?logo=fastapi)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?logo=scikit-learn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?logo=TensorFlow&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405e?logo=sqlite&logoColor=white)

Este repositório contém o backend da plataforma **PrediSports AI**, um sistema robusto para análise de apostas esportivas que utiliza inteligência artificial para identificar oportunidades de valor (EV+). A API é construída com FastAPI e integra múltiplos provedores de dados, um pipeline de Machine Learning e um sistema de alertas em tempo real.

## 📜 Visão Geral

O sistema opera de forma autônoma para coletar, processar e analisar dados de partidas esportivas. O núcleo da aplicação é um modelo de Machine Learning do tipo *Stacked Ensemble*, que combina as predições de múltiplos algoritmos (XGBoost, LightGBM e uma Rede Neural Keras) para gerar probabilidades mais precisas do que as oferecidas pelo mercado.

## ✨ Funcionalidades Principais

-   **Agregação de Dados Multi-Provedor**: Coleta e padroniza dados de fontes como Superbet e API-Football, garantindo uma cobertura ampla de eventos e mercados.
-   **Banco de Dados Local Robusto**: Utiliza SQLite com modo `WAL` para alta performance e concorrência, armazenando histórico de partidas para treinamento e análise.
-   **Pipeline de Machine Learning Híbrido**: Treina automaticamente um modelo `StackingClassifier` que aprende com o histórico de confrontos (H2H), odds de mercado e métricas de performance das equipes.
-   **API de Análise em Tempo Real**: Expõe um endpoint `/api/v1/radar` com filtros avançados para consultar as análises da IA, incluindo probabilidades, vantagem matemática (EV) e estatísticas H2H.
-   **Sistema de Cache Inteligente**: Implementa um cache em memória ("Espelho") para acelerar as respostas de consultas comuns, reduzindo a carga no banco de dados.
-   **Operações em Background**: Utiliza `APScheduler` para automatizar tarefas cruciais como a coleta de dados, retreinamento dos modelos e varredura por oportunidades de valor.
-   **Alertas Automatizados via Telegram**: Um worker "Sniper" monitora continuamente os jogos e envia alertas para um canal do Telegram quando encontra oportunidades de alto valor que atendem a critérios pré-definidos.
-   **Endpoint Administrativo**: Permite a execução de cargas históricas (*backfill*) para popular o banco de dados e treinar o modelo inicial.

## 🏗️ Arquitetura do Sistema

O fluxo de dados e operações segue a seguinte arquitetura:

```mermaid
graph TD
    %% ==========================================
    %% PALETA DE CORES (Estilo Dark/Tech)
    %% ==========================================
    classDef Core fill:#1e293b,stroke:#334155,stroke-width:2px,color:#f8fafc
    classDef Modulo fill:#059669,stroke:#10b981,stroke-width:2px,color:#ffffff
    classDef SubAcao fill:#2563eb,stroke:#3b82f6,stroke-width:2px,color:#ffffff
    classDef Banco fill:#ea580c,stroke:#f97316,stroke-width:2px,color:#ffffff
    classDef Auth fill:#b91c1c,stroke:#ef4444,stroke-width:2px,color:#ffffff
    classDef IA fill:#7c3aed,stroke:#8b5cf6,stroke-width:2px,color:#ffffff
    classDef Alerta fill:#dc2626,stroke:#ef4444,stroke-width:2px,color:#ffffff
    classDef Vetorial fill:#0ea5e9,stroke:#0284c7,stroke-width:2px,color:#ffffff
    classDef EngineMat fill:#b45309,stroke:#d97706,stroke-width:2px,color:#ffffff

    %% ==========================================
    %% INICIALIZACAO E AUTENTICACAO
    %% ==========================================
    Boot[Servidor App Streamlit]:::IA --> InitDB{Conexao DB Principal}:::IA
    InitDB --> Gatekeeper{Modulo de Autenticacao}:::Auth
    
    subgraph Modulo_Seguranca [Gestao de Usuarios e Acessos]
        direction TB
        Gatekeeper --> Login[Tela de Login]:::Auth
        Gatekeeper --> Cadastro[Tela de Cadastro]:::Auth
        
        Cadastro --> ValidaEmail[Validacao de Dados e Hash Bcrypt]:::SubAcao
        ValidaEmail --> DB_Users[(Banco: Users e Roles)]:::Banco
        
        Login --> Autentica[Verifica Hash e Sessao]:::SubAcao
        Autentica -.->|Consulta| DB_Users
        
        Autentica -->|Sucesso| DefineRole[Define Nivel: Free / VIP / Admin]:::Auth
        Autentica -->|Falha| Login
    end

    DefineRole --> Hub((Menu Principal Lateral)):::Core

    %% ==========================================
    %% AREA RESTRITA DO USUARIO
    %% ==========================================
    subgraph Area_Logada [Area Restrita do Usuario]
        direction TB
        Hub --> Painel[Painel Central - Resumo]:::Modulo
        Hub --> Analise[Analisar Partidas / Times]:::Modulo
        Hub --> Scanner[Elite Scanner]:::Modulo
        Hub --> Gerador[Gerador de Bilhetes]:::Modulo
        Hub --> Robos[Robos Gols / Canto Ao Vivo]:::Modulo
        
        Painel --> Metricas[Calculo de Win Rate, Greens e Reds]:::SubAcao
        DefineRole -.->|Bloqueia se for Free| Scanner
    end

    %% ==========================================
    %% MULTI-MOTORES E CONSENSO
    %% ==========================================
    subgraph Modulo_Ensemble [Inteligencia Artificial e Ensemble]
        direction TB
        Analise --> Scraper[Coleta e Limpeza de Dados]:::SubAcao
        
        Scraper --> Motor_Stats[Motor Estatistico - Poisson / Monte Carlo]:::EngineMat
        Scraper --> Motor_ML[Motor Machine Learning - XGBoost / LightGBM]:::EngineMat
        
        Scraper --> PipelineDados[Estruturacao de Textos/Acoes]:::SubAcao
        PipelineDados --> Motor_Embedding{Motor Embedding 3.1}:::Vetorial
        Motor_Embedding --> DB_Vector[(Banco Vetorial)]:::Vetorial
        
        Scraper --> Motor_IA{Motor Semantico - Gemini 3.1}:::IA
        DB_Vector -.->|Busca Semantica| Motor_IA
        
        Motor_Stats --> Motor_Consenso{Motor de Consenso}:::Core
        Motor_ML --> Motor_Consenso
        Motor_IA --> Motor_Consenso
        
        Motor_Consenso -->|Aprova Convergencia| ProcessaJSON[Geracao de JSON Final]:::SubAcao
        ProcessaJSON --> RenderAnalise[Renderizacao Visual: Badges]:::SubAcao
    end

    %% ==========================================
    %% AUTOMACAO E ROBOS
    %% ==========================================
    subgraph Modulo_Automacao [Automacao e Robos]
        direction TB
        Scanner --> FiltroScan[Filtros de Alto Valor]:::SubAcao
        Robos --> Monitoramento[Monitoramento Live via Websocket]:::SubAcao
        Monitoramento -->|Verifica com Consenso| DisparoAlerta[Disparo de Sinal Confirmado]:::SubAcao
        FiltroScan --> DisparoAlerta
        DisparoAlerta --> Telegram[Alerta VIP Telegram]:::Alerta
    end

    %% ==========================================
    %% GERADOR DE BILHETES
    %% ==========================================
    subgraph Modulo_Bilhetes [Gerador de Bilhetes]
        direction TB
        Gerador --> Perfil[Filtros de Risco e WinRate]:::SubAcao
        Perfil --> Compilador[Compila Bilhete Otimizado]:::SubAcao
    end

    %% ==========================================
    %% FONTES EXTERNAS DE DADOS
    %% ==========================================
    subgraph Camada_Dados [Fontes de Dados Internas e Externas]
        direction LR
        DB[(Banco Relacional: Entradas)]:::Banco
        API_Stats[(API Estatisticas xG/Posse)]:::Banco
        API_Odds[(API Odds Asiaticas)]:::Banco
        API_Live[(API Eventos Ao Vivo WS)]:::Banco
    end

    %% ==========================================
    %% RELACIONAMENTOS GLOBAIS
    %% ==========================================
    DB_Users -.->|Filtra Entradas por ID| Painel
    Gerador -->|Salva Bilhete vinculado ao User_ID| DB_Users
    
    API_Stats -.->|Numericos/Textuais| Scraper
    API_Odds -.->|Indicador Financeiro| Scraper
    API_Live -.->|Feed em Tempo Real| Monitoramento
    
    Compilador -->|Registra Bilhete| DB
    ProcessaJSON -->|Salva Confianca| DB
    Metricas -->|Le dados de desempenho| DB
    
    ProcessaJSON -.->|Retroalimenta Contexto| PipelineDados
    ProcessaJSON -.->|Retroalimenta Weights| Motor_ML
```

## 🚀 Tecnologias Utilizadas

-   **Backend**: FastAPI, Pydantic, Uvicorn
-   **Machine Learning**: Scikit-learn, Keras (TensorFlow), XGBoost, LightGBM
-   **Banco de Dados**: SQLite 3
-   **Comunicação HTTP**: Requests
-   **Agendamento de Tarefas**: APScheduler
-   **Manipulação de Dados**: Pandas, NumPy
-   **Variáveis de Ambiente**: python-dotenv

## ⚙️ Instalação e Configuração

Siga os passos abaixo para executar o projeto localmente.

### 1. Pré-requisitos

-   Python 3.9 ou superior
-   `pip` (gerenciador de pacotes do Python)

### 2. Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/predisports-ai-backend.git
cd predisports-ai-backend
```

### 3. Criar e Ativar um Ambiente Virtual

É uma boa prática isolar as dependências do projeto.

```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 4. Instalar as Dependências

```bash
pip install -r requirements.txt
```
*(Nota: Certifique-se de que um arquivo `requirements.txt` seja gerado a partir do seu ambiente de desenvolvimento)*

### 5. Configurar Variáveis de Ambiente

Crie um arquivo chamado `.env` na raiz do projeto, copiando o modelo de `env.example`.

**`.env.example`**
```env
# Chave para a API-Football (opcional, mas recomendada para obter logos)
API_FOOTBALL_KEY="sua_chave_aqui"

# Credenciais para a Statscore API (se utilizada)
STATSCORE_CLIENT_ID="seu_client_id_aqui"
STATSCORE_SECRET_KEY="seu_secret_key_aqui"

# Credenciais para o Bot de Alertas do Telegram
TELEGRAM_BOT_TOKEN="token_do_seu_bot_telegram"
TELEGRAM_CHANNEL_ID="id_do_seu_canal_ou_grupo"
```

Preencha os valores correspondentes no seu arquivo `.env`.

### 6. Executar a Aplicação

Use o Uvicorn para iniciar o servidor da API.

```bash
uvicorn main:app --reload
```
*A flag `--reload` reinicia o servidor automaticamente quando você altera o código.*

A API estará disponível em `http://127.0.0.1:8000`, e a documentação interativa (Swagger UI) em `http://127.0.0.1:8000/docs`.

## 🗃️ Estrutura do Banco de Dados

O sistema utiliza um único arquivo `predisports_db.sqlite` com as seguintes tabelas principais:

-   `matches_history`: Armazena os dados brutos (em JSON) de cada partida coletada. É a fonte primária para todas as análises e treinamentos.
    -   `match_id`: Identificador único da partida (ex: `superbet_12345`).
    -   `raw_json`: O payload JSON completo recebido do provedor.
    -   `source`: A origem do dado (ex: `superbet`, `api_football`).
    -   ...outros campos para indexação.

-   `offline_feature_store`: (Opcional) Pode ser usada para armazenar features pré-calculadas e complexas sobre as equipes, como ratings ELO ou estatísticas de Poisson.

## 🧠 Pipeline de Machine Learning

O cérebro do sistema é um modelo de Machine Learning que é treinado e atualizado periodicamente.

### Treinamento

-   **Gatilho**: O treinamento é disparado automaticamente a cada 1 hora pela função `retreinar_robo_preditivo` e também pode ser acionado por um script externo (`robokeras.py`).
-   **Fonte de Dados**: Utiliza todos os jogos com status `FINISHED` da tabela `matches_history`.
-   **Processo**:
    1.  Calcula estatísticas de confronto direto (H2H) para cada partida no histórico.
    2.  Constrói um DataFrame com features como `odd_casa`, `odd_empate`, `h2h_vitorias_casa`, etc.
    3.  Alimenta esses dados em um `StackingClassifier` composto por:
        -   **Estimadores Base**: XGBoost, LightGBM e uma Rede Neural (Keras).
        -   **Estimador Final**: Regressão Logística, que combina as predições dos modelos base.
    4.  O pipeline treinado (incluindo o normalizador de dados `StandardScaler`) é salvo como um arquivo `.pkl` na pasta `/models`.

### Inferência

-   **Gatilho**: Ocorre em tempo real sempre que o endpoint `/api/v1/radar` é chamado.
-   **Processo**:
    1.  Para cada jogo solicitado, a API calcula as estatísticas H2H em tempo real.
    2.  As odds atuais e os dados H2H são formatados em um vetor de features.
    3.  Este vetor é passado pelo pipeline `ml_models['robo']` carregado na memória.
    4.  O modelo retorna as probabilidades para cada resultado (Casa, Empate, Fora).
    5.  A API calcula a Vantagem Matemática Esperada (EV) comparando a probabilidade da IA com a probabilidade implícita da odd.

## 📡 Endpoints da API

A documentação completa e interativa está disponível em `/docs` quando a API está em execução.

### Radar de Oportunidades

Retorna a lista de partidas processadas pela Inteligência Artificial.

-   **Endpoint**: `GET /api/v1/radar`
-   **Descrição**: Aceita uma vasta gama de parâmetros de query para filtrar os resultados por data, esporte, liga, time, odds, EV mínimo, e mais. É o principal ponto de consumo de dados para qualquer frontend.

### Carga Histórica (Administrativo)

Dispara um processo de backfill para alimentar o banco de dados com jogos passados.

-   **Endpoint**: `POST /api/admin/carga-historica`
-   **Descrição**: Essencial para o primeiro uso do sistema. A rota recebe um número de `dias` e inicia um processo em background para coletar os dados históricos da Superbet. Ao final, aciona automaticamente o retreinamento do modelo de ML.

---
