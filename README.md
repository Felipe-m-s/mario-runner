# 🍄 Mario Runner

[![Jogar agora](https://img.shields.io/badge/▶️_Jogar_agora-GitHub_Pages-success?style=for-the-badge)](https://felipe-m-s.github.io/mario-runner/)

Um jogo de corrida infinita inspirado no clássico Mario, feito **somente com HTML, CSS e JavaScript puro** — sem bibliotecas, sem frameworks e sem etapa de build. Abra o `index.html` e jogue.

👉 **[Jogue online aqui](https://felipe-m-s.github.io/mario-runner/)**

![Gameplay do Mario Runner](docs/gameplay.png)

> Projeto educacional, sem fins comerciais. Mario e seus elementos pertencem à Nintendo.

---

## 🎮 Como jogar

| Ação | Teclado | Celular / Mouse |
|------|---------|-----------------|
| Começar / Pular | Qualquer tecla | Toque ou clique na tela |
| Pulo duplo | Pressione de novo no ar | Toque de novo no ar |
| Jogar novamente | Qualquer tecla | Toque na tela |

**Objetivo:** desviar dos canos o maior tempo possível, coletando moedas 🪙 pelo caminho.

## ✨ Funcionalidades

- **Pulo duplo** com física real (gravidade e velocidade de pulo)
- **Canos aleatórios**, com tamanhos e intervalos diferentes a cada partida
- **Moedas** flutuantes que exigem bons pulos para serem coletadas
- **Dificuldade progressiva**: o jogo acelera conforme você avança
- **Ciclo dia e noite** a cada 5 pontos, com sol, lua, estrelas e transições suaves
- **Recorde salvo** no navegador (`localStorage`)
- **Responsivo**: ocupa a tela inteira e funciona em computador e celular
- **Imagens embutidas** em base64: o jogo roda com apenas 3 arquivos

## 🚀 Como executar

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/felipe-m-s/mario-runner.git
   ```
   ```bash
   cd mario-runner
   ```
2. Abra o arquivo `index.html` no navegador (no Linux: `xdg-open index.html`).

Pronto. Não precisa instalar nada nem rodar servidor.

## 📁 Estrutura do projeto

```
.
├── index.html   # Estrutura da página (tabuleiro, HUD, mensagens)
├── style.css    # Visual: cenário, dia/noite, HUD e animações
├── script.js    # Lógica do jogo (loop, física, colisão, pontuação)
└── README.md
```

## 🧠 Como funciona

- **Loop do jogo:** usa `requestAnimationFrame` com *delta time*, então a velocidade é a mesma em telas de 60 Hz, 120 Hz ou 144 Hz.
- **Física:** o Mario tem velocidade vertical e sofre gravidade a cada quadro; o contador de pulos permite no máximo dois.
- **Colisão:** teste de caixas retangulares (AABB) entre o Mario e cada cano, com uma hitbox um pouco menor que a imagem, para a colisão parecer justa.
- **Pontuação:** cada cano ultrapassado vale 1 ponto. O recorde considera `pontos + 5 × moedas`.
- **Dificuldade:** a velocidade dos canos aumenta continuamente e o intervalo entre eles diminui na mesma proporção.

## 🛠️ Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 🗺️ Próximos passos

- [ ] Efeitos sonoros e música
- [ ] Inimigos (Goomba, Koopa) e power-ups
- [ ] Botão de pausa
- [ ] Menu inicial com seleção de personagem
- [ ] Placar online

## 📄 Licença

Código sob licença [MIT](LICENSE). Personagens e sprites pertencem à Nintendo e são usados apenas para fins educacionais.

## 👨‍💻 Desenvolvedor

| [![Felipe Martins dos Santos](https://github.com/Felipe-m-s.png?size=120)](https://github.com/Felipe-m-s) |
|:---:|
| [![GitHub](https://img.shields.io/badge/GitHub-Felipe--m--s-181717?style=for-the-badge&logo=github)](https://github.com/Felipe-m-s) |
| [![LinkedIn](https://img.shields.io/badge/LinkedIn-Felipe%20Santos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipe-santos-053953206) |
