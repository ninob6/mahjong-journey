# Mahjong Journey — v0.1.1

Aplicativo web progressivo, sem dependências externas. Interface em português e adaptável à orientação da tela.

## Executar
Em computador, abra index.html em um navegador que execute JavaScript. No iPhone, não use a pré-visualização de arquivo HTML do ChatGPT ou do app Arquivos, pois ela pode bloquear os scripts. Para instalar no iPhone, publique todos os arquivos deste diretório em uma hospedagem estática HTTPS, acesse o endereço no Safari e use Compartilhar > Adicionar à Tela de Início (Abrir como app, se exibido). O service worker permite jogar offline após o primeiro carregamento completo. Não é um aplicativo nativo nem está publicado na App Store.

Para teste local em computador: `python -m http.server 8000` neste diretório, então acesse `http://localhost:8000`.

## Escopo
12 patamares de dificuldade, níveis adicionais na dificuldade máxima, geração de tabuleiros com sequência inicial de solução, dicas, desfazer, embaralhamento, reinício, progresso local, cronômetro, recordes locais, som opcional. O nível de dificuldade depende da quantidade de peças, sobreposições e repetição de símbolos; a dificuldade efetiva de cada partida aleatória pode variar. As dicas apontam um par legal, não necessariamente uma solução após jogadas alternativas. O embaralhamento pode reorganizar posições quando a geometria restante não permite uma sequência garantida.

A geração e a sequência de solução foram testadas por script; a interface e a instalação ainda precisam de validação em iPhone real. Os dados são locais ao navegador, sem sincronização ou conta.
