# Teleprompter SMK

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

## Firebase

Usa o mesmo projeto do SMK OS (`smk-agency`), com login anônimo, nesta área do Firestore:

```
teleprompter/smk/scripts/{id}     roteiros
teleprompter/smk/live/tablet      estado do tablet (posição, velocidade, ajustes)
teleprompter/smk/live/controller  sinal de vida do controle
teleprompter/smk/live/cmd         último comando enviado ao tablet
```

Se o controle mostrar "Firebase recusou o acesso", adicione esta regra no console do Firebase
(Firestore › Regras), dentro de `match /databases/{database}/documents { ... }`, sem apagar as regras do SMK OS:

```
match /teleprompter/{doc=**} {
  allow read, write: if request.auth != null;
}
```

E confira em Authentication › Settings › Authorized domains se `smk-agency.github.io` está na lista.

## Publicação

GitHub Pages, branch `main`, pasta raiz. Um único `index.html`, sem build.

A cada publicação, troque `APP_VER` no `index.html`. Telas e controles abertos checam o site a cada 90 s e quando voltam para a frente.
Com versão nova, a tela de leitura recarrega sozinha quando está parada, e o controle recarrega se ninguém estiver digitando.
O controle também pede para a tela se atualizar quando ela está numa versão diferente.

## Versão beta para vender (pasta `app/`)

Endereço: https://smk-agency.github.io/teleprompter/app/

É uma cópia do app com contas de usuário, num projeto Firebase próprio (`teleprompter-smk`), separado do SMK OS. O app da SMK, na raiz, não muda.

- **Login:** com Google ou e-mail e senha. Cada conta tem a própria pasta (`contas/{uid}`), e as regras do Firebase impedem uma conta de ver a de outra.
- **Mesma conta nos dois aparelhos:** a tela e o controle se conectam sozinhos.
- **Tela sem conta:** no login, "Usar este aparelho só como tela de leitura". A tela mostra um código de 6 letras, e no controle você toca em "Conectar por código" e digita. Essa tela recebe o roteiro direto do controle e não guarda nada no Firebase.
- Regras publicadas pela CLI: `firebase deploy --only firestore:rules,database --project teleprompter-smk`.
- Ao publicar uma versão nova do beta, troque `APP_VER` em `app/index.html`. Mudanças feitas no app da raiz não passam sozinhas para o beta.
