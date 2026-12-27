# Segundo cérebro: Engenharia de Prompts para Desenvolvedores

Projeto do desafio "Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM" (DIO, bootcamp Afya – Agentes de IA para Desenvolvedores).

## Tema e objetivo

**Tema:** engenharia de prompts para desenvolvedores.

**Objetivo (frase escrita antes de abrir a ferramenta):** entender os componentes de um bom prompt e as técnicas de refinamento, para usar LLMs no dia a dia de desenvolvimento com mais precisão e consistência.

## Notebook

Notebook no Gemini Notebook (antigo NotebookLM): https://notebook.google.com/notebook/b1f692f2-602c-4d3b-bfc4-9322d5b3877b

## Fontes e por que confio nelas

| # | Fonte | Tipo | Por que confio |
|---|-------|------|----------------|
| 1 | Google Gemini API – Prompting strategies: https://ai.google.dev/gemini-api/docs/prompting-strategies | Documentação oficial | Publicada pelo próprio Google, com as estratégias recomendadas para o Gemini. |
| 2 | OpenAI – Prompt engineering: https://platform.openai.com/docs/guides/prompt-engineering | Documentação oficial | Guia oficial da OpenAI sobre mensagens, instruções, contexto e exemplos. |
| 3 | Prompt Engineering Guide: https://www.promptingguide.ai/ | Guia de referência aberto | Compilado de técnicas com exemplos e artigos de pesquisa citados. |
| 4 | Anthropic – Prompt engineering overview: https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview | Documentação oficial | Documentação oficial da Anthropic, com boas práticas para o Claude. |
| 5 | Vídeo "Engenharia de Prompt: O Guia Definitivo": https://www.youtube.com/watch?v=1VDcke66TRE | Vídeo | Introduz um método em etapas para estruturar prompts. Usei como complemento às documentações. |

**Critério para entrar:** documentação oficial ou guia de referência, verificado pelo título e pelo acesso ao link antes de adicionar.

**Limite:** não assisti ao vídeo inteiro. Os trechos citados nas respostas vieram do notebook, que os extraiu do vídeo.

## Diretriz de comportamento do notebook

> Comporte-se como um especialista em engenharia de prompts para desenvolvedores. Responda em português, com base apenas nas fontes do notebook, cite a fonte de cada afirmação e diga quando a fonte não cobrir o assunto.

## Perguntas e respostas

**Pergunta 1:** "Quais são os principais componentes de um bom prompt, e quais fontes sustentam cada ponto?"

**Resposta resumida (com as fontes que a sustentam):**

1. **Persona e identidade:** definir o papel ou o estilo que o modelo deve assumir. Sustentado pela OpenAI (seção de identidade na mensagem do desenvolvedor), pelo Google Gemini (definir o papel nas instruções do sistema) e pelo vídeo (o "P" de Persona).
2. **Instrução e tarefa principal:** o comando claro sobre o que fazer. Sustentado pela OpenAI (seção de instruções), pelo Google Gemini (instruções diretas e precisas) e pelo vídeo.
3. **Contexto:** informações de apoio, colocadas antes da pergunta. Sustentado pelo Google Gemini (material de apoio no início do prompt, pergunta no final), pela OpenAI (seção de contexto) e pelo vídeo.
4. **Exemplos (few-shot):** pares de entrada e saída esperada. Sustentado pela OpenAI (seção de exemplos) e pelo vídeo.
5. **Formato de saída e restrições:** estrutura da resposta, com Markdown ou tags XML. Sustentado pela OpenAI (Markdown e XML para delimitar seções), pelo Google Gemini (tags como `<context>` e `<task>`) e pelo vídeo (o "M" de Modelo).
6. **Processo iterativo:** o prompt raramente acerta de primeira, e o refinamento é contínuo. Sustentado pelo Google Gemini, pela OpenAI e pelo vídeo (o "T" de Transformar).

## Materiais

- `materiais/mapa-mental.png`: mapa mental gerado no notebook, com as seis partes acima mais técnicas, erros e riscos, e aplicações práticas.

## Checagem antes da entrega

- [x] Cada resposta acima aponta para a fonte que a sustenta.
- [x] Nenhuma fonte tem dado pessoal.
- [x] O arquivo citado existe e tem conteúdo.
- [x] O notebook está compartilhado por link (acesso: qualquer pessoa com o link).
- [x] O repositório é público, na conta `ClebersonLeduino`.
