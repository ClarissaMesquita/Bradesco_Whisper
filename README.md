# Bradesco_Whisper
AI Voice Assistant | Python | OpenAI Whisper (STT) | ChatGPT API (GPT-4) | Google Text-to-Speech (gTTS). Projeto de automação e conversação multi-idioma.
Link: https://colab.research.google.com/drive/1mIFV8kBvosp_tg9v6pGQiQlq25ZSZI9p?usp=sharing

🚀 Personalizações e Melhorias do Projeto

Neste desafio de projeto, além de replicar a estrutura base proposta pela DIO, busquei explorar as configurações das bibliotecas para criar uma experiência de usuário mais específica e eficiente. Abaixo, detalho as modificações realizadas:

🧠 1. Personalidade do Assistente (Prompt de Sistema)
No código original, o ChatGPT recebe apenas a transcrição do áudio. Para tornar a interação mais dinâmica, utilizei o System Prompt na API de ChatCompletion da OpenAI:
 * Contextualização: Configurei uma "persona" para o modelo, definindo um tom de voz específico (ex: um assistente técnico ou um tutor de estudos) antes de enviar a pergunta do usuário.
 * Melhoria na Resposta: Isso garante que o modelo não apenas responda ao texto, mas mantenha uma consistência de caráter em todas as interações.
 * 
👂 2. Ajuste de Precisão no Whisper (Speech-to-Text)
O projeto utiliza o modelo Whisper da OpenAI para transformar fala em texto. Realizei testes com diferentes variações do modelo:
 * Escolha do Modelo: Em vez de utilizar apenas o padrão, avaliei o uso dos modelos base ou medium para encontrar o melhor equilíbrio entre velocidade de processamento no Google Colab e precisão da transcrição.
 * Parâmetros Técnicos: Ajustei o parâmetro fp16=False para garantir a compatibilidade e estabilidade da execução dentro do ambiente de nuvem.
🎙️ 3. Refinamento da Síntese de Voz (gTTS)
Para a etapa de Text-to-Speech, utilizei a biblioteca gTTS (Google Text-To-Speech):
 * Controle de Idioma: Garanti que a resposta sintetizada seguisse rigorosamente o idioma detectado na entrada (lang=language), evitando sotaques artificiais em conversas multi-idiomas.
 * Velocidade de Fala: Manipulei o parâmetro slow para ajustar a cadência da voz, tornando a resposta mais natural para o ouvido humano.
🛠️ Tecnologias Utilizadas
 * Python: Linguagem base do projeto.
 * OpenAI Whisper: Transcrição de áudio de alta precisão.
 * OpenAI GPT-4: Motor de inteligência artificial para geração de respostas.
 * gTTS: Conversão de texto em fala com suporte a múltiplos idiomas.
 * Google Colab: Ambiente de desenvolvimento e execução em nuvem.
