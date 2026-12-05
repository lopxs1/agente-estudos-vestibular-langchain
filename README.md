# Agente de Estudos para Vestibular com Roteamento de Intenções

Assistente educacional em Python construído com **LangChain** e **Google Gemini**, estruturado com classificação prévia de intenções e *guardrails* de escopo para auxiliar estudantes na preparação para vestibulares (ENEM, FUVEST e similares).

## Arquitetura do Fluxo

- **Classificador de Intenção:** analisa a entrada do usuário e roteia a requisição para uma de três categorias: `ESTUDO`, `SIMULADO` ou `OUTRO`.
- **Explicação Guiada (`ESTUDO`):** responde dúvidas de matérias escolares de forma objetiva, estruturada em tópicos e sempre propondo um exercício prático ao final.
- **Gerador de Simulados (`SIMULADO`):** cria questões contextualizadas no estilo da banca solicitada, acompanhadas de gabarito e dicas de prova.
- **Guardrail de Escopo (`OUTRO`):** bloqueia perguntas fora do domínio educacional com uma resposta padrão, evitando desvios de comportamento do modelo.

## Tecnologias Utilizadas

- Python 3
- LangChain (`langchain`, `langchain-google-genai`)
- Google Gemini (`gemini-2.5-flash`)

## Como Executar

1. Abra o notebook no **Google Colab**.
2. Cadastre sua chave de API nos *Secrets* do Colab com o nome `GOOGLE_API_KEY`.
3. Execute as células para testar o roteador com diferentes perguntas.
