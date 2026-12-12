# ViraFlux

**Crie vídeos animados com o seu Claude, sem sair de um app.**
Você conta a ideia. O ViraFlux coloca o seu Claude para trabalhar: roteiro, voz, cenas e render, com barra de progresso até o vídeo pronto para baixar.

> ViraFlux é um app independente e **não é oficial da Anthropic**. Claude é uma marca da Anthropic.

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
4. Vá em **Novo vídeo**, escolha o modo (**Automático**, **Semiautomático** ou **Manual**), escreva a sua ideia e envie.
5. Acompanhe em **Meus pedidos**: a barra de progresso mostra cada etapa e o vídeo aparece pronto para assistir e baixar.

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
