# JanjaPegaNois

Servidores temporários estilo Discord, 100% no navegador (WebRTC P2P), feitos para rodar no GitHub Pages sem servidor nenhum.

- Cria um servidor com nome e manda o link de convite; quem entra só digita o nome.
- **#geral** (texto) e **Sala de call** (voz, câmera, compartilhar tela/janela/aba) com chat próprio.
- Fotos, vídeos, áudios, arquivos (até 25 MB), links clicáveis, embed de YouTube e de links de imagem/vídeo.
- Cada mensagem é um bloco com hash SHA-256 apontando para o anterior; todo mundo guarda uma cópia e verifica os hashes. Quem entra recebe a cadeia inteira de quem já está online.
- Quando o último sai, o servidor acaba.

## Publicar no GitHub Pages

1. Crie um repositório e suba o `index.html`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
3. Abra `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Limites
- A conexão inicial usa relays públicos (Nostr / trackers BitTorrent, via Trystero) só para os navegadores se acharem; o conteúdo vai direto entre as pessoas.
- Sem servidor TURN, algumas redes (4G de operadora, redes corporativas) podem não conectar.
- A call é em malha: todo mundo manda vídeo para todo mundo. Funciona bem até umas 5–6 pessoas com câmera.
- Compartilhar tela não funciona no celular.
