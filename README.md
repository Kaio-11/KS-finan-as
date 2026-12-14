# CJ Finanças 💸

Controle financeiro pessoal com tema do CJ (GTA San Andreas) e memes.
É um PWA (app web instalável): depois da primeira visita funciona offline e
salva os dados **no próprio celular** de quem usar (localStorage + IndexedDB).

## Arquivos
- `index.html` — o app completo em um único arquivo (já com os links do PWA)
- `manifest.webmanifest` — identidade do app (nome, ícone, cor)
- `sw.js` — service worker (funciona offline)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — ícones
- `.nojekyll` — evita o processamento do GitHub Pages

## Como publicar no GitHub Pages (grátis)
1. Crie um repositório no GitHub (pode ser público), por exemplo `cj-financas`.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. No repositório: **Settings → Pages → Build and deployment**.
4. Em *Source*, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`. Salve.
5. Espere 1–2 minutos. O endereço vai ser:
   `https://SEU-USUARIO.github.io/cj-financas/`

## Como instalar no celular
- **iPhone (Safari):** abra o endereço → botão Compartilhar → **Adicionar à Tela de Início**.
- **Android (Chrome):** abra o endereço → menu ⋮ → **Instalar app** (ou "Adicionar à tela inicial").

Abrindo pelo ícone instalado, os dados ficam salvos de verdade no aparelho.
Abrindo dentro do navegador do WhatsApp, o navegador pode descartar os dados ao fechar.

## Backup
O app tem **Exportar** e **Importar** (arquivo JSON). No celular eles ficam nos
dois ícones do cabeçalho; no computador, na barra lateral.
Use para trocar de celular ou guardar uma cópia.

## Atualizar o app depois
1. Gere o `index.html` novo a partir do app atualizado.
2. Confira que ele continua com as linhas do `manifest` e do service worker no
   cabeçalho/fim do arquivo (as mesmas deste pacote).
3. Envie os arquivos para o repositório.

Na próxima vez que abrir com internet, o app baixa a versão nova sozinho.
