# Oi, eu sou o Gabriel

Eu resolvo problema de negócio com sistema. Sento junto com quem toca a empresa, vejo onde o dia está sendo desperdiçado
(ou onde o dinheiro está escapando) e coloco alguma coisa rodando pra resolver. Não é protótipo bonito pra apresentação:
é robô vendendo de madrugada, painel que o dono abre no celular, servidor que não cai mais.

Lá fora chamam isso de **Forward Deployed Engineer**. Eu chamo de fazer funcionar. Pra isso eu mexo em tudo que precisar:
backend, Linux, celular, banco de dados, engenharia reversa, IA, site. Se o problema está lá, eu vou até lá.

São Paulo, Brasil · [dozsantos.com](https://dozsantos.com) · [LinkedIn](https://www.linkedin.com/in/dozsantos) · [Instagram @odozsantos](https://www.instagram.com/odozsantos) · gabriel@dozsantos.com

Em números: esta conta eu comecei a usar em junho de 2026; antes disso eu trabalhava em outra conta do GitHub. Somando
as duas, foram **mais de 15 mil commits no último ano**. Aqui são **mais de 80 repositórios**, quase todos privados,
porque é código de cliente e de sistema em produção. Só em dezembro, até o dia 14, foram 745 commits em 18 projetos
diferentes. Os que dá pra abrir estão aqui embaixo, e vou abrindo mais conforme separo o que é de cliente.

---

## Fluência em IA

Trabalho com IA agêntica desde dezembro de 2025, todo dia, e não como curiosidade: é assim que eu construo e é o que roda nos sistemas que
eu entrego. Uso o modelo certo pra cada tarefa, com o custo na ponta do lápis.

- **Agentes de código:** Claude Code é minha ferramenta principal, junto com Codex, Gemini (Antigravity), OpenCode e
  DeepSeek. Oriento vários agentes em paralelo, com um verificador cético revisando o trabalho dos outros antes de
  qualquer coisa ir pra produção.
- **Agentes autônomos:** Hermes Agent rodando no meu servidor como assistente pelo Telegram (com memória, tarefas
  agendadas e acesso às ferramentas), além de OpenBot e Grok.
- **Modelos por API:** Anthropic (Opus, Sonnet, Haiku), OpenAI, Gemini/Vertex e Cloudflare Workers AI. Faço roteamento
  por custo (o barato faz o volume, o caro decide), cache de prompt e um painel que mostra o gasto de cada serviço.
- **Voz, imagem e vídeo:** Whisper large-v3 em GPU, voz clonada (ElevenLabs, Fish Audio e um modelo local), geração e
  edição de imagem (FLUX, Gemini, GPT Image), vídeo com IA no Kling, no Higgsfield (Seedance) e no Google Flow (Veo,
  troca de personagem com Omni) e pipeline de vídeo inteiro automatizado.
- **Agentes em produção, com ferramentas de verdade:** eles mexem em WhatsApp, Instagram, navegador (pelo protocolo de
  depuração do Chrome), celular (adb), planilha, banco de dados e servidor. MCP rodando local, auditado antes de ligar.
- **Segurança de agente:** sei fazer jailbreak e prompt injection, então sei onde travar. Agente que fala com cliente
  tem limite de ação, aprovação humana onde o erro custa caro e registro de tudo que fez.

## Arquitetura de software

O que sustenta tudo isso é arquitetura pensada pra não cair e pra dar pra mexer depois.

- **Sistemas orientados a evento:** webhooks, filas com lease, idempotência e deduplicação, retry com backoff e
  dead letter. Mensagem não se perde quando algo cai no meio do caminho.
- **Observabilidade desde o começo:** métricas, logs estruturados, telemetria fora da máquina e alerta antes do
  cliente perceber.
- **Infra como código e deploy seguro:** serviços e timers no systemd, Docker Compose, túnel Cloudflare na frente,
  homologação antes de produção e backup do banco antes de qualquer migração.
- **Dados:** Postgres, Redis e SQLite, cada um onde faz sentido, com isolamento entre serviços e segredo fora do código.
- **Qualidade:** testes automatizados, CI no GitHub Actions e revisão de código, inclusive feita por agentes.
- **Modernização:** quebro sistema legado em partes, migro aos poucos e mantenho a regra de negócio funcionando
  durante a troca (Delphi pra JavaScript, depois Go e Rust).

## Vendas no automático

O que eu mais gosto de construir. Esse nasceu porque prospectar cliente pra site estava comendo meu dia inteiro, então
eu fiz um **vendedor que trabalha sozinho, 24 horas**: ele procura pequenos negócios que ainda
não têm site, estuda cada um, monta uma prévia do site da própria empresa, chama o dono no WhatsApp com uma abordagem
pessoal, responde as dúvidas e conduz até o fechamento. Ninguém precisa ficar prospectando o dia inteiro.

O detalhe de que mais me orgulho: **eu dei um celular de verdade pro agente.** Em vez de API ou WhatsApp Web, ele usa
o app do WhatsApp num Android só dele, comandado pela rede. Abre a conversa, digita palavra por palavra, manda texto e
vídeo, lê as respostas na tela e filtra as não lidas. Alterna entre dois números no mesmo aparelho e se reconecta
sozinho se o celular mudar de IP. Pro WhatsApp, quem está do outro lado é uma pessoa mexendo no celular, no ritmo de
uma pessoa. Por isso a automação não é detectada.

Junto disso vieram outras peças de venda:
- **Automação de Direct do Instagram própria**: cansei de pagar ManyChat, pra mim e pros clientes, e fiz o meu. Quem
  comenta a palavra-chave no post recebe a
  mensagem com o link em segundos, passa por um fluxo de perguntas e chega quente no atendimento. Tem painel com login
  pra cada cliente.
- **Olheiro de tráfego pago**: acompanha a conta de anúncios a cada 10 minutos e registra tudo que a agência muda. No
  primeiro dia achou leads pagos que nunca chegavam no WhatsApp, porque a campanha tinha mudado pra formulário.

## Atendimento e mensagens

- **[Porteiro](https://github.com/Dozsantoz/porteiro)**: todos os robôs mandam mensagem pela mesma fila, com prioridade e
  ritmo controlado. Nada de número bloqueado por excesso, nada de mensagem perdida quando algo cai.
- **Recepcionista do número de cobranças**: o cliente respondia o aviso de cobrança e ninguém lia. Agora o responsável
  fica sabendo na hora.
- **Vigia de pagamentos**: pagamentos de vários negócios caíam na mesma conta. Ele separa de quem é cada um e avisa só
  quem precisa saber.

## Sites e e-commerce

Mais de 180 sites construídos, de hotel e restaurante a escola de inglês, corretora de seguros, oficina,
certificadora e igreja, além de lojas virtuais. Também faço site sob medida que conversa com o resto da operação:
formulário que cai direto no WhatsApp, painel do cliente, integração com pagamento.

## Celular no controle total

Celular, pra mim, é mais uma máquina pra automatizar. Já transformei um Android parado em servidor (Linux rodando
dentro dele), e controlo celular 100% por comando: abrir app, postar story com adesivo, mandar mensagem no Direct uma a
uma com o texto certo, ler a tela, usar a câmera. Tudo o que a API oficial não deixa fazer, o celular faz.

## Servidores, Linux e otimização

A infraestrutura que eu mantenho hoje, tudo administrado por mim:
- **Três servidores de home lab** em casa, rodando dezenas de serviços 24/7: bancos, robôs, render de vídeo, IA.
- **VPS na Hostinger** e **quatro máquinas virtuais na Oracle Cloud** (robôs leves, monitoramento, sites
  espelhados e app de cliente), ligadas com o home lab numa rede privada
  (Tailscale), com túnel Cloudflare na frente e monitor externo que avisa no Telegram quando algo cai.
- **Hospedagem compartilhada** com os sites dos clientes, e-mail e domínio, do DNS ao certificado.
- **Máquinas virtuais com QEMU/KVM**, inclusive com disco criptografado, pra isolar trabalho pesado do resto.
- Sei onde cada coisa deve morar: banco e serviço vivo no SSD, mídia e arquivo no HD, backup fora da máquina.
- **[caixa-preta](https://github.com/Dozsantoz/caixa-preta)** e **[trava-global](https://github.com/Dozsantoz/trava-global)**
  nasceram de um servidor que caía seco, sem deixar log nenhum (a história está ali embaixo).
- **Fazer coisa rodar no Linux** que "só roda no Windows": jogos, ferramentas, programas inteiros. E **portar sistema de
  Windows pra Linux** quando vale a pena.
- Otimização com método: meço antes, mexo numa coisa só, meço depois na mesma carga. Exemplo: troquei o encode de vídeo
  do servidor pra aceleração por hardware e ficou 3,2× mais rápido.

## Hardware, drivers e aparelhos

Quando o fabricante não entrega, eu faço.
- **[Driver de vídeo aberto na marra](https://github.com/Dozsantoz/sm768-linux)**: meu adaptador USB→HDMI rodava a 120 Hz
  com cara de 60 no Linux, e o driver do fabricante é fechado. Abri o binário no Ghidra, achei a espera ativa que
  travava tudo e corrigi o driver em memória, sem mexer no arquivo original. Saiu de ~96 quadros irregulares pra 87,8
  estáveis (desvio de 2,3 ms pra 0,3 ms), com a CPU caindo de ~190% pra ~120% e o notebook 20 °C mais frio. Uso todo dia.
- **O sistema da minha TV**: tela inicial própria, só com o que eu uso, e a TV limpa e rápida, controlada também pelo
  computador.
- **Aparelhos Bluetooth por dentro**: no momento estou destrinchando um intercomunicador de moto (chip, firmware e
  canal de configuração) pra fazer ele fazer o que o app oficial não faz.

## Jogos multiplayer

Montei um [servidor autoritativo em Godot 4](https://github.com/Dozsantoz/godot-mmo-aoi) pra responder uma pergunta
que todo jogo online enfrenta: o que acontece quando 300 jogadores param na mesma praça? Liguei uma otimização de cada
vez, na mesma cena, com 300 clientes simulados, e medi tudo. A versão ingênua (JSON, uma mensagem por jogador) mal
passava de 2 ticks por segundo. Com lote, protocolo binário, área de interesse, frequência por distância, delta e um
canal por célula do mapa, o servidor segura 20 ticks por segundo mandando 117 vezes menos dados pra cada jogador.
No meio do caminho a área de interesse calculada por cliente virou o novo gargalo, e foi o próprio teste que mostrou.

## Engenharia reversa e segurança

Gosto de entender como as coisas funcionam por dentro, principalmente quando não tem documentação nenhuma.
- **Engenharia reversa de sistemas**: ler o que o programa manda pela rede, entender o protocolo, achar o que ele guarda
  e integrar com ele mesmo sem API.
- **Jogos**: mods, automação e engenharia reversa do cliente. Saber como um bot ou um cheat funciona por dentro é
  exatamente o que você precisa pra proteger um jogo contra eles.
- **Segurança ofensiva**: olho pra um sistema do jeito que um invasor olharia, acho a brecha e mostro como fechar.

## Modernização de sistemas antigos

Sistema legado não precisa ser jogado fora. Já levei sistema em **Delphi para JavaScript** e depois para **Go e Rust**,
mantendo a regra de negócio que a empresa usava há anos e ganhando velocidade, manutenção e a chance de rodar em qualquer
lugar.

## Manipulação de IA

Passo muito tempo testando o limite dos modelos: **jailbreak, prompt injection** e fazer a IA sair do roteiro.
Não é por diversão (tá, um pouco é): quem sabe quebrar um agente é quem sabe proteger o seu. Os agentes que eu coloco
em produção falam com cliente de verdade, então têm trava contra isso desde o primeiro dia.

## Conteúdo no automático

- **Faro, minha marca pessoal no piloto automático.** Eu queria aparecer nas redes sem passar horas pensando em post.
  O Faro acompanha o que está em alta na minha bolha, escreve no meu tom, publica no X quatro vezes por dia, monta
  carrossel pro Instagram e post pro LinkedIn, responde quem interage e mede o que funcionou. Quando eu recuso um post,
  ele aprende o porquê e ajusta o próprio guia.
- **Palco da Bíblia: mais de 1 milhão de visualizações.** Um perfil de vídeos bíblicos feito de ponta a ponta por um agente
  autônomo: ele escolhe o tema, escreve o roteiro, gera o vídeo com voz, um revisor aprova e ele publica dezenas de vezes
  por dia nos horários que rendem mais. O melhor vídeo passou de 200 mil views.
- **Fábrica de canais dark no YouTube.** Um sistema rodando no meu servidor que pesquisa nicho, escreve roteiro, narra,
  monta o vídeo e publica sozinho. Já soltou 90 vídeos.
- **Gerador de posts no padrão de cada marca**, com um verificador automático e aprovação humana antes de publicar.
- **Vídeos de treinamento que se fazem sozinhos**: o script usa o sistema, grava a tela, narra com voz clonada
  sincronizada à legenda e renderiza em duas máquinas.

## Ferramentas que fiz pra mim

Quase tudo aqui começou do mesmo jeito: cansei de pagar por alguma coisa ou de depender dela.
- **[Gravador de reunião](https://github.com/Dozsantoz/gravar-reuniao)**: eu não queria pagar app de reunião com IA todo
  mês. Um botão grava a tela, o meu microfone e o som do computador (a voz de quem está do outro lado), até em monitor
  ligado por adaptador USB, onde os gravadores comuns não enxergam nada. Depois transcreve e vira ata.
- **[Meu próprio "Spotify"](https://github.com/Dozsantoz/santossound)**: cansei de pagar streaming de música. App Android
  meu, com servidor em casa.
- **[Claude Code pelo Telegram](https://github.com/Dozsantoz/claude-telegram)**: queria mandar o agente do meu computador
  trabalhar enquanto eu estava na rua, inclusive por áudio.
- **Painel de gasto de IA**: eu não sabia quanto cada serviço consumia e tinha medo de estourar o limite no meio da
  semana. Agora mostra tudo, com previsão e alerta.
- **Transcrição em GPU**: sai de graça numa GPU na nuvem, cai pro meu servidor se ela não estiver disponível.

---

## Problemas difíceis que já resolvi

**O servidor que caía sem deixar rastro.** De 13 vezes que ligou, 12 terminaram em queda seca. Montei uma caixa-preta
que manda os sinais vitais pra fora a cada minuto. Na queda seguinte a resposta apareceu: um job pesado levava o load de
4 pra 35 em 3 minutos. Isolei a carga sem desligar nenhum serviço. A queda seguinte foi com a máquina parada, mas a CPU a
97 °C: era calor. Troquei a pasta térmica e medi de novo: de 69–87 °C pra 50 °C. Nunca mais caiu.

**WhatsApp parado há 31 horas com tudo dizendo "conectado".** O banco por trás da API reiniciava em loop por causa de um
arquivo cortado numa queda de energia. Achei pelo log, consertei em 2 minutos sem perder a fila e coloquei um alarme
pra isso nunca mais passar batido.

**O número que estava online e não recebia nada.** As chaves de criptografia da sessão tinham saído de sincronia.
Descobri comparando a última mensagem gravada com uma cópia independente, e o conserto virou um comando só.

**Lead pago sumindo no caminho.** A campanha mudou pra formulário e esses contatos não chegavam no atendimento. O olheiro
pegou no primeiro dia.

## Projetos abertos

- [**godot-mmo-aoi**](https://github.com/Dozsantoz/godot-mmo-aoi): 300 jogadores na mesma praça em Godot 4, com teste de carga e cada otimização de rede medida separada. 117× menos banda por jogador mantendo 20 ticks/s.
- [**sm768-linux**](https://github.com/Dozsantoz/sm768-linux): adaptador USB→HDMI liso no Linux, com engenharia reversa do driver fechado do fabricante.
- [**gravar-reuniao**](https://github.com/Dozsantoz/gravar-reuniao): um botão grava tela, microfone e o som do computador, até em monitor por adaptador USB.
- [**rtl8821ce-fix**](https://github.com/Dozsantoz/rtl8821ce-fix): Wi-Fi Realtek lento e instável no Linux, diagnóstico e dois patches de driver.
- [**caixa-preta**](https://github.com/Dozsantoz/caixa-preta): sinais vitais do servidor a cada minuto, fora da máquina, e alerta no Telegram em 2 a 3 min.
- [**trava-global**](https://github.com/Dozsantoz/trava-global): um job pesado por vez, limites por serviço e medição antes e depois.
- [**porteiro**](https://github.com/Dozsantoz/porteiro): fila de mensagens com prioridade, ritmo e entrega garantida (24 testes).
- [**claude-telegram**](https://github.com/Dozsantoz/claude-telegram): converse com o Claude Code do seu computador pelo Telegram, inclusive por áudio.
- [**santossound**](https://github.com/Dozsantoz/santossound): meu próprio "Spotify", app Android em Kotlin com servidor self-hosted.

## Com o que eu trabalho

Python, Go, Rust, JavaScript, Kotlin, Delphi (os antigos também), Godot 4 · Linux, Docker, systemd, Postgres, Redis,
SQLite · WhatsApp e Instagram por API e sem API · Claude, OpenAI e Whisper · Android por adb · Meta e Google Ads.
