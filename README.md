# Trilha de Fala

App de aprendizado de inglês com **repetição espaçada** e **prática de fala real**, em vez de flashcards genéricos. Produto próprio, em produção, que desenvolvo sozinho do banco de dados à tela.

Site: https://trilhadefalaapp.com.br

*O código-fonte do produto é privado. Este repositório documenta a arquitetura e as funcionalidades.*

## Telas

![Trilha de Fala: tela de decks e meta diária](trilha-decks.png)

### Outro projeto: sistema de delivery (código privado)

![Cardápio online do delivery](delivery-loja.png)

![Painel de gestão de pedidos do delivery](delivery-painel.png)

## Para quem é

Quem já tem base de inglês (nível intermediário ou avançado) e quer praticar fala, escuta, escrita e leitura com conteúdo real, como vídeos, músicas e textos.

## Funcionalidades

- Estudo em 4 estágios (Ouvindo, Lembrando, Reconhecendo, Escrevendo) com lógica baseada em SM-2, a mesma família do Anki
- Modo Livre configurável: múltipla escolha, escrever, só ouvir e avanço automático
- Shadowing: leitura contínua de PDF, MP3 e MP4 com destaque de palavra, gravação de voz e ditado
- Contrações informais da fala real (gonna, wanna, gotta, kinda e outras) com opção de ligar e desligar
- Tradução de palavra ou trecho com áudio de pronúncia
- Criação de decks a partir de vídeo, áudio ou lista: o sistema transcreve, gera os cards e entrega pronto para estudar
- Divisor de arquivo para cortar mídia longa
- Login por e-mail e senha ou Google, com verificação de e-mail
- Limite mensal de processamento por conta, validado antes de gastar com transcrição e IA
- Assinatura com Pix e cartão via Mercado Pago

## Arquitetura

- **Frontend:** React, publicado na Vercel
- **Backend:** Node.js com Fastify e Prisma, publicado na Render
- **Banco de dados:** PostgreSQL (Neon)
- **Armazenamento de mídia:** Cloudflare R2
- **Pipeline de conteúdo:** Python, com Whisper para transcrição, Gemini para gerar os cards e edge-tts para voz sintética

Fluxo de criação de deck: upload do arquivo, checagem do limite da conta, transcrição, geração dos cards (frase, tradução, fonética, dica de uso e variações para múltipla escolha) e publicação no deck do usuário.

## Qualidade

- 133 testes automatizados em 17 arquivos (node --test), incluindo a lógica de repetição espaçada
- Autenticação com JWT e senha com hash
- CORS restrito, limite de tentativas no login e política de privacidade e termos de uso (LGPD)
- Rotas internas protegidas por chave de API

## Autor

Saulo Esteves, desenvolvedor Full Stack em Curitiba.

- LinkedIn: https://www.linkedin.com/in/saulo-esteves-dev/
- GitHub: https://github.com/saulo2024
