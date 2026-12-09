<p align="center">
  <img src="./docs/assets/logo-communitylab-white.svg" width="50%"  alt="Capa do projeto" />
</p>

<div align=center>
  <h3><strong>Community LED Marketing Engine</strong></h3>
  <h4><em>Das conversas da comunidade ao conhecimento que orienta decisões.</em></h4>
</div>

---

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest">
  <img src="https://img.shields.io/badge/OCI-C74634?style=for-the-badge&logo=oracle&logoColor=white" alt="Oracle Cloud Infrastructure (OCI)">
  
</p>

<p align="left">

  ![Last Commit](https://img.shields.io/github/last-commit/No-Country-simulation/G10-BRASIL-Equipe-14?style=flat-square&logo=git&logoColor=white)
  ![Open Issues](https://img.shields.io/github/issues/No-Country-simulation/G10-BRASIL-Equipe-14?style=flat-square&logo=github&logoColor=white)
  ![License](https://img.shields.io/github/license/No-Country-simulation/G10-BRASIL-Equipe-14?style=flat-square&logo=github&logoColor=white)

</p>

---

## Descrição

O **CommunityLab** é um ecossistema inteligente de automação projetado para transformar o fluxo contínuo de discussões e dúvidas de comunidades técnicas em ativos estruturados de valor educacional e marketing.

>Projeto desenvolvido pelo **Grupo 14 - Turma G10** para o Hackathon ONE - G10 Brasil, do programa **ONE - Oracle Next Education**.

---

## Sumário

* [1. Problema](#1-problema)
* [2. Objetivo](#2-objetivo)
* [3. Diferenciais Técnicos](#3-diferenciais-técnicos)
* [4. Tecnologias](#4-tecnologias)
* [5. Metodologia](#5-metodologia)
* [6. Entregáveis](#6-entregáveis)
* [7. Demo](#7-demo)
* [8. Arquitetura da Solução](#8-arquitetura-da-solução)
* [9. Estrutura de Diretórios](#9-estrutura-de-diretórios)
* [10. Como Executar](#10-como-executar)
* [11. Limitações e Próximos Passos](#11-limitações-e-próximos-passos)
* [12. Documentação](#12-documentação)
* [13. Equipe](#13-equipe)

---

## 1. Problema

Equipes de marketing, comunidade e produto lidam com alto volume diário de interações em fóruns, chats, redes sociais e canais técnicos (como Stack Overflow, Mastodon e Hacker News), onde relatos reais de usuários, conquistas e dúvidas recorrentes se perdem nos históricos e *feeds*, gerando:

* **Canais dispersos:** Depoimentos autênticos e sinais valiosos da comunidade ficam fragmentados e desaparecem no fluxo contínuo de mensagens.

* **Triagem manual custosa:** Garimpar, classificar e estruturar esses relatos exige dezenas de horas de trabalho manual, sem escalabilidade ou padronização.

* **Baixa confiança na mídia tradicional:** Conteúdos corporativos e anúncios pagos têm até 4 vezes menor confiança do que recomendações de pares. Segundo o levantamento Nielsen Consumer Trust (2021), 88% das pessoas confiam em recomendações de conhecidos frente a 23% em anúncios pagos.

---

## 2. Objetivo

Desenvolver um MVP funcional com o intuito de apoiar times de marketing e comunidade a transformar interações dispersas de fórums e redes sociais em ativos prontos para aquisição por meio de inteligência artigicial e curadoria editorial.

---

## 3. Diferenciais técnicos

1. **Arquitetura custo zero:** Combinação estratégica de cotas gratuitas (OCI Always Free, APIs gratuitas de LLMs e ferramentas open-source) containerizada com Docker.

2. **Curadoria Humana (Human-in-the-loop):** Interface em Streamlit para revisão editorial (edição, aprovação ou rejeição) antes da publicação.

3. **Observabilidade de LLMs:** Monitoramento de latência, consumo de tokens e falhas por execução com LangSmith.

4. **Qualidade e governança de dados:** **318** testes automatizados em Pytest, validação estrita de schemas e documentação completa de arquitetura e fluxos.

5. **Interface responsiva:** Experiência adaptada para desktop, tablet e mobile.

---

 ## 4. Tecnologias

| Categoria | Tecnologia | Função no Projeto |
| --- | --- | --- |
| **Linguagem** | ![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white) | Desenvolve o núcleo da aplicação, scripts de manipulação de dados. |
| **Interface / Curadoria** | ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) | Disponibiliza o painel interativo de análise, assistente conversacional e curadoria humana (*Human-in-the-Loop*). |
| **Engenharia de Dados** | ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![JSON Schema](https://img.shields.io/badge/JSON%20Schema-000000?style=flat-square&logo=json&logoColor=white) | Executa consultas analíticas em memória, transforma lotes e valida rigorosamente os contratos de dados. |
| **Testes Automatizads** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) | Executa a suíte de testes automatizados para validar regras de negócio, fluxos e integridade do sistema. |
| **Orquestração** | ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) | Automatiza a ingestão das fontes, o roteamento dos dados e a execução dos fluxos com agentes de IA. |
| **Conteinerização** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) | Isola e padroniza a execução dos serviços em contêineres para ambiente reproduzível. |
| **Modelos de IA Gratuitos** | ![NVIDIA](https://img.shields.io/badge/NVIDIA%20API-76B900?style=flat-square&logo=nvidia&logoColor=white) ![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=flat-square&logo=openai&logoColor=white) | Realiza a análise de sentimentos, extração de tópicos, cálculo de relevância e geração dos ativos editoriais. |
| **Observabilidade & Auditoria** | ![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white) | Monitora e rastreia latência, consumo de tokens e eventuais falhas nas execuções dos modelos de IA. |
| **Cloud & Armazenamento** | ![Oracle Cloud](https://img.shields.io/badge/OCI-F80000?style=flat-square&logo=oracle&logoColor=white) | Persiste de forma auditável os dados brutos, lotes processados e pacotes de conteúdo aprovados. |
| **Versionamento** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) | Gerencia o controle de versão do código-fonte, revisões e documentação técnica do repositório. |

---

## 5. Metodologia

Desenvolvimento iterativo com adoção das cerimônias Scrum e gestão de tarefas pela equipe via quadro Kanban através do GitHub Projects ao longo de 6 semanas.

---

## 6. Entregáveis

Abaixo, encontram-se os principais produtos e artefatos desenvolvidos no projeto:

| Entregável | Formato / Plataforma | Descrição | Link de Acesso |
| :--- | :--- | :--- | :--- |
| **Interface Streamlit** | Streamlit / Python | Painel para ingestão, análise de sentimentos, chat analítico e curadoria humana | [🖥️ Ver Interface](./src/main.py) |
| **Workflows de Automação** | n8n / JSON | Coleção de workflows para ingestão, coleta, triagem, adaptação, consulta e análise de resultados | [🔄 Ver Workflows](./n8n/workflows/) |
| **Contratos de Dados** | JSON Schema | Schemas formais usados para validar os dados de entrada e os pacotes de saída | [📋 Ver Contratos](./data/schemas/) |
| **Banco Analítico** | DuckDB | Snapshot consolidado em `communitylab_oci.duckdb` e banco de revisões em `curadoria.duckdb` | [🗃️ Ver Scripts DuckDB](./src/scripts/) |
| **Armazenamento Cloud** | OCI Object Storage | Persistência de dados brutos, resultados processados e pacotes aprovados no bucket OCI | [☁️ Ver Integração OCI](./src/services/oci_storage.py) |
| **Documentação Técnica** | Markdown / Mermaid / PNG | Especificações da arquitetura, integrações, ADRs e documentação dos componentes | [📚 Ver Documentação](./docs/specs/) |
| **Testes Automatizados** | Pytest / Python | Suíte de testes para ingestão, validação, OCI, Streamlit, Router e Adapters | [✅ Ver Testes](./tests/) |

---

## 7. Demo

<p align="center">
  <picture>
    <img src="./docs/assets/demo-communitylab.gif" alt="Demo da aplicação" width="80%">
  </picture>
  <br>
  <em>Fig. 02 - Demo da aplicação</em>
</p>

<p align="center"><strong>Vídeo de apresentação do projeto:</strong></p>

[![Vídeo de Apresentação do Projeto](https://img.youtube.com/vi/RckxB_mrOSc/0.jpg)](https://www.nocountry.tech/showcase/hackathon-one-g10-brasil/equipo-14)

---

## 8. Arquitetura da Solução

1. **Ingestão automatizada:** Coleta de dados brutos via n8n (self-hosted) a partir de 3 fontes (Stack Overflow, Mastodon e Hacker News), além de upload manual de JSON/CSV.

2. **Processamento e Agentes de IA:** Normalização, roteamento, análise de sentimentos, extração de tópicos e cálculo de score de relevância utilizando modelos gratuitos (NVIDIA API e OpenRouter), gerando 3 tipos de ativos: case de sucesso, conteúdo de newsletter e card de FAQ.

3. **Curadoria Humana (Human-in-the-loop):** Os três ativos gerados são adicionados na tela de curadoria do Streamlit para revisão editorial (edição, aprovação ou rejeição) antes da publicação.

4. **Persistência Auditável:** Armazenamento dos dados brutos, processados e pacotes aprovados no OCI Object Storage (Always Free), com processamento analítico em memória via DuckDB.

<p align="center">
  <picture>
    <img src="./docs/assets/pipeline-architecture-simplified.png" alt="Arquitetura simplificada do pipeline multicanal" width="100%">
  </picture>
  <br>
  <em>Fig. 03 - Arquitetura simplificada do pipeline multicanal</em>
</p>

Para mais detalhes, consulte o documento de [Especificação de Arquitetura](docs/specs/arquitetura-projeto.md).

---

## 9. Estrutura de Diretórios

```
├── 📁 .github/                                # Governança do GitHub
│   ├── 📁 ISSUE_TEMPLATE/                     # Template para criação de issues
│   └── 📄 PULL_REQUEST_TEMPLATE.md            # Template para criação de PR
│
├── 📁 .setup/                                 # Arquivos de setup e build
│   └── 📁 docker/
│       └── 📁 streamlit/                      # Build da aplicação Streamlit
│           ├── 📄 Dockerfile                  # Imagem Docker da aplicação
│           └── 📄 config.toml                 # Configuração do Streamlit (watchdog e recarga ao salvar)
│
├── 📁 data/                                   # Estrutura e contratos de dados
│   ├── 📁 fixtures/                           # Dados sintéticos criados para teste 
│   ├── 📁 processed/                          # Dados JSON processados (conteúdo ignorado via .gitignore)
│   ├── 📁 prompts/                            # Repositório de artefatos de prompt
│   ├── 📁 raw/                                # Dados brutos (conteúdo ignorado via .gitignore)
│   ├── 📁 samples/                            # Exemplos de teste
│   └── 📁 schemas/                            # Contratos JSON Schema obrigatórios
│
├── 📁 docs/                                   # Documentação técnica e governança
│   ├── 📁 adr/                                # Registro de decisões arquiteturais
│   ├── 📁 benchmarks/                         # Resultados de testes executados
│   ├── 📁 assets/                             # Imagens, fluxogramas e diagramas da documentação
│   ├── 📁 meetings/                           # Atas das reuniões e rituais ágeis
|   ├── 📁 notes/                              # Notas gerais e guias de contribuição
│   ├── 📁 specs/                              # Especificações funcionais e técnicas (SDDs)
│   └── 📄 dicionario_dados.md                 # Especificação dos fluxos de execução do n8n 
│   └── 📄 escopo_projeto.md                   # Especificação do escopo e requisitos
│
├── 📁 n8n/                                    # Orquestração e workflows locais
│   └── 📁 workflows/                          # Fluxos do n8n exportados em JSON
│
├── 📁 references/                             # Materiais externos de consulta do projeto
│
├── 📁 src/                                    # Código-fonte da aplicação
│   ├── 📁 infra/                              # Scripts de provisionamento do OCI Object Storage
│   ├── 📁 pipeline/                           # Orquestração do fluxo de dados
│   ├── 📁 scripts/                            # Scripts de execução DuckDB
│   ├── 📁 services/                           # Integrações com serviços externos
│   ├── 📁 utils/                              # Funções utilitárias e helpers
│   ├── 📁 validation/                         # Validação contratual dos schemas
│   ├── 📁 views/                              # Telas e interfaces modulares do Streamlit
│   ├── 📄 config.py                           # Configurações globais da aplicação
│   ├── 📄 design.py                           # Sistema visual e estilos da interface
│   ├── 📄 ui.py                               # Componentes e configuração da interface
│   ├── 📄 ui_localization.py                  # Localização de componentes nativos do Streamlit
│   └── 📄 main.py                             # Ponto de entrada: uv run python -m streamlit run src/main.py
│
├── 📁 tests/                                  # Testes automatizados
│
├── 📄 .dockerignore                           # Arquivos excluídos do contexto de build da imagem Docker
├── 📄 .editorconfig                           # Padronização de estilo de formatação entre diferentes editores e IDEs
├── 📄 .env.example                            # Modelo de exemplo de variáveis de ambiente
├── 📄 .gitignore                              # Regras de arquivos e diretórios ignorados pelo Git
├── 📄 docker-compose.yml                      # Serviços Docker: n8n self-hosted e aplicação Streamlit
├── 📄 LICENSE                                 # Termos de licença de uso do software
├── 📄 pyproject.toml                          # Metadados, dependências e configurações do uv/Python
├── 📄 README.md                               # Apresentação do projeto e instruções de execução
├── 📄 requirements.txt                        # Lista de dependências e bibliotecas do projeto
└── 📄 uv.lock                                 # Travamento das versões exatas das dependências do projeto

```

---

## 10. Como Executar

### Pré-requisitos

- [Python 3.11+](https://www.python.org/)
- [Git](https://git-scm.com/)
- [uv](https://docs.astral.sh/uv/)
- [Docker](https://docs.docker.com/get-docker/) e Docker Compose instalados e em execução.

---

### Passo a Passo

Execute o passo a passo a seguir no terminal:

#### 1. Clonar o repositório e acessar a branch `develop`

```bash
git clone <URL_DO_REPOSITORIO>
cd G10-BRASIL-Equipe-14
git checkout develop

```

#### 2. Instalar dependências e sincronizar o ambiente Python

Com o uv instalado, execute na raiz do projeto:

```bash
uv sync

```

O comando acima cria o ambiente virtual `.venv` e instala todas as dependências travadas no `uv.lock`.

#### 3. Configurar as Variáveis de Ambiente

Crie uma cópia do arquivo de exemplo `.env.example` para gerar o seu `.env` local:

```bash
# Linux/macOS
cp .env.example .env
```

No Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

> Configure as chaves de API e credenciais necessárias dentro do arquivo `.env` gerado. Antes de iniciar os containers Docker, defina `N8N_BASE_URL=http://n8n:5678` para permitir que o Streamlit comunique-se com o n8n pela rede interna do Docker Compose.

#### 4. Iniciar os serviços com Docker

Suba os containers em segundo plano (*detached mode*):

```bash
docker compose up -d

```

#### 5. Verificar o status da aplicação

Confirme se os containers estão com status **Up** e acessíveis nas portas configuradas:

```bash
docker compose ps

```

*(Opcional) Acompanhar os logs em tempo real:*

```bash
docker compose logs -f n8n

```

#### 6. Acessar a interface web do n8n

* Abra o navegador em: [http://localhost:5678](http://localhost:5678)
* Crie a sua conta de proprietário local (apenas no primeiro acesso).

> [!TIP]
Todos os fluxos, credenciais e configurações criados no n8n ficam salvos no volume local mapeado (`./n8n/n8n_data`), garantindo que nenhum progresso seja perdido ao reiniciar os containers. Essa pasta é criada pelo Docker e ignorada pelo Git.

#### 7. Parar os serviços

Quando terminar o desenvolvimento, você pode pausar ou desligar os containers:

```bash
# Para pausar a execução mantendo o estado
docker compose stop
```

```bash
# Para encerrar os containers e liberar a rede
docker compose down

```

#### 8. Rodar os testes automatizados

Com as dependências sincronizadas (passo 2), execute a suíte de testes com:

```bash
uv run pytest

```

Para rodar um teste específico:

```bash
uv run pytest tests/test_schema_validator.py::test_validate_data_returns_no_errors_for_valid_record

```

#### 9. Validar um JSON externo contra o contrato de entrada

O script `src/validation/schema_validator.py` valida um arquivo JSON contra um JSON Schema informado explicitamente. Para validar contra o contrato de entrada:

```bash
uv run python -m src.validation.schema_validator <caminho/para/dados.json> data/schemas/input_schema.json

```

O comando retorna `Valid` (exit code `0`) se o arquivo estiver em conformidade, ou `Invalid` (exit code `1`) listando cada erro encontrado, caso contrário.

#### 10. Rodar a aplicação Streamlit

Com as dependências sincronizadas (passo 2), inicie o painel na raiz do projeto:

```bash
uv run python -m streamlit run src/main.py

```

* Abra o navegador em: [http://localhost:8501](http://localhost:8501)
* Use `python -m streamlit` (e não só `streamlit`) para que a raiz do projeto entre no `sys.path` e os imports `src.*` funcionem.
* O arquivo `.setup/docker/streamlit/config.toml` (copiado para `.streamlit/config.toml` na imagem Docker) ativa o `watchdog` e o `runOnSave`.
* Para encerrar, pressione `Ctrl+C` no terminal.

#### 11. Rodar a aplicação Streamlit com Docker (alternativa)

Não é necessário ter Python ou uv instalados para este caminho. O serviço `streamlit` do `docker-compose.yml` é construído a partir do `.setup/docker/streamlit/Dockerfile` e usa o mesmo `.env` (passo 3).

```bash
# Construir a imagem e subir apenas o painel
docker compose up -d --build streamlit
```

```bash
# Ou subir todos os serviços (n8n + Streamlit)
docker compose up -d --build

```

* Abra o navegador em: [http://localhost:8501](http://localhost:8501)
* Acompanhar os logs: `docker compose logs -f streamlit`
* Parar o painel: `docker compose stop streamlit` (ou `docker compose down` para encerrar todos os serviços)
* A porta pode ser alterada com `STREAMLIT_PORT` no `.env`.
* A pasta `./data` é montada em `/code/data` dentro do container.

> [!NOTE]
> O código é copiado para dentro da imagem, então alterações em `src/` exigem reconstruir com `docker compose up -d --build streamlit`. Para desenvolvimento com recarga automática, prefira o passo 10.

---

## 11. Limitações e Próximos Passos

* **Publicação multicanal:** A curadoria gera e valida conteúdos para LinkedIn, Mastodon, FAQ e newsletters, mas a publicação direta nas redes permanece fora do MVP e requer a integração das APIs oficiais de cada canal.

* **Implantação em nuvem:** A solução é executada localmente com Docker Compose e utiliza OCI Object Storage para persistência. Como próximo passo, o ambiente pode ser implantado em OCI Compute com configuração de domínio, HTTPS e monitoramento.

* **Resiliência e evolução operacional:** Ampliar o monitoramento das execuções do n8n, a cobertura de testes dos workflows, as políticas de retry e fallback dos provedores de IA e a observabilidade dos snapshots DuckDB.

* **Interface visual:** Melhorar os aspectos de design e experiência do usuário no Streamlit.

---

## 12. Documentação

### Arquitetura e Escopo
- [Escopo do Projeto](docs/escopo-projeto.md)
- [Especificação de Arquitetura](docs/specs/arquitetura-projeto.md)
- [Registro de Decisões Arquiteturais (ADR)](docs/adr/)

### Integrações e Componentes
- [Integração Streamlit e n8n](docs/specs/conexao-streamlit-n8n.md)
- [Integração com OCI Object Storage](docs/specs/oci-object-storage-n8n.md)
- [Arquitetura do Router](docs/specs/arquitetura-router.md)
- [Arquitetura dos Adapters](docs/specs/arquitetura-adapters.md)
- [Especificações das APIs](docs/specs/)

### Governança e Evidências
- [Atas de Reunião](docs/meetings/)
- [Resultados dos Benchmarks](docs/benchmarks/)
- [Padrões do GitHub Projects](docs/notes/github-projects-guide.md)
- [Guia de Rebase](docs/notes/git-rebase-guide.md)

---

## 13. Equipe

- [Michael Dambock](https://github.com/dammi01)
- [Ricieri Rosa](https://github.com/garcezrosa)
- [Rodrigo Aguiar](https://github.com/RAguiarEng)
- [Vitor Pires](https://github.com/vikpires)

---

## Licença

Distribuído sob a licença MIT, conforme o arquivo [LICENSE](LICENSE). Copyright © 2026 No Country Simulation.