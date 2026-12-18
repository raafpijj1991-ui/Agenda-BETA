# Agenda do Salão: como instalar no iPhone

O app é um web app instalável (PWA). Depois de instalado, ele abre pelo ícone na Tela de Início, funciona sem internet e guarda tudo no próprio iPhone.

## 1. Publicar os arquivos (uma única vez, pelo computador, de graça)

O iPhone só instala o app a partir de um endereço **https**. O jeito mais simples é usar o GitHub Pages:

1. Entre em https://github.com e faça login.
2. Clique em **New repository**, dê o nome `agenda-salao`, marque **Public** e clique em **Create repository**.
3. Clique em **uploading an existing file** e arraste **todos os arquivos desta pasta**: `index.html`, `sw.js`, `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png` e `icon-512.png`. Depois clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Branch*, escolha `main` e `/ (root)` e clique em **Save**.
5. Depois de 1 ou 2 minutos, o endereço aparece no topo da página, algo como `https://SEU-USUARIO.github.io/agenda-salao/`.

> Os dados das clientes **não** vão para o GitHub. Lá fica só o "programa". Tudo o que for cadastrado fica guardado apenas no iPhone.

## 2. Instalar no iPhone (iOS 16.4 ou mais recente)

1. Abra o endereço no **Safari**. Precisa ser o Safari.
2. Toque em **Compartilhar** (quadrado com a seta para cima).
3. Toque em **Adicionar à Tela de Início** e depois em **Adicionar**.
4. A partir daí, abra sempre pelo ícone **Agenda**. A partir da primeira abertura, o app funciona sem internet.

## 3. Lembretes (60 min antes e na hora)

Os avisos usam o **Calendário do iPhone**, que toca o alerta mesmo com o app fechado, com a tela bloqueada e sem internet.

- Ao salvar um agendamento, o app abre a tela do evento. Toque em **Adicionar ao Calendário** (ou **Adicionar Tudo**).
- Faça um teste logo na instalação: crie um agendamento para daqui a ~65 minutos e confira se o aviso chega.
- Em **Ajustes → Calendário → Alertas Padrão**, ou nas notificações do Calendário, verifique se os avisos estão permitidos.
- Para **remarcar ou cancelar**: o app avisa. Apague o evento antigo no app Calendário para não receber o aviso errado.
- O tempo do lembrete (15 min a 1 dia) e o aviso na hora podem ser ajustados em **Configurações** (engrenagem).
- Atendimentos sem lembrete aparecem com a etiqueta **"Sem lembrete"**. Na tela inicial há um botão para ativar todos de uma vez.

## 4. Backup (importante)

Os dados ficam só neste iPhone. Toda semana, abra **Configurações → Fazer backup** e salve o arquivo no **Arquivos/iCloud Drive**, no e-mail ou no WhatsApp. Para recuperar (em caso de troca de aparelho, por exemplo): **Configurações → Restaurar** e escolha o arquivo.

O app mostra um lembrete na tela inicial quando o último backup tem mais de 7 dias.

Atenção: se o ícone do app for removido da Tela de Início, o iPhone apaga os dados junto. Faça um backup antes.
