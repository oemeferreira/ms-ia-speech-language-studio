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

O Language Studio (hoje parte do Microsoft Foundry) oferece um conjunto de ferramentas com interface visual para explorar, integrar e criar recursos de linguagem sem escrever código de início. A partir de um texto simples, o serviço já extrai várias informações automaticamente:

- **Idioma predominante** do texto.
- **Análise de sentimento** (positivo/negativo/neutro), com uma pontuação de confiança (ex.: 0.88 para "positivo").
- **Frases-chave**, os termos mais relevantes do conteúdo.
- **Entidades nomeadas** (lugares, pessoas, organizações — ex.: reconhecer "França" como localidade).

Esses recursos combinados permitem classificar e metrificar grandes volumes de texto — por exemplo, analisar automaticamente feedbacks de clientes em escala (de onde vêm, o que sentem, quais tópicos mencionam), algo inviável de fazer manualmente com muitos dados. Além da análise de texto, a plataforma também suporta **perguntas e respostas (Question Answering)** personalizadas e chat integrado, permitindo alimentar um recurso com documentos ou textos próprios para consulta.

### Notas — Serviço de Bot do Azure

O Bot Service resolve o cenário de dar retorno automatizado a um usuário/cliente sobre dúvidas, substituindo (parcialmente) o atendimento humano. Ele combina a IA de linguagem do Azure com o serviço de bot propriamente dito.

Pontos-chave:

- **Antes vs. agora**: bots antigos dependiam de bases de dados locais e respostas literais por palavra-chave — qualquer erro de digitação ou frase fora do esperado quebrava a interação. Com IA de linguagem moderna, o bot entende a intenção mesmo com erros de português ou frases genéricas.
- **Funcionamento**: o bot usa a base de conhecimento (documentos, FAQs, textos indexados) para identificar frases-chave e direcionar a melhor resposta à intenção do usuário.
- **Importância de testar e retestar**: a base de conhecimento precisa ser validada continuamente — é comum lançar um produto/serviço novo e o bot não ter a opção correspondente ainda cadastrada, gerando atendimento frustrante.
- **Multicanal**: o mesmo bot pode ser publicado em site, app, e-mail, atendimento telefônico e Microsoft Teams — a IA por trás é a mesma, o canal de entrega muda.
- **Impacto operacional**: bots reduzem a dependência de atendimento humano para casos simples, criando um "funil" antes de escalar para uma pessoa — inclusive permitindo que um mesmo atendente humano cubra múltiplas marcas/empresas usando scripts diferentes por contexto.

### Notas — Compreensão da linguagem coloquial (CLU)

CLU trata da linguagem natural do dia a dia (ex.: "Alexa, acende a luz"), diferente de comandos formais ou específicos. Para a IA entender e agir sobre esse tipo de comando, o modelo se apoia em três componentes:

1. **Declaração (utterance)**: a frase que expressa o que o usuário quer/precisa (ex.: "acende a luz").
2. **Entidade (entity)**: o item específico envolvido — um dispositivo, um objeto (lâmpada, ventilador, geladeira conectada).
3. **Intenção (intent)**: a ação que a frase está pedindo (ligar, consultar previsão do tempo, abrir algo).

Esses três elementos (declaração, entidade, intenção) formam a base de qualquer assistente de voz doméstico ou embarcado. Junto a isso, entra o **reconhecimento e síntese de fala** — a conversão de voz em texto (para entender o comando) e de texto em voz (para responder de forma audível), suportando mais de 60 idiomas no caso do Azure Speech.

Aplicações práticas citadas: acessibilidade (leitura de páginas em voz alta para pessoas com deficiência visual) e segurança/praticidade (ouvir e responder mensagens por voz enquanto dirige, sem tirar as mãos do volante). Em ambos os casos, o ciclo é o mesmo: **fala → texto → processamento de intenção → ação/resposta → texto → fala**.

## Laboratórios práticos

> **Nota**: os laboratórios oficiais originais ("Explore Speech Studio" e "Analyze text with Language Studio") foram atualizados pela Microsoft Learning e hoje usam o **Microsoft Foundry** (`ai.azure.com`), o portal unificado que substituiu o Speech Studio e o Language Studio como ferramentas standalone. Os conceitos e o objetivo de aprendizagem são os mesmos; muda a interface.
>
> - [Get started with text analysis in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/03b-text-analysis.html)
> - [Get started with speech in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html)

### Laboratório 1 — Análise de texto (Language)

1. Criado o projeto **`emerson-formacao-dio`** no Microsoft Foundry (`ai.azure.com`), com recurso próprio (endpoint `emerson-formacao-dio-resource`).
2. Testado o modelo **`gpt-5.6-luna`** no chat playground, com a instrução *"Você é um assistente de IA que analisa e resume textos"*, pedindo o resumo de uma resenha de computador em um único parágrafo — o modelo devolveu um resumo coerente citando preço, especificações e os pontos fracos mencionados no texto original.
3. Usado o serviço **Azure Language — Detecção de Idioma**: o resumo gerado no passo anterior foi identificado como **Portuguese**, com **100% de confiança** (código ISO `pt`, script `Latin`).
4. Usado o serviço **Azure Language — Redação de PII de Documento**: em vez de um texto simples, foi testada a redação sobre um **documento** (relatório fictício com nomes, endereços, telefones, e-mails, CPF/SSN e números de cartão de crédito) — o serviço identificou e mascarou automaticamente todos os campos sensíveis, mantendo a estrutura do documento legível.

📸 Prints em [`images/`](images): [`01-foundry-projeto-criado.png`](images/01-foundry-projeto-criado.png), [`02-chat-resumo-texto.png`](images/02-chat-resumo-texto.png), [`03-deteccao-idioma.png`](images/03-deteccao-idioma.png), [`04-pii-redaction.png`](images/04-pii-redaction.png).

### Laboratório 2 — Fala (Speech / Voice Live)

1. Criado o agente **`speech-agent`** (modelo `gpt-5`), com as instruções: *"You are an AI agent that provides information about AI and related topics. You answer questions concisely and precisely. Always respond in Brazilian Portuguese."*
2. Habilitado o **Modo de serviço de voz**, configurando: reconhecimento de fala pelo **Azure Speech**, idioma com **detecção automática**, e voz de saída **Ava Dragon HD Latest** (feminina).
3. Iniciada uma sessão de fala clicando em **Iniciar** — o agente entrou em estado **"Ouvindo…"**, capturando o áudio do microfone.
4. Testada a conversa por voz: perguntado sobre o teste do Microsoft Foundry e como a IA detecta a voz, e o que o agente poderia ajudar. O agente respondeu em português, listando capacidades (responder perguntas sobre IA, resumir/traduzir textos, extrair informações de áudio, gerar código de integração, explicar segurança/PII) e sugeriu um mini-demo por voz.
5. Ao encerrar, a transcrição da sessão (identificada por um **Chat session ID**) ficou disponível na tela, com a pergunta e a resposta completa em texto.

📸 Prints em [`images/`](images): [`05-speech-agent-criado.png`](images/05-speech-agent-criado.png), [`06-modo-voz-config.png`](images/06-modo-voz-config.png), [`07-sessao-fala.png`](images/07-sessao-fala.png), [`08-transcricao-conversa.png`](images/08-transcricao-conversa.png).

## Principais insights

- **LLM genérico vs. serviço especializado**: um modelo de propósito geral (como `gpt-5-mini`) já resolve bem tarefas como resumir texto ou responder perguntas abertas, mas serviços especializados do Azure Language (detecção de idioma, PII) entregam resultados **estruturados e determinísticos** — mais previsíveis para uso em pipelines automatizados, onde não se quer variação de resposta a cada execução.
- **PII redaction é sensível ao contexto**: o serviço reconhece uma lista extensa de categorias (nomes, e-mails, telefones, endereços), mas vale sempre revisar manualmente a saída em cenários reais de compliance — falso negativo em dado pessoal é um risco de verdade.
- **Voice Live tem uma pequena latência perceptível** entre o fim da fala do usuário e o início da resposta (estado "Processing…" no meio de "Listening…" e "Speaking…"), mas geralmente rápida o suficiente para não quebrar o fluxo da conversa.
- **A migração para o Microsoft Foundry** unificou o que antes eram ferramentas separadas (Speech Studio, Language Studio, Bot Framework) em um único portal orientado a "projetos" e "agentes" — reflete a tendência da indústria de tratar cada capacidade de IA (fala, texto, visão) como um componente plugável dentro de um agente, em vez de produtos isolados.

## Limpeza de recursos

Ao final dos laboratórios, os recursos criados no grupo de recursos do Azure (Foundry resource, deployments de modelo) foram removidos via **Portal Azure → Grupos de recursos → Excluir grupo de recursos**, para evitar custos desnecessários.

## Referências

- [Get started with text analysis in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/03b-text-analysis.html)
- [Get started with speech in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html)
- [Azure AI Language — visão geral](https://learn.microsoft.com/azure/ai-services/language-service/overview)
- [Azure AI Speech — visão geral](https://learn.microsoft.com/azure/ai-services/speech-service/overview)
- [Microsoft Foundry — documentação](https://learn.microsoft.com/azure/ai-foundry/)
