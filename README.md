# Bugio Deck

Launcher para Windows que reúne várias contas do [PokeIdle](https://pokeidle.io/app) em uma janela. Cada conta tem sua própria sessão, então você pode acompanhar as hunts das alts, jogar na principal e abrir lives da Twitch ou da Kick pelo mesmo painel.

**[Baixar a versão mais recente para Windows x64](https://github.com/gugacoretao/bugio-deck-atualizacoes/releases/latest)** · [Ver todas as versões](https://github.com/gugacoretao/bugio-deck-atualizacoes/releases)

## Primeiros passos

1. Na página da versão, abra **Assets** e baixe o arquivo `BugioDeck-<versão>-win-x64.exe`. Abra o executável.
2. Em **Contas PokeIdle**, clique em **+ Conta**, dê um nome ao perfil e entre pelo formulário do jogo. Repita para cada conta que quiser adicionar.
3. Escolha **Colunas** ou **Grade** para acompanhar as contas juntas. Clique em uma conta em **Meus jogos** para colocá-la em **Foco** e aproveitar toda a área central.

A edição atual inclui o runtime .NET e usa o Microsoft Edge WebView2 para abrir as sessões. Se o Windows pedir esse componente, use o [instalador oficial do WebView2](https://developer.microsoft.com/microsoft-edge/webview2/#download-section).

## Contas e desempenho

- **Painel leve** mantém as sessões abertas e mostra os cartões no lugar das telas do jogo. Em **Ultra nas alts**, as contas secundárias usam o modo Ultra Economia nativo do PokeIdle enquanto você joga na principal.
- Os cartões e a lista **Meus jogos** mostram a RAM estimada por conta. O **Relatório** reúne a CPU, a memória e o tempo das sessões.
- Em **Configurações**, ajuste o limite de FPS do mapa, escolha o tema **Roxo** ou **Preto** e configure o comportamento na bandeja e a restauração das contas.
- No menu **⋯** de cada conta, ajuste som e zoom, recarregue a sessão ou abra o **Diagnóstico de entrada** se o jogo ficar carregando.

## Ferramentas para o jogo

- **Reposição** acompanha pokébolas, poções e revives por conta. Você escolhe quando avisar, quando recomprar, até quanto completar o estoque e quanto ouro reservar. As compras automáticas começam desligadas e são ativadas por treinador.
- **Alertas de captura** avisa quando um Pokémon recém-capturado passa pelo filtro de qualidade ou soma de IVs. Os avisos ficam em **Atividade**.
- O atalho **PvP** dá acesso à fila ranqueada e avisa quando uma partida é encontrada. Em **Votos**, consulte os prazos por conta e abra o link do IdleHub.
- **Extensões** permite configurar **/hunt** e **Rotom Sniper** por conta. Também aceita extensões locais compatíveis com WebView2.

## Twitch e Kick

Em **Canais ao vivo**, entre na plataforma desejada e adicione canais por nome, link ou pela lista de **Canais oficiais** do PokeIdle. Você pode usar o **Perfil geral** ou separar os logins pelo menu **Perfis das lives**.

Use **Organizar lives** para definir prioridades e limites de reprodução. A opção de janela separada mantém a transmissão aberta ao mudar de aba. O saldo depende da reprodução e das regras de cada plataforma. Use a página completa para consultar os pontos e resgatar a recompensa pelo painel do canal. **Só chat** abre apenas a conversa.

## Atualizações

Desde a **1.3.8**, o botão **Configurações → Atualizações → Verificar e atualizar** baixa e verifica o pacote publicado aqui e reinicia o launcher. Quem ainda usa uma versão portátil anterior pode baixar e abrir a versão atual uma vez. As sessões e preferências ficam no perfil local do Windows e são reaproveitadas.

Projeto independente por **gugafavela**.
