# ADR-007: Adoção de OpenRouter e NVIDIA como Provedores de LLM

- **Projeto:** CommunityLab - Motor Inteligente de Transformação e Distribuição para Comunidades Digitais
- **Responsáveis:** Equipe 14 - Turma G10
- **Status:** Aprovado
- **Data de Elaboração:** 22 de Novembro de 2026
- **Supera Parcialmente:** [ADR-001](./001-definicao-escopo-stack-base.md) (Seção 2, Item 5)

---

## Sumário

- [1. Contexto e Problema](#1-contexto-e-problema)
- [2. Decisão Tomada](#2-decisão-tomada)
- [3. Consequências](#3-consequências)
  - [3.1. Prós / Vantagens](#31-prós--vantagens)
  - [3.2. Contras / Limitações e Riscos Mitigados](#32-contras--limitações-e-riscos-mitigados)

---

## 1. Contexto e Problema

Na [ADR-001](./001-definicao-escopo-stack-base.md), definimos inicialmente a **Google Gemini API** (camada gratuita) como provedor principal de LLM do **CommunityLab**, prevendo Groq, Nvidia API ou Ollama apenas como contingência em caso de limites de cota.

Durante a evolução dos workflows no **n8n** e dos testes de integração para geração dos ativos (FAQ, LinkedIn e Newsletter), identificamos a necessidade de consolidar a camada de inferência sob os seguintes critérios:

1. **Conformidade com Custo Zero Real:** Manter 100% de gratuidade sem depender de cartões de crédito ou esgotamento de cotas de um único provedor durante a execução dos pipelines.
2. **Flexibilidade e Resiliência de Modelos:** Necessidade de alternar rapidamente entre modelos abertos (*open-weight*) e especializados sem refatorar os nós de requisição HTTP/OpenAI no n8n.
3. **Estabilidade para a Entrega:** Garantir disponibilidade contínua das APIs de inferência para a geração do `pacote-distribuicao.json` e demonstração do MVP.

---

## 2. Decisão Tomada

A equipe decidiu formalizar **OpenRouter** e **NVIDIA (NIM / API Catalog)** como os provedores oficiais de LLM da arquitetura em substituição ao uso primário da Google Gemini API:

1. **OpenRouter:** Adotado como gateway unificado de roteamento para acesso a modelos gratuitos (*free tier*) e fallback entre múltiplos provedores através de uma interface única compatível com o padrão OpenAI.
2. **NVIDIA API:** Promovida de contingência para provedor ativo principal/paralelo, fornecendo inferência de alta disponibilidade e baixa latência para os fluxos de triagem e geração de conteúdo educativo.
3. **Descontinuação do Gemini como Primário:** A Google Gemini API deixa de fazer parte da stack ativa de execução do MVP.

---

## 3. Consequências

### 3.1. Prós / Vantagens

- **Padronização no n8n:** Ambos os provedores seguem o contrato de API compatível com OpenAI (`/chat/completions`), simplificando a configuração das credenciais e nós no n8n.
- **Maior Tolerância a Falhas (Fallback):** O uso combinado de OpenRouter e NVIDIA reduz o risco de indisponibilidade ou bloqueio por *rate limit* durante as execuções em lote.
- **Manutenção do Custo Zero:** Atende integralmente ao requisito do edital de operar sem custos financeiros usando camadas gratuitas e créditos de desenvolvedor.

### 3.2. Contras / Limitações e Riscos Mitigados

- **Gestão de Múltiplas Credenciais:** Exige a configuração e manutenção de duas chaves de API distintas (`OPENROUTER_API_KEY` e `NVIDIA_API_KEY`) no ambiente Docker/n8n.
  - *Mitigação:* centralização das variáveis no arquivo `.env` documentado no repositório e isolamento das credenciais no cofre interno do n8n.
- **Variação de Limites (Rate Limits) em Tiers Gratuitos:** Modelos gratuitos no OpenRouter podem sofrer oscilações de fila em horários de pico.
  - *Mitigação:* uso da NVIDIA API como rota dedicada/alternativa para garantir previsibilidade na geração dos pacotes de ativos.
