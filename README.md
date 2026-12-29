<div align="center">
  <img src="./assets/logo/logo.svg" width="480" alt="Barco Cheio">
  <p><strong>Articule, negocie e decida o futuro da nossa costa. Todos no mesmo barco! • 2026</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/Ano-2026-006400" alt="Ano 2026">
</div>

**Barco Cheio** é um jogo educativo de negociação sobre a gestão da zona costeira. Ambientado na **COP 31**, coloca o jogador em uma mesa redonda com quatro grupos, cada um com personagem, objetivo e recursos próprios.

<div align="center">
  <img src="./preview/Barco_Cheio.png" alt="Cartão do jogo Barco Cheio com QR code de acesso" width="100%">
</div>

---

## 📃 Motivação

O jogo foi criado como projeto de extensão da unidade curricular **"Tecnologias e Estratégias para Gestão de Sistemas Marinhos e Costeiros"**, da **Universidade Federal de São Paulo (Unifesp)**, ministrada pelo Prof. Renzo. A autora participou do seu desenvolvimento.

A gestão costeira reúne governo, ciência, setor privado e comunidades tradicionais, cada qual com interesses legítimos e nenhum com todo o poder. Esse conceito, chamado de **policentricidade**, costuma ser apresentado em slides, e a leitura raramente transmite o peso de ter de negociar. O Barco Cheio foi criado para aproximar o jogador dessa experiência.

### Público-alvo

Jovens a partir de 16 anos, do ensino médio à graduação, educadores e pessoas interessadas em compreender como se decide o futuro de uma zona costeira, sem necessidade de formação na área.

---

## 🐱‍💻 Como Jogar

- O jogador representa um dos quatro grupos da mesa.
- O jogo é dividido em rodadas, cada uma com uma pauta da costa.
- Em cada rodada, escolhe a proposta do seu grupo, e a mesa vota. São necessários **3 dos 4 votos**.
- As decisões custam **capital** e alteram quatro indicadores: **Natureza, Economia local, Comunidade e Clima**.
- Se qualquer indicador chegar a zero, o barco afunda.

<div align="center">
  <img src="./preview/decisao.png" alt="Tela de escolha entre três propostas sobre o porto" width="100%">
</div>

### Personagens

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Personagem</th><th width="70%">Grupo representado</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Temó</strong></td><td>Liderança indígena</td></tr>
      <tr><td><strong>Helena</strong></td><td>Gestão pública</td></tr>
      <tr><td><strong>Ariel</strong></td><td>Pesquisa oceânica</td></tr>
      <tr><td><strong>Isadora</strong></td><td>Setor privado</td></tr>
    </tbody>
  </table>
</div>

<div align="center">
  <img src="./preview/personagem.png" alt="Apresentação da personagem Isadora Aguiar" width="49%">
  <img src="./preview/rodada.png" alt="Fala do personagem Temó Yaripo durante uma rodada" width="49%">
</div>

### Rodadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Tema</th><th width="70%">Propostas em disputa</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Transição energética</strong></td><td>Ampliar o terminal de petróleo, parque eólico offshore ou energia comunitária com mangue.</td></tr>
      <tr><td><strong>Pesca e uso do mar</strong></td><td>Ampliar a frota de arrasto, área marinha protegida ou acordo de pesca com a comunidade.</td></tr>
      <tr><td><strong>Depois da COP31</strong></td><td>Esperar o próximo acordo global, grande obra de contenção ou rede costeira com auditoria.</td></tr>
    </tbody>
  </table>
</div>

#### Exemplo: Rodada 1

A pauta é energia, com uma ressaca a caminho da costa. O parque eólico parece a opção mais fácil de defender, por se tratar de energia limpa. No meio da negociação, porém, uma das lideranças pergunta: limpa para quem? As turbinas dependem de mineração, exigem manutenção que emite CO₂ e duram cerca de 20 a 25 anos, ou menos quando enfrentam tempestades e salinidade. O jogador percebe, assim, que nenhuma fonte de energia é isenta de custos: se não pesa no solo, pesa na atmosfera.

### Pontuação

Ao final, o jogo apresenta um balanço da jornada, com até três estrelas e **100 pontos**:

- **Indicadores:** até 70 pontos.
- **Escolhas:** até 24 pontos.
- **Capital restante:** até 6 pontos.

### Glossário

O glossário integrado reúne os termos de cada rodada, como licenciamento, aval comunitário e fiscalização, e destaca o que está em discussão no momento. O vocabulário da gestão costeira aparece junto da decisão que o exige, sem interromper a partida para pesquisas.

<div align="center">
  <img src="./preview/glossario.png" alt="Janela do glossário do jogo" width="100%">
</div>

---

## 🛠️ Tecnologias Utilizadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Categoria</th><th width="70%">Tecnologias</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Frontend</strong></td><td><code>HTML5</code>, <code>CSS3</code>, <code>JavaScript Vanilla</code></td></tr>
      <tr><td><strong>Ícones</strong></td><td><code>SVG</code> embutido no código</td></tr>
      <tr><td><strong>Tipografia</strong></td><td><code>Google Fonts</code> (Fraunces, Lora e Inter)</td></tr>
      <tr><td><strong>Progresso da partida</strong></td><td><code>sessionStorage</code></td></tr>
    </tbody>
  </table>
</div>

---

## 🎨 Design e Experiência do Usuário

- Ilustrações para cada personagem e caixas de diálogo temáticas.
- Tela em formato 16:9, com aviso para virar o celular.
- Botão de tela cheia, com tela de carregamento "Zarpando".
- Animações reduzidas para quem ativa a preferência "reduzir movimento" no sistema.

---

## Principal Aprendizado

Uma decisão boa para um indicador raramente é boa para todos. Ao precisar convencer outros três grupos, o jogador compreende que **governança é, antes de tudo, negociação**. Jogar uma negociação ensina o que a leitura sobre ela raramente alcança.

---

*Trabalho acadêmico desenvolvido para a unidade curricular Tecnologias e Estratégias para Gestão de Sistemas Marinhos e Costeiros - Unifesp (2026).*
