# Teleprompter Remoto

Teleprompter com controle remoto. O tablet fica na frente da câmera mostrando o roteiro, e o computador ou celular comanda tudo em tempo real.

## Como usar

Link único: https://smk-agency.github.io/teleprompter/

1. No tablet, abra o link e escolha **Tablet**.
2. No celular (ou computador), abra o mesmo link e escolha **Celular**.
3. Quando aparecer "Tablet conectado" no controle, é só gravar.

## Tipos de tela de leitura

Ao escolher **Tela de leitura**, o app pergunta o tipo de tela e ajusta tamanho do texto, margem e altura da linha de leitura:

| Tipo | Referência | Texto | Margem | Linha |
|---|---|---|---|---|
| Celular | 5″ a 7″ | 40 px | 4% | 24% |
| Tablet | 8″ a 11″ | 56 px | 6% | 34% |
| Tablet grande | 12″ a 13″ | 72 px | 8% | 34% |
| Computador | notebook ou monitor | 60 px | 16% | 30% |
| TV ou monitor grande | 32″ ou mais | 110 px | 10% | 38% |

A opção **Teleprompter com vidro** liga o texto espelhado. A opção **De cabeça pra baixo** gira o texto 180° para aparelhos montados invertidos; ligada junto com o espelho, vira só o espelho vertical. Dá para trocar no controle (**De cabeça pra baixo**) ou no botão **Girar** da tela de leitura. O aparelho lembra o tipo escolhido.
No controle, **Tipo de tela** troca o tipo a distância e **Altura da linha de leitura** move a linha para perto da câmera.

## Gravar com este celular (um aparelho só)

Na escolha de modo, "Gravar com este celular": a câmera frontal ocupa a tela e o roteiro rola numa faixa no topo, perto da lente.
O botão vermelho conta 3 segundos e grava vídeo e som (sem o texto). Tocar no texto pausa; arrastar move.
No fim, "Salvar vídeo" abre o compartilhar do celular (salvar na galeria, WhatsApp etc.) ou baixa o arquivo. O vídeo não vai para a internet.

## Mover o texto

- O quadro **Agora na tela** do controle é uma cópia exata da tela de leitura, com o mesmo tamanho de tela, fonte, margem e linha de leitura, só que em escala. Ele mostra o texto inteiro do jeito que a pessoa está vendo.
- **Tocar numa linha** da cópia faz a tela de leitura colocar exatamente essa linha na faixa de leitura.
- O botão de ampliar (canto do quadro) abre a cópia em tela cheia no controle, com Iniciar/Pausar e trecho anterior/próximo.

- **No controle:** arraste o dedo para cima ou para baixo na prévia **Agora na tela**, como num touchpad. No computador, a roda do mouse sobre a prévia faz o mesmo.
- **Na tela de leitura:** arraste o próprio texto (solta com embalo) ou use a roda do mouse.
- Também continuam valendo a barra **Posição**, os botões de trecho e a lista de **Trechos**. Todos os pulos deslizam suavemente em vez de saltar.

## Conectar um tablet pelo QR code

No celular, toque em **QR do tablet** (topo do controle) ou em **Mostrar QR code para o tablet** (aparece quando nenhum tablet está conectado).
Aponte a câmera do tablet: o link abre o app direto no modo Tablet (`https://smk-agency.github.io/teleprompter/#tablet`).
O desenho do QR está fixo no `index.html`; se o endereço do site mudar, ele precisa ser gerado de novo.

## Instalar como app (sem a barra do navegador)

Na tela de escolha (ou no topo do controle) toque em **Instalar como app**.

- **Android / Chrome / Edge:** abre a janela de instalação do próprio navegador.
- **iPhone / iPad:** no Safari, Compartilhar › Adicionar à Tela de Início (o botão mostra o passo a passo).

Depois é só abrir pelo ícone **Teleprompter** na tela inicial. Arquivos envolvidos: `manifest.json`, `sw.js` e a pasta `icons/`.

## Marcar o que já foi gravado

- Na lista, o quadrado à esquerda de cada roteiro marca ou desmarca **gravado**. Em cima aparece "3 de 8 gravados".
- No editor, o botão **Marcar gravado** faz o mesmo.
- No controle remoto, **✓ Gravado, próximo roteiro** marca o roteiro que está no tablet e já envia o próximo da lista que ainda não foi gravado.
- A ordem da lista é a de criação/importação e não muda quando você edita um roteiro.
- Cada check guarda o horário. Na lista aparece "1º gravado às 14:32", e o botão **Ordem gravada** mostra os roteiros na ordem em que foram gravados. **Copiar** copia essa ordem como texto (bom para mandar para a edição). Desmarcar e marcar de novo põe o roteiro no fim da ordem.

## Pastas

- Cada roteiro pode ficar numa pasta (ex.: Curtos, Longos, Caixinha). Na lista, as pastas aparecem em ordem alfabética, com "Sem pasta" por último.
- Tocar no nome da pasta abre ou fecha a pasta. Ao lado do nome aparece quantos já foram gravados (ex.: 3/12).
- O **+** de cada pasta cria um roteiro novo dentro dela.
- No editor, o campo **Pasta** troca a pasta do roteiro ou cria uma nova (**+ Nova pasta…**).
- Ao importar, o campo **Pasta** coloca todos os roteiros importados nela.
- **Gravado, próximo roteiro** continua na mesma pasta. Só quando ela acaba passa para as outras.
- Em **Ordem gravada**, a lista fica sem pastas, na sequência em que foram gravados.

## Importar de uma pasta do Google Drive

Em Importar, cole o link da pasta (compartilhada como "Qualquer pessoa com o link") e toque em Ver roteiros.
O app lista os Google Docs, Word, PDF e .txt da pasta e das subpastas. Você desmarca o que não vai gravar,
e cada roteiro entra numa pasta do app com o mesmo nome da subpasta do Drive.
Usa a chave `Importar do Drive` do projeto `teleprompter-smk`, que só acessa a API do Drive e só funciona no endereço do app.

## Importar vários roteiros

Em **Roteiros › Importar › Escolher arquivos**, selecione vários arquivos de uma vez (Word `.docx`, PDF ou `.txt`).
Cada arquivo vira um roteiro, em ordem de nome (Short 01, Short 02…). O nome do arquivo vira o nome do roteiro;
se a primeira linha do arquivo repete esse nome, ela vira o título e sai do texto lido.
Os leitores de Word e PDF só são baixados quando você escolhe um arquivo desses. PDF escaneado (imagem) não tem texto para ler.

Também dá pra colar um texto com vários roteiros juntos. Nesse caso o app separa por:

- uma linha só com `---` (ou `***`, `===`) entre os roteiros;
- títulos no começo de cada um: `Roteiro 1`, `Vídeo 2: Nome`, `Reels 3`, `# Nome`;
- ou duas linhas em branco seguidas.

Antes de salvar aparece a lista: dá pra renomear e desmarcar.

## Contas e Firebase

Projeto Firebase próprio: `teleprompter-smk` (separado do SMK OS, plano gratuito).

- **Login:** Google ou e-mail e senha. Cada conta tem a própria pasta, e as regras impedem uma conta de ver a de outra.
- **Mesma conta nos dois aparelhos:** tela e controle se conectam sozinhos (ligação direta pelo PeerJS; o Realtime Database é o reforço).
- **Tela sem conta:** no login, "Usar este aparelho só como tela de leitura". A tela mostra um código de 6 letras; no controle, "Conectar por código". Essa tela recebe o roteiro direto do controle e não grava nada no Firebase.

```
Firestore         contas/{uid}/scripts/{id}   roteiros
Realtime Database contas/{uid}/live/...       tela, controle e comandos ao vivo
                  contas/{uid}/migracao       roteiros deixados para a conta; entram no próximo login e o pacote é apagado
```

Regras: `firebase deploy --only firestore:rules,database --project teleprompter-smk`.
Para levar roteiros para uma conta: `firebase database:set /contas/{uid}/migracao arquivo.json --project teleprompter-smk`
(no Git Bash, com `MSYS_NO_PATHCONV=1`). O uid aparece em `firebase auth:export`.

Os roteiros antigos da SMK continuam guardados no projeto `smk-agency`, em `teleprompter/smk`, como cópia de segurança.

## Assinatura (cobrança manual)

- Conta nova: 7 dias de teste com tudo liberado, contados da criação do perfil (`perfis/{uid}.criado`, hora do servidor).
- Depois disso, sem assinatura em dia, a conta não lê nem grava roteiros (as regras do Firestore barram) e o controle mostra só a tela "Sua assinatura não está ativa".
- Planos: Mensal R$ 29, Trimestral R$ 24 por mês (R$ 72 de uma vez) e Anual R$ 19 por mês (R$ 228 de uma vez).
  O cliente paga pelo link do Mercado Pago de cada plano e toca em "Já paguei, confirmar pagamento" (`pedidos/{uid}`). Só aparecem os planos que têm link.
  O administrador vê "N pagamentos para conferir", confere no Mercado Pago e toca em Liberar (soma os meses do plano e apaga o pedido) ou Recusar.
- Administração: na escolha de modo, link "Administração" (só para as contas em `ADMINS`, a mesma lista das regras). Lá você
  configura preço e link de cada plano e o WhatsApp (`config/pagamento`), e libera cada conta com "+1 mês", "+3 meses" ou "+1 ano" (`planos/{uid}.ate`).

## Publicação

GitHub Pages, branch `main`, pasta raiz. Um único `index.html`, sem build.

A cada publicação, troque `APP_VER` no `index.html`. Telas e controles abertos checam o site a cada 90 s e quando voltam para a frente.
Com versão nova, a tela de leitura recarrega sozinha quando está parada, e o controle recarrega se ninguém estiver digitando.
O controle também pede para a tela se atualizar quando ela está numa versão diferente.

O endereço antigo do beta (`/app/`) só redireciona para a raiz.
