# Fundamentos de IA — Fala e Linguagem Natural no Azure

Repositório de documentação do desafio de laboratório da trilha **Microsoft Certification Challenge #1 - Fundamentos de IA**, da [Digital Innovation One](https://web.dio.me/), sobre **Azure Speech** e **Azure Language** (Microsoft Foundry).

## Objetivo

Praticar e aprofundar o uso das ferramentas de fala e linguagem natural do Azure (Speech e Language, hoje unificadas no portal **Microsoft Foundry**), documentando o processo e os principais insights adquiridos.

## Vídeo-aulas assistidas

| # | Tema |
|---|------|
| 1 | Capacidades de processamento de linguagem natural no Azure — Análise de texto e resposta a perguntas (QnA) |
| 2 | Capacidades de processamento de linguagem natural no Azure — Serviço de Bot do Azure |
| 3 | Capacidades de processamento de linguagem natural no Azure — Compreensão da linguagem coloquial (CLU) |
| 4 | Laboratório 03 — Introdução |
| 5 | Laboratório 03 — Prática 01 |
| 6 | Laboratório 03 — Prática 02 |

### Notas — Análise de texto e resposta a perguntas (QnA)

_(preencher com suas anotações: o que é extração de frases-chave, análise de sentimento, reconhecimento de entidades nomeadas (NER), e como funciona o recurso de Question Answering)_

### Notas — Serviço de Bot do Azure

_(preencher: o que é o Azure Bot Service, como ele se integra com Language/QnA para criar chatbots, canais de publicação disponíveis)_

### Notas — Compreensão da linguagem coloquial (CLU)

_(preencher: diferença entre CLU e um modelo de linguagem geral, conceitos de intents/utterances/entities, quando usar CLU em vez de um LLM genérico)_

## Laboratórios práticos

> **Nota**: os laboratórios oficiais originais ("Explore Speech Studio" e "Analyze text with Language Studio") foram atualizados pela Microsoft Learning e hoje usam o **Microsoft Foundry** (`ai.azure.com`), o portal unificado que substituiu o Speech Studio e o Language Studio como ferramentas standalone. Os conceitos e o objetivo de aprendizagem são os mesmos; muda a interface.
>
> - [Get started with text analysis in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/03b-text-analysis.html)
> - [Get started with speech in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html)

### Laboratório 1 — Análise de texto (Language)

1. Criado um projeto no Microsoft Foundry (`ai.azure.com`).
2. Explorado um modelo de linguagem geral (ex.: `gpt-5-mini`) no *chat playground* para resumir um texto.
3. Usado o serviço **Azure Language — Language Detection** para detectar o idioma de um texto de exemplo.
4. Usado o serviço **Azure Language — Text PII Redaction** para identificar e redigir informações pessoais identificáveis (PII) em um texto de exemplo.
5. Revisado o código de exemplo (Python, SDK `azure-ai-textanalytics`) gerado pelo Foundry para consumir o serviço via API.

📸 Prints em [`images/`](images).

### Laboratório 2 — Fala (Speech / Voice Live)

1. Criado um agente no Microsoft Foundry (`speech-agent`), com instruções customizadas.
2. Testado o agente via chat de texto.
3. Habilitado o **modo de voz** (Voice Live), configurando entrada/saída de áudio e escolhendo uma voz.
4. Iniciada uma sessão de fala, feita uma pergunta por voz, e validada a resposta falada (com legendas via botão "cc").
5. Revisado o código de exemplo do cliente (streaming de áudio via SDK do Azure Speech Voice Live).

📸 Prints em [`images/`](images).

## Principais insights

_(preencher — pontos que mais chamaram atenção durante a prática: diferenças entre usar um LLM genérico vs. um serviço especializado, latência percebida na fala, qualidade da detecção de PII, etc.)_

## Limpeza de recursos

Ao final dos laboratórios, os recursos criados no grupo de recursos do Azure (Foundry resource, deployments de modelo) foram removidos via **Portal Azure → Grupos de recursos → Excluir grupo de recursos**, para evitar custos desnecessários.

## Referências

- [Get started with text analysis in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/03b-text-analysis.html)
- [Get started with speech in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html)
- [Azure AI Language — visão geral](https://learn.microsoft.com/azure/ai-services/language-service/overview)
- [Azure AI Speech — visão geral](https://learn.microsoft.com/azure/ai-services/speech-service/overview)
- [Microsoft Foundry — documentação](https://learn.microsoft.com/azure/ai-foundry/)
