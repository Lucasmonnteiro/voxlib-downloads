<p align="center">
  <img src="assets/mascote.png" width="150" alt="">
</p>

<h1 align="center">VoxLib</h1>

<p align="center">
  <b>Seus livros, narrados por IA.</b><br>
  Transforme EPUB, PDF, Word e TXT em audiolivros com capítulos e capa, no seu computador.
</p>

<p align="center">
  <a href="https://github.com/Lucasmonnteiro/voxlib-downloads/releases/latest"><img src="assets/botao-baixar.svg" height="56" alt="Baixar para Windows"></a>
  &nbsp;
  <a href="https://voxlibarql4mbck7dn7p5k.z15.web.core.windows.net"><img src="assets/botao-site.svg" height="56" alt="Abrir o site"></a>
</p>

<p align="center">
  <a href="https://github.com/Lucasmonnteiro/voxlib-downloads/releases/latest"><img src="https://img.shields.io/github/v/release/Lucasmonnteiro/voxlib-downloads?label=vers%C3%A3o&color=7617BB&style=flat-square" alt="Versão mais recente"></a>
  <img src="https://img.shields.io/badge/Windows-10%20e%2011-3E016A?style=flat-square" alt="Windows 10 e 11">
</p>

<p align="center">
  <img src="assets/app-biblioteca.webp" width="880" alt="A biblioteca do VoxLib, com os audiolivros e o livro que está sendo criado">
</p>

## O que ele faz

- 📖 **Lê o seu livro**: EPUB, PDF (com texto), Word (DOCX) ou TXT. Separa os capítulos e já
  desmarca o que ninguém quer ouvir, como sumário e índice.
- 🎙️ **Narra com voz de IA** em português do Brasil. Também há vozes em inglês, espanhol, francês
  e italiano. Você ouve uma prévia antes de escolher.
- 🎧 **Entrega um audiolivro de verdade**: um arquivo `.m4b`, com capítulos e capa, que abre em
  qualquer player de audiolivros.
- ☁️ **Guarda na sua conta**: ouça no app ou no [site](https://voxlibarql4mbck7dn7p5k.z15.web.core.windows.net),
  continuando de onde parou.
- 🔒 **O livro não sai do seu computador**: a conversão acontece nele. Na sua conta fica só o
  áudio, e só você consegue ouvi-lo.

## Como instalar

1. Abra a **[página de downloads](https://github.com/Lucasmonnteiro/voxlib-downloads/releases/latest)**
   e, em **Assets**, clique em **VoxLib-Setup-….exe** (cerca de 500 MB).
2. Abra o arquivo baixado.
3. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em **Mais informações** e
   depois em **Executar assim mesmo**.
   <details><summary>Por que aparece esse aviso?</summary>

   O Windows mostra esse aviso para programas novos que ainda não têm uma assinatura digital paga.
   O instalador é gerado automaticamente a partir do código, sem passar por outras mãos.
   </details>
4. Siga o instalador. Ele não pede senha de administrador. Se faltar o **Microsoft Visual C++**
   (um componente gratuito da Microsoft que as vozes usam), o instalador avisa e o Windows pede
   sua permissão para instalá-lo: aceite.
5. Abra o VoxLib. Na primeira vez, ele pede para baixar as vozes (cerca de 650 MB). Isso só
   acontece uma vez.

### O que você precisa

| | |
|---|---|
| **Sistema** | Windows 10 ou 11, 64 bits |
| **Memória** | 8 GB |
| **Espaço livre** | cerca de 4 GB |
| **Internet** | para baixar as vozes na primeira vez e para guardar os audiolivros na sua conta |
| **Placa de vídeo** | não precisa. Com uma **NVIDIA**, o VoxLib oferece a **aceleração NVIDIA** (download opcional de cerca de 3 GB), que deixa a conversão muitas vezes mais rápida |

## Como usar

1. **Entre ou crie sua conta.** Só pede nome, e-mail, nome de usuário e senha.
2. Clique em **Novo audiolivro** e arraste o arquivo do livro para a janela.
3. **Confira os capítulos.** O VoxLib sugere o que pular; você muda o que quiser.

   <img src="assets/app-capitulos.webp" width="760" alt="Escolha dos capítulos do livro">

4. **Escolha a voz.** Clique em ▶ para ouvir um trecho antes. Dá para ajustar a velocidade da
   narração.

   <img src="assets/app-voz.webp" width="760" alt="Escolha da voz que vai narrar">

5. Clique em **Criar audiolivro**. Dá para continuar usando o computador enquanto isso. Se fechar
   o VoxLib no meio, ele continua de onde parou na próxima vez.

   <img src="assets/app-conversao.webp" width="760" alt="Livro sendo transformado em áudio">

6. Pronto: o livro aparece na **Biblioteca** e vai sozinho para a sua conta. É só dar play.

## Ouça onde quiser

O player tem velocidade de 0,75× a 2,5×, voltar e avançar, marcadores e timer para dormir, e
lembra onde você parou em cada livro.

<img src="assets/app-livro.webp" width="760" alt="Página do audiolivro, com os capítulos e o botão de continuar">

Entre no **[site](https://voxlibarql4mbck7dn7p5k.z15.web.core.windows.net)** com a mesma conta para
ouvir no navegador, de qualquer computador ou celular. O progresso e os marcadores acompanham você
nos dois sentidos. O app para celular está a caminho.

<img src="assets/site-inicio.webp" width="760" alt="Página inicial do site do VoxLib">

O tema **claro** é o padrão; o **escuro** fica a um clique, no app e no site.

<img src="assets/app-biblioteca-escuro.webp" width="760" alt="A biblioteca no tema escuro">

## Perguntas frequentes

<details><summary><b>Quanto tempo leva para converter um livro?</b></summary>

Depende do computador. Com a aceleração NVIDIA, poucos minutos. Sem ela, o VoxLib usa o modo
rápido, que trabalha em várias partes do livro ao mesmo tempo; mesmo assim, um livro comum pode
levar algumas horas. O app mostra uma estimativa antes de começar.
</details>

<details><summary><b>Meu livro vai para a internet?</b></summary>

Não. O arquivo do livro (EPUB, PDF…) nunca sai do seu computador. Só o áudio pronto vai para a sua
conta, e só você consegue ouvi-lo. Cada conta tem um limite de espaço, que aparece em
**Meu perfil**.
</details>

<details><summary><b>Onde ficam os arquivos?</b></summary>

Em **Documentos › VoxLib**. Dá para trocar a pasta em **Ajustes** (os audiolivros vão junto).
</details>

<details><summary><b>Funciona com PDF escaneado (foto das páginas)?</b></summary>

Ainda não. O PDF precisa ter texto que dê para selecionar.
</details>

<details><summary><b>A voz é perfeita?</b></summary>

É clara e agradável, mas em algumas entonações ainda dá para perceber que é uma IA.
</details>

<details><summary><b>Como atualizar?</b></summary>

A partir da versão 0.2.2, o VoxLib avisa na barra lateral quando sai uma versão nova: clique em
**Baixar** e depois em **Reiniciar e atualizar**. Se uma conversão estiver em andamento, ela continua
de onde parou.

Numa versão mais antiga, baixe a mais nova na [página de downloads](https://github.com/Lucasmonnteiro/voxlib-downloads/releases/latest)
e instale por cima. Seus audiolivros, sua conta e as vozes continuam lá.
</details>

<details><summary><b>Como desinstalar?</b></summary>

Pelo Windows, em **Configurações › Aplicativos**. O desinstalador pergunta se você quer apagar
também as vozes baixadas. Seus audiolivros na pasta Documentos nunca são apagados.
</details>

<details><summary><b>E os direitos autorais?</b></summary>

Use o VoxLib só com livros que você tem o direito de usar. Os audiolivros ficam no seu computador e
na sua conta, sem compartilhamento.
</details>

## Precisa de ajuda?

Encontrou um problema ou tem uma ideia? Abra um chamado na aba
**[Issues](https://github.com/Lucasmonnteiro/voxlib-downloads/issues/new/choose)**. Tem um
formulário curto para cada caso.

Achou uma falha de segurança? Não abra uma Issue: veja como avisar em particular em
**[SECURITY.md](SECURITY.md)**.

Todas as versões, com o que mudou em cada uma, ficam em
**[Releases](https://github.com/Lucasmonnteiro/voxlib-downloads/releases)**.

---

<sub>
Este repositório guarda só os instaladores e esta página; o código do VoxLib é privado. O VoxLib usa
programas de código aberto, entre eles: o modelo de voz <a href="https://huggingface.co/hexgrad/Kokoro-82M">Kokoro</a>
(Apache 2.0), <a href="https://github.com/espeak-ng/espeak-ng">eSpeak NG</a> (GPL 3.0),
<a href="https://ffmpeg.org">FFmpeg</a> (LGPL), <a href="https://pymupdf.readthedocs.io">PyMuPDF</a> (AGPL 3.0),
<a href="https://github.com/aerkalov/ebooklib">EbookLib</a> (AGPL 3.0), <a href="https://pytorch.org">PyTorch</a> (BSD),
<a href="https://onnxruntime.ai">ONNX Runtime</a> (MIT) e <a href="https://www.electronjs.org">Electron</a> (MIT).
Os livros das imagens são clássicos em domínio público.
</sub>
