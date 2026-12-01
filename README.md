# JanjaPegaNois

Servidores temporários estilo Discord, 100% no navegador (WebRTC P2P), feitos para rodar no GitHub Pages sem servidor.

## Publicar no GitHub Pages
1. Crie um repositório e suba o `index.html` (e este README, se quiser).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Abra `https://SEU-USUARIO.github.io/NOME-DO-REPO/` (leva 1–2 minutos na primeira vez).

Abra sempre pelo endereço `https://` do GitHub Pages. Não funciona dentro de outra página (iframe), por segurança.

## O que tem
- Criar servidor com nome; quem entra só digita o nome e cola o convite.
- **#geral** (texto) e **Sala de call** (voz, câmera, tela/janela/aba) com chat próprio, que dá para usar sem entrar na call.
- Fotos, GIFs, vídeos, áudios e arquivos até 25 MB; links; YouTube; menções com @ e @todos.
- Seletor de microfone, câmera e saída de áudio.
- Qualidade separada:
  - **o que você envia** (câmera e tela, cada uma com Economia / Normal / Alta / Máxima ou "padrão da sala");
  - **o que você recebe** (limite só para você: o navegador de quem envia manda mais leve só para você);
  - **voz**, definida pelo dono para todos.
- Compartilhar tela com escolha de som: o que o navegador oferecer, **sem nenhum som** (ex.: você está numa call do Discord) ou **tela inteira + som de uma guia só**; opção de não mandar o som da própria call (evita eco).
- Preferências pessoais salvas no navegador e válidas em qualquer sala:
  - dispositivos e qualidades;
  - entrar mudo e som de menção;
  - modo de compartilhar tela;
  - privacidade, volumes, ignorados e menus ocultos.
  
  O dono pode salvar as regras como padrão para as próximas salas que criar.
- **Chat:**
  - responder mensagens (com citação clicável e aviso para quem foi respondido);
  - reações (👍 ❤️ 😂 😮 😢 🔥 👀 ✅);
  - pesquisa no histórico;
  - prévia de arquivos antes de enviar, com legenda e avisos.
- **Conexão:**
  - indicador de qualidade de cada pessoa (ping e perda);
  - aviso claro de "sem internet" e "ninguém conectado";
  - aviso quando a conexão com alguém falha;
  - downloads que desistem com aviso quando ninguém online tem o arquivo, e retomam quando alguém entra.
- **Celular:** deslizar da borda abre os menus; o botão "voltar" fecha menus e janelas sem sair da sala.
- **Volumes só para você:**
  - geral para todas as vozes e para todas as transmissões, de 0% a 200%;
  - "silenciar todas as transmissões";
  - por pessoa (exceções), voz e som da transmissão separados, cada um com volume e mudo;
  - botão de mudo direto no quadro da transmissão.
- **Limites do dono:** máximo de câmeras e de telas ligadas ao mesmo tempo (padrão 8 e 2; dono e moderadores não contam). Com 3 ou mais telas na grade, cada uma vem leve.
- **Transmissão econômica:**
  - quem não está olhando a call (outro canal, aba minimizada, outro vídeo fixado) deixa de receber vídeo, e só a voz continua;
  - com 3 ou mais câmeras na tela, cada uma vem menor;
  - em economia de dados ou 3G, tudo fica em qualidade baixa;
  - a tela tem o modo "texto nítido" ou "movimento fluido".
- Para transmitir vídeos (YouTube etc.), compartilhe a **Guia do Chrome** com "Compartilhar áudio da guia"; em janela ou tela inteira o vídeo pode sair em branco.
- Funciona no celular; menus de canais e membros podem ser ocultados.
- Quando o último sai, o servidor acaba. Nada fica guardado em servidor nenhum.

## Perfil, coleção, amigos e grupos

- **Perfil:** foto, banner (GIF animado pode), bio, tag ao lado do nome, cor e fonte do nome. Vale em todos os servidores e grupos.
- **Coleção pessoal** (até 25 de cada): emojis próprios (`:nome:` no chat), figurinhas e efeitos sonoros (até 7 s) para tocar na call. Clique num emoji ou figurinha de outra pessoa para salvar na sua coleção.
- **Amigos:** pelo código de amigo (tela inicial) ou pelo menu de alguém no servidor. Cada pessoa tem uma "caixa de entrada" P2P assinada; pedidos e convites que não chegam ficam guardados e são reenviados quando a outra pessoa abre o app (por até 14 dias).
- **Grupos privados** (até 10 pessoas): continuam salvos depois que todo mundo sai. Só os membros entram (lista assinada pelo dono). Texto, call, câmera e tela iguais aos do servidor. As mensagens somem quando todos saem; fica só o grupo.
- **Levar para outro navegador:** Exportar / importar, por arquivo completo ou código de texto (sem imagens e sons), cifrado com senha (PBKDF2 + AES-GCM). Leva a identidade, então quem tiver o backup **e** a senha vira você.

Tudo isso fica no armazenamento do navegador. Se limpar os dados do site, perde, a não ser que tenha exportado.

## Segurança
- **Identidade por chave:** cada navegador gera uma chave criptográfica (a parte secreta não pode ser copiada nem por script). A etiqueta `#abcd` ao lado do nome vem dela, então ninguém consegue se passar por outra pessoa, mesmo usando o mesmo nome.
- **Tudo assinado:** cada mensagem é um bloco assinado que aponta para o anterior. Mensagem adulterada ou com assinatura falsa é recusada por todos.
- **Dono de verdade:** o código do convite é calculado a partir da chave de quem criou a sala. Só essa chave configura, nomeia moderadores e fecha a sala.
- **Moderação:** expulsar (pode voltar), banir (não volta com a mesma identidade, com opção de apagar tudo da pessoa), bloquear voz e vídeo na call, apagar mensagens, moderadores.
- **Sala trancada:** novos participantes ficam aguardando aprovação. Use depois de um ban para impedir que a pessoa volte com outro navegador.
- **Regras do dono (padrões entre parênteses):**
  - mensagens por pessoa a cada 10 s (6);
  - modo lento (desligado);
  - tamanho máximo da mensagem (2.000 caracteres);
  - menções por mensagem (5);
  - quem usa @todos (só moderadores);
  - arquivos (permitidos, até 25 MB);
  - links (permitidos);
  - câmera e tela para membros (permitidas);
  - palavras bloqueadas (nenhuma).
- **Contra injeção de código:** todo texto é exibido como texto; o navegador recebe uma política de segurança (CSP) que só deixa rodar o script do próprio app; arquivos `.html`, `.svg`, `.exe` e afins nunca abrem, só baixam, e mostram o aviso "pode conter vírus".
- **Contra enxurrada:** quem manda pacotes demais é desconectado; arquivos só são aceitos se você pediu e se o conteúdo bate com o hash.
- **Privacidade:** a localização (EXIF/GPS) é removida das fotos; imagens de sites externos só carregam com um clique; links pedem confirmação e mostram o domínio real (para pegar endereços imitando outros sites).

- **Ordem não importa:** banir/desbanir, promover/rebaixar e bloquear/liberar sempre seguem a ação mais recente, mesmo que cheguem fora de ordem.
- **Contra abuso de rede:** quem inunda a sala é desconectado e fica bloqueado por 10 minutos; máximo de 25 pessoas conectadas; clientes de outra versão do protocolo são recusados com aviso.
- **Arquivos disfarçados:** o começo do arquivo é conferido; uma "foto" que na verdade é outra coisa vira download com aviso.
- **Links disfarçados** como `https://banco.com@site-falso.com` mostram o site verdadeiro em vermelho, mesmo com a confirmação de links desligada.
- **Nomes:** letras estilizadas são normalizadas; nomes como "Admin", "Moderador" e "Dono" aparecem com "(membro)" para quem não tem o cargo de verdade.

## Opcional: biblioteca dentro do próprio repositório (mais seguro)
Por padrão o app baixa a biblioteca de conexão (Trystero 0.21, versão fixa) do esm.sh ou do jsDelivr. Para não depender deles:
1. Instale o [Node.js](https://nodejs.org).
2. Numa pasta qualquer, rode: `npm install trystero@0.21 esbuild`
3. Crie um arquivo `entrada.js` com uma linha: `export * from 'trystero/nostr'`
4. Rode: `npx esbuild entrada.js --bundle --format=esm --minify --outfile=trystero.js`
5. Suba o `trystero.js` gerado na mesma pasta do `index.html` no repositório.

O app usa a cópia local automaticamente quando ela existe.

## Limites (honestos)
- Numa conexão direta, **quem está na sala consegue ver seu IP**. Use VPN se isso importar. Quem tem o convite consegue entrar até a sala ser trancada, então não poste o link em lugar público.
- Banido pode voltar com **outra** identidade (outro navegador ou aba anônima) se a sala não estiver trancada.
- As regras só podem ser alteradas enquanto o dono estiver online; moderadores continuam moderando sem ele.
- Algumas redes (4G de operadora, redes de empresa) podem não conectar sem um servidor TURN.
- A call é em malha: até umas 5 ou 6 pessoas com câmera.
- Compartilhar tela não funciona no celular.
- Precisa de Chrome, Edge ou Firefox de 2021 para cá, ou Safari 15 para cima.
- Os horários do aparelho precisam estar razoavelmente certos (até uns 10 minutos de diferença).

## Leveza (medido)
- **Memória:** o JavaScript usa uns 2–3 MB, mesmo com 2.000 mensagens. São guardadas as últimas 2.000 mensagens por canal e desenhadas só as 120 mais recentes ("mostrar anteriores" carrega mais).
- **Processador lento:** num processador 6x mais lento, verificar as assinaturas de 2.000 mensagens leva uns 3 s.
- **Arquivos:** ficam como Blob (o navegador pode manter no disco), e os mais antigos são liberados acima de 150 MB.
- **Vídeo:** vídeos escondidos e abas em segundo plano não são desenhados.
