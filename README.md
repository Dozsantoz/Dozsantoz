# Gabriel dos Santos

**Forward Deployed Engineer para negócios.** Entro na operação da empresa, entendo onde ela perde tempo ou dinheiro
e coloco um sistema rodando em produção pra resolver. Não entrego protótipo: entrego o robô, o painel ou a integração
funcionando 24/7, com monitoramento, e acompanho depois.

Por baixo disso tem engenharia de verdade: backend em Python, filas e sistemas em tempo real, Linux em produção,
Docker, Postgres, Redis, IA por API (Claude, OpenAI, Whisper) e Godot 4.

📍 São Paulo, Brasil · 🌐 [dozsantos.com](https://dozsantos.com) · 💼 [LinkedIn](https://www.linkedin.com/in/dozsantos) · 📸 [@odozsantos](https://www.instagram.com/odozsantos) · ✉️ gabriel@dozsantos.com

---

## Sistemas que construí para negócios

Sem nome de cliente. Cada um está (ou esteve) em produção.

| Sistema | O problema do negócio | O que ele faz |
|---|---|---|
| **Vendedor autônomo de sites** | Prospectar pequeno negócio sem site toma o dia inteiro de alguém | Acha empresas sem site, monta uma prévia do site delas, aborda no WhatsApp, responde as dúvidas e conduz até o fechamento, 24/7 |
| **Automação de Direct do Instagram própria** (estilo ManyChat) | Cliente pagava SaaS caro e ainda perdia lead que comentava no post | Comentário com palavra-chave vira DM com botão, fluxo de perguntas, boas-vindas; responde em ~15 s. Painel web com login por cliente |
| **[Porteiro](https://github.com/Dozsantoz/porteiro)**: fila única de mensagens | Vários robôs mandando pelo mesmo número de WhatsApp = risco de bloqueio e mensagem perdida | Fila com prioridade, ritmo controlado, janela de horário, retry e entrega garantida mesmo com queda |
| **Recepcionista do número de cobranças** | Cliente respondia o aviso de cobrança e ninguém lia | Vigia o número o tempo todo e avisa o responsável na hora, com a mensagem e o contexto |
| **Vigia de pagamentos** | Pagamentos de vários negócios caindo na mesma conta do gateway | Recebe o webhook, separa de quem é cada pagamento e avisa só o grupo certo |
| **Olheiro de tráfego pago** | Dono não sabia o que a agência mudava nas campanhas nem se os leads chegavam | Coleta a conta de anúncios a cada 10 min, registra cada mudança com antes e depois, alerta lead parado. No 1º dia achou leads de formulário que nunca chegavam ao WhatsApp |
| **Gerador de posts por marca** | Equipe pequena pra produzir conteúdo de muitos clientes | Gera as peças no padrão visual de cada cliente, com verificador automático e aprovação humana antes de publicar |
| **Vídeos de treinamento automáticos** | Sistema novo sem material de treinamento pros usuários | Grava a tela do sistema por script (Playwright), narra com voz clonada sincronizada à legenda e renderiza em duas máquinas em revezamento |
| **Painel de custo e saúde de IA** | Medo de estourar limite de API no meio da semana sem saber quem gastou | Um painel com o consumo de todos os serviços, previsão, status dos sites, vencimento de domínio e alerta no Telegram |

## Problemas difíceis que resolvi

- **Servidor caindo seco, sem log.** 12 de 13 boots terminavam sem desligamento. Instrumentei com uma
  [caixa-preta](https://github.com/Dozsantoz/caixa-preta) que manda telemetria pra fora a cada minuto. Achei duas causas:
  sobrecarga (load de 4 → 35 em 3 min, 7,8 GB de swap), que isolei com [flock e cgroups](https://github.com/Dozsantoz/trava-global)
  sem desligar serviço, e calor (CPU a 79–97 °C com a máquina parada). Resultado medido na mesma carga: de 69–87 °C pra 50 °C,
  zero throttling, e o servidor parou de cair.
- **WhatsApp parado há 31 h com tudo "conectado".** O Redis por trás da API de WhatsApp reiniciava em loop por um arquivo de
  persistência cortado numa queda. Diagnóstico pelo log, reparo do AOF em 2 minutos sem perder a fila, e a fila ganhou
  métrica de idade pra isso nunca mais passar despercebido.
- **Número "online" que não recebia nada.** As chaves de criptografia da sessão saíram de sincronia e o WhatsApp
  reentregava o mesmo lote que falhava sempre. Detectei comparando, por número, a última mensagem gravada contra uma cópia
  independente, e transformei o reparo num comando de um passo.
- **Lead pago sumindo no caminho.** A campanha trocou pra formulário nativo e esses leads não passavam pelo atendimento
  automático. O olheiro de tráfego pegou no primeiro dia.
- **Encode de vídeo lento no servidor.** Medido: VAAPI 3,2× mais rápido que libx264 no mesmo hardware; o pipeline de vídeo
  e transcrição passou a usar GPU primeiro, com fallback.

## Projetos abertos

- [**caixa-preta**](https://github.com/Dozsantoz/caixa-preta): telemetria por minuto pra fora da máquina e alerta no Telegram em 2–3 min.
- [**trava-global**](https://github.com/Dozsantoz/trava-global): fila global com flock, slices systemd e medição antes e depois.
- [**porteiro**](https://github.com/Dozsantoz/porteiro): fila de saída com prioridade e rate limit, 24 testes.
- [**claude-telegram**](https://github.com/Dozsantoz/claude-telegram): converse com o Claude Code do seu computador pelo Telegram, com áudio transcrito.
- [**santossound**](https://github.com/Dozsantoz/santossound): player de música self-hosted, app Android em Kotlin + Navidrome.

## Stack

**Produto e negócio:** levantamento na operação, automação de atendimento e vendas, tráfego pago (Meta e Google Ads), funil e relatório.
**Backend e tempo real:** Python, filas, WebSocket, APIs REST e webhooks, WhatsApp (API oficial e Evolution), Instagram Graph API.
**Infra:** Linux, systemd e cgroups, Docker, Postgres, Redis, SQLite, Cloudflare Tunnel, monitoramento e alerta.
**IA:** Claude e OpenAI por API, agentes autônomos, Whisper em GPU, voz clonada.
**Jogos:** Godot 4 e GDScript.
