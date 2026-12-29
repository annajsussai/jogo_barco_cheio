<div align="center">
  <img src="./preview/logo.svg" width="380" alt="Barco Cheio">
  <p><strong>Articule, negocie e decida o futuro da nossa costa. Todos no mesmo barco!</strong></p>
  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26" alt="HTML5">
    <img src="https://img.shields.io/badge/CSS3-1572B6" alt="CSS3">
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E" alt="JavaScript">
    <img src="https://img.shields.io/badge/Ano-2026-006400" alt="Ano 2026">
  </p>
  <p><a href="https://annajsussai.github.io/jogo_barco_cheio/"><strong>🔗 Acesse o projeto</strong></a></p>
</div>

**Barco Cheio** é um jogo educativo de negociação sobre a gestão da zona costeira. Ambientado na **COP 31**, coloca o jogador em uma mesa redonda com quatro grupos, cada um com personagem, objetivo e recursos próprios.

Feito em HTML, CSS e JavaScript puro, o jogo transforma a **policentricidade** em experiência: governo, ciência, setor privado e comunidades tradicionais têm interesses legítimos, e nenhum tem todo o poder. O público-alvo são jovens a partir de 16 anos, educadores e pessoas interessadas no futuro da zona costeira.

O projeto de extensão foi criado na unidade curricular **Tecnologias e Estratégias para Gestão de Sistemas Marinhos e Costeiros** (Unifesp), ministrada pelo Prof. Renzo, e a autora participou do seu desenvolvimento.

## Personagens

- **Temó** - liderança indígena
- **Helena** - gestão pública
- **Ariel** - pesquisa oceânica
- **Isadora** - setor privado

<div align="center">
  <img src="./preview/personagem.png" alt="Apresentação da personagem Isadora Aguiar" width="49%">
  <img src="./preview/rodada.png" alt="Fala do personagem Temó Yaripo durante uma rodada" width="49%">
</div>


## Etapas do Jogo

1. **Transição energética** - petróleo, eólica offshore ou energia comunitária com mangue
2. **Pesca e uso do mar** - arrasto, área protegida ou acordo de pesca
3. **Depois da COP31** - próximo acordo global, obra de contenção ou rede costeira
4. **Balanço final** - até três estrelas e 100 pontos

<div align="center">
  <img src="./preview/decisao.png" alt="Tela de escolha entre três propostas sobre o porto" width="100%">
</div>

## 🐱‍💻 Funcionalidades Principais

- **Mesa de negociação** - o jogador escolhe a proposta do seu grupo, que precisa de 3 dos 4 votos
- **Capital e indicadores** - as decisões custam capital e afetam Natureza, Economia local, Comunidade e Clima; se um indicador zerar, o barco afunda
- **Pontuação** - até 70 pontos pelos indicadores, 24 pelas escolhas e 6 pelo capital restante
- **Glossário integrado** - reúne os termos de cada rodada e destaca o que está em discussão
- **Tela cheia** - com tela de carregamento "Zarpando"

<div align="center">
  <img src="./preview/glossario.png" alt="Janela do glossário do jogo" width="100%">
</div>


## 🛠️ Tecnologias Utilizadas

### Base
- **HTML5** - uma página para a abertura, cada rodada e o balanço final
- **CSS3** - visual do jogo e variáveis de cor
- **JavaScript (Vanilla)** - votação, indicadores e pontuação

### Recursos
- **SVG** - ícones
- **sessionStorage** - progresso da partida
- **Google Fonts** - tipografia (Fraunces, Lora e Inter)


## 🎨 Design e UX/UI

### Identidade Visual
- Paleta em tons de areia, verde e azul-petróleo, com dourado de destaque
- Ilustrações para cada personagem e cenário, por **Giuliana Xavier** e **Mariana Prata Leite**

### Layout & Responsividade
- Tela em formato 16:9
- Aviso para virar o celular

### Interações
- Caixas de diálogo temáticas para cada grupo
- Botão de tela cheia

### Acessibilidade
- Respeita a preferência "reduzir movimento" do sistema
- Rótulos ARIA e foco visível

---

*Trabalho acadêmico desenvolvido para a unidade curricular Tecnologias e Estratégias para Gestão de Sistemas Marinhos e Costeiros - Unifesp (2026).*
