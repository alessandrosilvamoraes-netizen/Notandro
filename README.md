# Notandro (PWA)

Notas e anotações em pastas — roxo estilo JW Library — instalável como
aplicativo, funcionando offline e com sincronização opcional pelo
Google Drive. Versão atual: **1.10** (a versão aparece na tela de
sincronização, botão ↻).

Toque numa nota para abrir direto o texto em tela cheia; o botão **Ficha**
abre os detalhes (pasta, categoria, lembrete). Formatação completa
(negrito, destaques, fontes, alinhamento, links que viram cards —
YouTube com miniatura, jw.org/wol com selo JW), busca com filtro por
categoria, Lixeira e exportação TXT/RTF/PDF.

Os dados ficam no aparelho (localStorage) e, se você conectar,
sincronizam automaticamente com o arquivo `notandro-dados.json` no seu
Google Drive. Só o código fica neste repositório — suas notas, não.

## Como instalar

1. Abra o endereço do site no **Chrome** ou **Edge** (celular ou computador).
2. Toque no menu do navegador e escolha **Instalar aplicativo**
   (no computador, o ícone de instalar aparece na barra de endereço;
   dentro do app, o botão ↻ também mostra "Instalar aplicativo" quando
   disponível).
3. Pronto: o Notandro ganha ícone próprio, abre em janela separada e
   funciona offline depois da primeira abertura.

## Como conectar o Google Drive

O `GOOGLE_CLIENT_ID` já está configurado no código. Dentro do app:

1. Toque no botão **↻** (canto superior direito).
2. Toque em **Conectar Google Drive** e autorize com sua conta Google.
3. Na primeira vez, o arquivo `notandro-dados.json` é criado no seu Drive
   com os dados do aparelho. Se já existir um arquivo de outro aparelho,
   o app compara as datas e **pergunta** qual versão usar — nunca
   sobrescreve em silêncio.
4. Daí em diante: ao abrir, baixa a versão mais nova; a cada alteração,
   sobe de volta (o status aparece no topo: sincronizado, sincronizando,
   offline ou erro).

O acesso é só ao arquivo que o próprio Notandro cria (escopo
`drive.file`): ele não enxerga o restante do seu Drive.

Sem conectar, o app funciona 100% local. Em ↻ também há
**Exportar/Importar JSON** como reserva manual.

## Publicação — já feita

- **GitHub:** repositório público **Notandro**, arquivos na raiz da branch
  `main`, Pages ativado (branch `main`, pasta `/ (root)`). Site:
  `https://alessandrosilvamoraes-netizen.github.io/Notandro/`
- **Google Cloud:** projeto "Notandro", **Google Drive API** ativada,
  consentimento OAuth "Externo" com os usuários de teste
  `alessandrosilvamoraes@gmail.com` e `alegerinbb@gmail.com`, cliente
  OAuth "Aplicativo da Web" com a origem autorizada
  `https://alessandrosilvamoraes-netizen.github.io` e o ID já colado em
  [`drive-sync.js`](drive-sync.js) (`GOOGLE_CLIENT_ID`).

O `client_id` de aplicativo web é público (não é segredo) — pode ficar no
código do repositório sem problema. Nunca compartilhe o *client secret*;
o Notandro não usa ele.

## Arquivos

- `index.html` — o app (pastas, notas, nota em tela cheia)
- `drive-sync.js` — sincronização com o Google Drive + exportar/importar JSON
- `manifest.webmanifest` — manifesto do PWA (instalação)
- `sw.js` — service worker (funcionamento offline; suba o número do
  `CACHE` a cada versão nova)
- `icons/` — ícones do aplicativo

Tudo com caminhos relativos: funciona na raiz de um domínio ou em subpasta,
como no GitHub Pages (`usuario.github.io/Notandro/`).
