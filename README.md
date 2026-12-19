# ViraFlux

**Crie vídeos animados com o seu Claude, sem sair de um app.**
Você conta a ideia. O ViraFlux coloca o seu Claude para trabalhar: roteiro, voz, cenas e render, com barra de progresso até o vídeo pronto para baixar.

> ViraFlux é um app independente e **não é oficial da Anthropic**. Claude é uma marca da Anthropic.

---

## ✨ Novidades da versão 0.2.0

- **✂️ Editar vídeo:** mande um vídeo seu e diga o que quer. O Claude assiste, monta um plano de edição, pergunta se você quer imagens, legenda ou música, e só edita depois que você aprovar.
- **🧍 Personagens e cenários:** converse com o Claude, veja o desenho na hora e guarde o seu personagem para usar em todas as histórias.
- **📎 Seguir referência:** mande uma foto ou um vídeo do seu personagem principal. O vídeo é analisado a 30 quadros por segundo para copiar também os movimentos.
- **🎨 Meu estilo:** nas boas-vindas, você conta o seu estilo e o ViraFlux personaliza o Claude para todos os vídeos.
- **🎙️ Vozes:** escolha a voz da narração e ouça antes. Dá para usar as suas vozes do ElevenLabs com a sua própria chave.
- **⚡ Acelerar:** faz o render ir mais rápido em PCs mais fortes.

---

## ⬇ Baixar

Vá em **[Releases](../../releases/latest)** e baixe o arquivo **`ViraFlux-Instalador-x.x.x.exe`**.

---

## ✅ Antes de instalar, confira

- Computador com **Windows 10 ou 11** (64 bits).
- Uma assinatura paga do **Claude** (Pro ou Max).
- O **Claude Code** instalado. Se você ainda não tem, veja as instruções oficiais em [claude.com/claude-code](https://claude.com/claude-code).
- Cerca de **500 MB livres** no disco. Os vídeos ocupam mais espaço conforme você cria.

---

## 🛡️ "O Windows protegeu o seu PC": é normal

Na primeira vez que você abrir o instalador, o Windows pode mostrar uma **tela azul** assim:

> **O Windows protegeu o seu PC**
> O Microsoft Defender SmartScreen impediu a inicialização de um aplicativo não reconhecido.

**Por que aparece?** O Windows mostra esse aviso para **todo programa novo** que ainda não tem uma "assinatura digital" paga (um certificado que custa caro por ano). Não quer dizer que o arquivo tem vírus, só que o Windows ainda não conhece o programa.

**Como continuar:**
1. Clique em **"Mais informações"** (o texto pequeno embaixo da mensagem).
2. Vai aparecer o botão **"Executar assim mesmo"**. Clique nele.

**Outros avisos que podem aparecer:**

| Aviso | O que fazer |
|---|---|
| O navegador diz *"Este arquivo não é baixado com frequência"* | Clique nos **"..."** ao lado do download → **Manter** → **Manter mesmo assim**. |
| O antivírus pede para analisar | Pode deixar ele analisar; depois é só liberar. |
| *"Deseja permitir que este app faça alterações?"* | Clique em **Sim**. |
| O **Firewall do Windows** pergunta sobre acesso à rede | Marque **Redes privadas** e clique em **Permitir**. O ViraFlux só conversa com o seu próprio computador e com o seu Claude. |

> ⚠️ Baixe o ViraFlux **só pela página de Releases deste repositório**. Se alguém te mandar o instalador por outro lugar, não confie.

---

## 🚀 Instalando

1. Abra o **`ViraFlux-Instalador-x.x.x.exe`** que você baixou.
2. Escolha a pasta (ou deixe a que vem marcada) e clique em **Instalar**.
3. Pronto! O ícone do **ViraFlux** aparece na **área de trabalho** e no **menu Iniciar**.

## 🎬 Primeiro uso

1. Abra o **ViraFlux**.
2. Crie a sua conta dentro do app. Ela fica **só no seu computador**.
3. Siga a tela **"Conectar o Claude"**: o app mostra um comando para colar uma vez no terminal. Depois disso, o seu Claude enxerga o ViraFlux.
4. Responda às **boas-vindas**: o app mostra as suas skills (ou cria a primeira) e pergunta o seu estilo, os seus personagens e o tipo de vídeo. Dá para pular e mudar depois em **Meu estilo**.
5. Quer editar um vídeo que você já tem? Vá em **Editar vídeo**, mande o arquivo e diga o que quer.
6. Para criar do zero, vá em **Novo vídeo**, escolha o modo (**Automático**, **Semiautomático** ou **Manual**), escreva a sua ideia e envie.
7. Acompanhe em **Meus pedidos**: a barra de progresso mostra cada etapa e o vídeo aparece pronto para assistir e baixar.

---

## 💡 Bom saber

- **Fechar a janela não desliga o app.** O ViraFlux continua trabalhando com o ícone perto do relógio do Windows. Para sair de vez, clique com o botão direito no ícone e escolha **Sair**.
- **PC mais fraco?** Ligue o **Modo PC mais fraco** no topo do app: ele renderiza com calma e pausa sozinho se o computador esquentar demais.
- **Limite do Claude:** o app mostra quanto do seu limite já foi usado e avisa antes de acabar.
- **Seus dados e vídeos** ficam no seu computador, em `%APPDATA%\ViraFlux`. Nada é enviado para o criador do ViraFlux.

---

## 🗑️ Desinstalar

Abra **Configurações do Windows → Aplicativos → Aplicativos instalados**, procure **ViraFlux** e clique em **Desinstalar**.
Para apagar também os seus pedidos e vídeos, apague a pasta `%APPDATA%\ViraFlux`. Cole esse endereço na barra do Explorador de Arquivos.

---

## ⚠️ Avisos

- O ViraFlux é um projeto independente. Ele **não é ligado** à Anthropic, à Microsoft, ao ElevenLabs nem à Roblox.
- A conexão com o **ElevenLabs** é opcional, usa a sua própria conta e é só para maiores de 18 anos. Siga as regras do seu plano, principalmente se for ganhar dinheiro com os vídeos.
- Cada pessoa é responsável pelos vídeos que cria. Use só vozes, músicas e imagens que você tenha permissão para usar.

---

## ❓ Dúvidas

**É grátis?**
Sim. O que você paga é a sua assinatura do Claude, direto com a Anthropic.

**Preciso saber programar?**
Não. Você só cola um comando uma vez para conectar o Claude; o resto é clicando.

**Funciona no Mac ou no celular?**
Por enquanto, só no **Windows**.

**O app não abre / ficou com a tela em branco.**
Feche pelo ícone perto do relógio (**Sair**) e abra de novo. Se continuar, reinicie o computador.

**O Claude não começa o vídeo.**
Confira se o Claude Code está instalado e conectado (tela **Conectar o Claude**) e se o seu limite de uso não acabou.
