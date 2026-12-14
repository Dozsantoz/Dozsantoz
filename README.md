# Gabriel Doz Santos

Construo sistemas para empresas: robôs de venda e atendimento, automações com IA, integrações, sites e a
infraestrutura que mantém tudo isso rodando. O trabalho começa dentro da operação do cliente, entendendo onde ele
perde tempo ou dinheiro, e termina com o sistema em produção e monitorado. Lá fora esse papel tem nome: Forward
Deployed Engineer.

São Paulo, Brasil · [dozsantos.com](https://dozsantos.com) · [LinkedIn](https://www.linkedin.com/in/dozsantos) · [Instagram @odozsantos](https://www.instagram.com/odozsantos) · gabriel@dozsantos.com

Uso esta conta do GitHub desde junho de 2026; antes trabalhava em outra. Somando as duas, foram mais de 15 mil commits
no último ano. Aqui são mais de 80 repositórios, quase todos privados porque são código de cliente ou de sistema em
produção. Em dezembro, até o dia 14, foram 745 commits em 18 projetos. Os que posso abrir estão no fim da página.

---

## IA

Trabalho com IA agêntica desde dezembro de 2025, todos os dias. É com ela que eu desenvolvo e é ela que roda em boa
parte do que eu entrego.

Para escrever código uso principalmente o Claude Code, e também Codex, Gemini (Antigravity), OpenCode e DeepSeek.
Costumo rodar vários agentes em paralelo, com um agente separado revisando o trabalho dos outros antes de ir para
produção. No meu servidor roda o Hermes Agent, que uso como assistente pelo Telegram, com memória e tarefas agendadas.
Também já usei OpenBot e Grok.

Pelas APIs trabalho com Anthropic (Opus, Sonnet e Haiku), OpenAI, Gemini/Vertex e Cloudflare Workers AI. Escolho o
modelo pelo custo de cada tarefa: o barato faz o volume e o caro só entra na decisão. Um painel meu mostra quanto cada
serviço gasta.

Em voz, imagem e vídeo: Whisper large-v3 em GPU, voz clonada (ElevenLabs, Fish Audio e um modelo local), imagem com
FLUX, Gemini e GPT Image, e vídeo com Kling, Higgsfield (Seedance) e Google Flow (Veo e Omni).

Os agentes que coloco em produção usam ferramentas de verdade: WhatsApp, Instagram, navegador (pelo protocolo de
depuração do Chrome), celular via adb, planilhas, banco de dados. Uso MCP local e audito cada servidor antes de ligar.

Também estudo o outro lado: jailbreak, prompt injection, formas de tirar um modelo do roteiro. É isso que me permite
travar meus próprios agentes. Agente que conversa com cliente tem limite do que pode fazer, aprovação humana onde um
erro sai caro e registro de cada ação.

## Ferramentas e técnicas que domino

Estou sempre em cima do que sai de novo em IA e coloco em uso. O que já sei usar hoje:

- **Modelos e agentes de ponta:** Claude (Opus, Sonnet, Fable 5.2, apps instaláveis, Claude Docs, skills e o trabalho
  com contexto longo), GPT-6.3 Astra, Codex com verificação visual, Gemini e Antigravity, MiniMax com contexto de 1
  milhão de tokens, e o Muse da Meta, tanto o agente para negócios no Instagram e WhatsApp quanto o modelo por API.
- **IA local:** modelos rodando na própria máquina, dos pequenos aos MoE como o Qwen 4 35B-A3B, para quando o dado não
  pode sair de casa ou o custo de API não compensa.
- **Orquestração:** n8n (fluxos que não gastam IA onde não precisa e agentes rodando em VPS), orquestradores de vários
  agentes em terminal, fábrica de software com agentes, agentes que trabalham 24 horas, e a diferença entre melhorar o
  modelo e melhorar o harness em volta dele.
- **Imagem e vídeo com IA:** Nano Banana, Dreamina, Higgsfield com Remotion para animação, Google Flow, Kling,
  Seedance, Genjutsu para apresentador virtual, Freebeat para trilha e clipe, motion design com IA e landing pages
  cinematográficas.
- **Produto e negócio:** construir e lançar app e SaaS, onboarding e conversão, vender IA para empresa tradicional,
  máquina de conteúdo para SEO, canais dark e operação de agência.

## Tecnologias

Escolho a ferramenta pelo problema. Já trabalhei com:

- **Linguagens:** Python, JavaScript, TypeScript, Go, Rust, Java, PHP, Kotlin, C, C#, Bash, SQL, Delphi, GDScript.
- **Web e backend:** Node.js, Next.js, React, Vue, Express, NestJS, FastAPI, Flask, Django, Laravel, WordPress,
  Tailwind, REST, GraphQL, WebSocket, webhooks.
- **Mobile e desktop:** Android (Kotlin e Jetpack Compose), React Native, PWA, GTK4, Qt.
- **Jogos:** Godot 4, Unity, servidores multiplayer próprios.
- **Bancos e filas:** PostgreSQL, MySQL, SQLite, Redis, MongoDB, Supabase, Firebase, filas próprias e Temporal.
- **Infra e nuvem:** Linux, Docker, Docker Compose, systemd, Nginx, QEMU/KVM, Oracle Cloud, Google Cloud, Hostinger,
  Cloudflare (DNS, túneis, Workers), Tailscale, GitHub Actions.
- **Automação e integrações:** n8n, Playwright, Puppeteer, Chrome DevTools Protocol, adb, Evolution API, WAHA,
  API oficial do WhatsApp, Instagram Graph API, Meta Ads, Google Ads, GA4, gateways de pagamento e assinatura eletrônica.
- **IA:** Claude, OpenAI, Gemini, MiniMax, DeepSeek, Whisper, modelos locais, MCP, embeddings e RAG.
- **Engenharia reversa:** Ghidra, análise de protocolo de rede, DKMS e drivers de kernel.

## Arquitetura

Os sistemas que eu monto seguem algumas regras. A comunicação é por evento (webhooks e filas com lease), com
idempotência, deduplicação e retry com backoff, para nenhuma mensagem se perder se algo cair no meio. Métricas, logs e
alertas entram desde o primeiro dia. O deploy passa por homologação antes de produção, e o banco ganha backup antes de
qualquer migração. Cada serviço tem seu usuário, seus limites e seus segredos fora do código. Uso Postgres, Redis ou
SQLite conforme o caso, testes automatizados e CI no GitHub Actions.

Também modernizo sistemas antigos. Já migrei um sistema de Delphi para JavaScript e depois para Go e Rust, aos poucos,
sem parar a regra de negócio que a empresa usava havia anos.

## O que está rodando hoje

Só no servidor principal do home lab são 31 containers, 22 serviços contínuos e 104 rotinas agendadas, fora o que
roda na VPS e nas VMs da nuvem. Tudo isso fui eu que montei e mantenho.

Plataformas que hospedo em vez de pagar assinatura: Postiz (agendador de posts de todos os clientes, com Temporal por
trás), n8n, Evolution API e WAHA para WhatsApp, Umami para analytics dos sites, um "ManyChat" próprio, o quadro de
produção da agência (feito por mim, no lugar do Trello), app de finanças e painéis de status.

Vendas e prospecção: o vendedor autônomo, dividido em onze etapas que rodam sozinhas (captar, investigar, preparar o
site, abordar, conversar, ouvir, olhar o Instagram do lead, contrato, pós-venda, relatório e um laboratório semanal que
revisa o que funcionou). Também um captador de leads e um radar que procura clientes no exterior para edição de vídeo e
responde por e-mail.

Operação da agência: um agente que monta a agenda semanal de artes de cada cliente, um pauteiro com um pesquisador
semanal de concorrentes e assuntos em alta, entrega automática no quadro de produção, legendas automáticas nos posts
agendados, vigia da fila de publicação, cobrança automática de prazos da equipe com placar, alerta de saldo de anúncio
acabando, de token da Meta vencendo e de domínio perto de expirar, e o monitor de tráfego pago.

Atendimento: a fila única de mensagens, o monitor do número de cobranças, lembrete de consulta na véspera para clínica,
avisos automáticos para uma igreja, boletim diário para cliente, robô de estoque num grupo de WhatsApp de uma loja, um bot
de triagem, um bot de atendimento para consultório de psicologia, resumo diário das conversas de WhatsApp e rastreio de
encomendas.

Infraestrutura: backup automático do WhatsApp, do agendador, do CRM, da VPS e do servidor, indo para fora da máquina;
caixa-preta e vigia do servidor; troca automática de internet quando o cabo cai; alerta de bateria; espelho dos sites na
nuvem; e um mapa da infraestrutura que se atualiza sozinho.

Pessoal: o Faro, um agente de espanhol com repetição espaçada, um agente que procura vaga no exterior e outro que
cataloga tudo que eu salvo no Instagram.

## Vendas

O projeto de que mais gosto é um vendedor autônomo. Comecei porque prospectar clientes para sites estava ocupando o
meu dia. Ele procura pequenos negócios sem site, estuda cada um, monta uma prévia do site da própria empresa, chama o
dono no WhatsApp com uma mensagem pessoal, responde as dúvidas e leva a conversa até o fechamento.

Ele não usa API nem WhatsApp Web. Ele tem um celular Android só dele, controlado pela rede, e usa o app do WhatsApp
como uma pessoa usaria: abre a conversa, digita palavra por palavra, manda texto e vídeo, lê as respostas na tela e
filtra as não lidas. Troca entre dois números no mesmo aparelho e se reconecta sozinho se o IP do celular mudar. Para o
WhatsApp é uma pessoa no celular, e por isso a automação não é detectada.

Outras peças de venda que construí:

- Uma automação de Direct do Instagram, porque cansei de pagar ManyChat para mim e para clientes. Quem comenta a
  palavra-chave no post recebe a mensagem com o link em segundos e passa por um fluxo de perguntas. Cada cliente tem
  login num painel.
- Um monitor de tráfego pago que lê a conta de anúncios a cada 10 minutos e registra o que a agência mudou. No primeiro
  dia encontrou leads pagos que não chegavam ao WhatsApp porque a campanha tinha passado a usar formulário.

## Atendimento e mensagens

- [Porteiro](https://github.com/Dozsantoz/porteiro): uma fila única por onde todos os robôs mandam mensagem, com
  prioridade e ritmo controlado. Evita bloqueio do número por excesso e não perde mensagem quando algo cai.
- Um monitor do número de cobranças. Clientes respondiam o aviso de cobrança e ninguém lia; agora o responsável é
  avisado na hora.

## Financeiro

As finanças das duas empresas que eu toco, a FLUAgência e a dozsantos, rodam por API. As cobranças saem do gateway de
pagamento, e um serviço escuta os eventos da conta e separa o que é de cada empresa e de cada cliente, mesmo com tudo
caindo na mesma conta. Quando um pagamento entra, o comprovante é registrado e o grupo certo é avisado. Quando atrasa,
o cliente recebe o lembrete pelo WhatsApp, e se ele responder o aviso alguém da equipe fica sabendo na hora. Os
contratos são gerados e enviados para assinatura eletrônica por API, e a assinatura também dispara aviso. Contrato
pessoal e contrato da agência seguem caminhos separados.

## Sites

Mais de 180 sites construídos, para hotel, restaurante, escola de inglês, corretora de seguros, oficina, certificadora,
igreja e lojas virtuais. Quando o site precisa conversar com o resto da operação, faço a integração: formulário que cai
no WhatsApp, painel do cliente, pagamento.

## Celular

Trato celular como mais uma máquina. Tenho um Android antigo funcionando como servidor, com Linux rodando dentro dele, e
controlo celulares inteiramente por comando: abrir apps, postar story com adesivo, mandar Direct um a um, ler a tela,
usar a câmera. Uso isso para tudo que a API oficial não permite.

## Infraestrutura

O que eu administro hoje:

- Três servidores de home lab, com dezenas de serviços rodando 24 horas: bancos, robôs, render de vídeo e IA.
- Uma VPS na Hostinger e quatro máquinas virtuais na Oracle Cloud (robôs leves, monitoramento, sites espelhados e um
  app de cliente), ligadas ao home lab por rede privada (Tailscale), com túnel Cloudflare na frente e um monitor externo
  que avisa no Telegram quando algo cai.
- Hospedagem compartilhada com sites de clientes, e-mail e domínios, do DNS ao certificado.
- Máquinas virtuais com QEMU/KVM, inclusive com disco criptografado, para isolar trabalho pesado.

Coloco banco e serviço ativo em SSD, mídia e arquivo em HD, e backup fora da máquina.

Também faço rodar no Linux programas e jogos feitos para Windows, e porto sistemas de Windows para Linux quando faz
sentido. Otimização eu faço medindo: um número antes, uma mudança, o mesmo número depois, na mesma carga. Um exemplo foi
trocar o encode de vídeo do servidor para aceleração por hardware, que ficou 3,2 vezes mais rápido.

## Hardware e drivers

Meu adaptador USB→HDMI rodava a 120 Hz parecendo 60 no Linux, e o driver do fabricante é fechado. Abri o binário no
Ghidra, encontrei uma espera ativa que segurava os quadros e corrigi o comportamento em memória, sem alterar o arquivo
original. Foi de cerca de 96 quadros por segundo irregulares para 87,8 estáveis, com o desvio entre quadros caindo de
2,3 ms para 0,3 ms, a CPU de cerca de 190% para 120% e o notebook uns 20 °C mais frio. O código está em
[sm768-linux](https://github.com/Dozsantoz/sm768-linux).

Também diagnostiquei e corrigi o Wi-Fi Realtek RTL8821CE no Linux ([rtl8821ce-fix](https://github.com/Dozsantoz/rtl8821ce-fix)),
fiz um sistema próprio para a minha TV (tela inicial só com o que uso, controle pelo computador) e estou fazendo
engenharia reversa de um intercomunicador Bluetooth de moto para configurar o que o app oficial não deixa.

## Jogos multiplayer

Já desenvolvi vários jogos próprios, e passei muito tempo do outro lado também: invadi diversos jogos online, fiz
engenharia reversa dos clientes e criei hacks e bots para eles. Por isso sei como um jogo é atacado e onde ele precisa
ser protegido.

Fiz um [servidor autoritativo em Godot 4](https://github.com/Dozsantoz/godot-mmo-aoi) para medir o que acontece quando
300 jogadores ficam na mesma área. Liguei uma otimização por vez, na mesma cena, com 300 clientes simulados. A versão
ingênua (JSON, uma mensagem por jogador) ficava em 2 ticks por segundo. Com envio em lote, protocolo binário, área de
interesse, frequência por distância, delta e um canal por célula do mapa, o servidor manteve 20 ticks por segundo
mandando 117 vezes menos dados para cada jogador. No meio, o cálculo de área de interesse por jogador virou o novo
gargalo, e o próprio teste mostrou isso.

## Engenharia reversa e segurança

Faço engenharia reversa de sistemas sem documentação: leio o que o programa manda pela rede, entendo o protocolo e
integro com ele sem API. Em jogos, já fiz mods, automação e engenharia reversa do cliente, o que ajuda a entender como
bots e cheats funcionam e como bloquear. Também faço testes de segurança: procuro as brechas de um sistema do jeito que
um atacante procuraria e mostro como fechar.

## Conteúdo automático

- Faro: cuida da minha presença nas redes. Acompanha o que está em alta no meu nicho, escreve no meu tom, publica no X
  quatro vezes por dia, monta carrosséis para o Instagram e posts para o LinkedIn, responde comentários e mede o
  resultado. Quando recuso um post, ele registra o motivo e ajusta o próprio guia.
- Palco da Bíblia: um perfil de vídeos bíblicos feito inteiro por um agente. Ele escolhe o tema, escreve o roteiro,
  gera o vídeo com voz, passa por um revisor e publica várias vezes por dia nos horários que rendem mais. Passou de
  1 milhão de visualizações, e o vídeo mais visto passou de 200 mil.
- Uma fábrica de canais dark no YouTube que pesquisa nicho, escreve, narra, monta e publica os vídeos sozinha. Publicou
  90 vídeos.
- Um gerador de posts no padrão visual de cada cliente, com verificação automática e aprovação humana.
- Vídeos de treinamento gerados por script: ele usa o sistema, grava a tela, narra com voz clonada sincronizada à
  legenda e renderiza em duas máquinas.

## Ferramentas próprias

A maioria nasceu porque eu não queria continuar pagando por alguma coisa.

- [gravar-reuniao](https://github.com/Dozsantoz/gravar-reuniao): grava a tela, o meu microfone e o som do computador
  com um botão, inclusive em monitor ligado por adaptador USB, onde os gravadores comuns não funcionam. Depois a
  gravação é transcrita e vira ata. Fiz para não pagar assinatura de app de reunião.
- [santossound](https://github.com/Dozsantoz/santossound): meu player de música, app Android com servidor em casa, no
  lugar do streaming pago.
- [claude-telegram](https://github.com/Dozsantoz/claude-telegram): para mandar o agente do meu computador trabalhar
  quando estou na rua, inclusive por áudio.
- Um painel de gasto de IA, feito porque eu não sabia quanto cada serviço consumia. Mostra o consumo, a previsão e
  avisa antes de estourar o limite.

---

## Problemas que resolvi

Um servidor caía sem deixar log: 12 de 13 boots terminaram em desligamento seco. Criei a
[caixa-preta](https://github.com/Dozsantoz/caixa-preta), que envia temperatura, carga, memória e o processo mais pesado
para fora da máquina a cada minuto. A queda seguinte mostrou um job pesado levando o load de 4 para 35 em 3 minutos;
isolei essa carga com a [trava-global](https://github.com/Dozsantoz/trava-global) sem desligar serviço nenhum. A outra
queda aconteceu com a máquina parada e a CPU a 97 °C. Era calor. Depois da troca de pasta térmica, a temperatura na
mesma carga foi de 69–87 °C para 50 °C, e o servidor não caiu mais.

Um número de WhatsApp ficou 31 horas sem enviar nada enquanto o sistema mostrava "conectado". O Redis por trás da API
reiniciava em loop por causa de um arquivo cortado numa queda de energia. Encontrei pelo log, reparei o arquivo em 2
minutos sem perder a fila e adicionei um alerta para esse caso.

Outro número aparecia online e não recebia mensagens. As chaves de criptografia da sessão estavam fora de sincronia.
Descobri comparando a última mensagem gravada com uma cópia independente e transformei o reparo em um comando.

## Projetos abertos

- [godot-mmo-aoi](https://github.com/Dozsantoz/godot-mmo-aoi): servidor Godot 4 com 300 jogadores e cada otimização de rede medida.
- [sm768-linux](https://github.com/Dozsantoz/sm768-linux): correção do driver fechado de um adaptador USB→HDMI no Linux.
- [gravar-reuniao](https://github.com/Dozsantoz/gravar-reuniao): gravador de reunião com tela, microfone e som do computador.
- [rtl8821ce-fix](https://github.com/Dozsantoz/rtl8821ce-fix): diagnóstico e patches do Wi-Fi RTL8821CE.
- [caixa-preta](https://github.com/Dozsantoz/caixa-preta): telemetria do servidor fora da máquina e alerta no Telegram.
- [trava-global](https://github.com/Dozsantoz/trava-global): fila global para jobs pesados e limites por serviço.
- [porteiro](https://github.com/Dozsantoz/porteiro): fila de mensagens com prioridade e entrega garantida, com 24 testes.
- [claude-telegram](https://github.com/Dozsantoz/claude-telegram): Claude Code pelo Telegram, com áudio.
- [santossound](https://github.com/Dozsantoz/santossound): player de música self-hosted, Android em Kotlin.
