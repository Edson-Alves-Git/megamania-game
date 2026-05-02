# Mega Mania - O Macaco Atirador 🐒🍌

Este é um jogo de tiro (shmup) de tela fixa inspirado no clássico "Megamania" do Atari. O jogador controla um macaco que precisa defender seu território atirando bananas contra ondas de inimigos (gatos, cachorros, patos, coelhos e galinhas).

## 🚀 Como Jogar

O jogo é uma aplicação web estática, o que significa que não precisa de instalação complexa ou servidor de banco de dados.

### Passo a Passo:

1.  **Baixe o projeto** ou clone o repositório:
    ```bash
    git clone https://github.com/Edson-Alves-Git/megamania-game.git
    ```
2.  Navegue até a pasta do projeto.
3.  **Abra o arquivo `index.html`** diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).
    *   *Dica: Você pode simplesmente arrastar o arquivo `index.html` para uma aba do seu navegador.*
4.  Clique no botão **"▶ JOGAR"** na tela inicial.

### Controles:
*   **Setas Esquerda/Direita (ou A/D):** Movimentam o macaco.
*   **Barra de Espaço:** Atira bananas.
*   **Dispositivos Móveis:** Arraste o dedo na tela para mover e toque para atirar.

## 🛠️ Tecnologias Utilizadas
*   **HTML5 Canvas**: Para renderização gráfica de alta performance.
*   **JavaScript (Vanilla)**: Lógica do jogo, sistemas de colisão e estados.
*   **Web Audio API**: Geração de efeitos sonoros procedurais (sem arquivos externos de áudio).
*   **CSS3**: Estilização da interface e efeitos de brilho (glow) neon.

## 🕹️ Mecânicas
*   **Barra de Energia**: Diminui constantemente. Elimine os inimigos rapidamente para repor sua energia ao passar de fase.
*   **Vidas**: Você começa com 3 corações. O contato com inimigos ou projéteis inimigos remove uma vida.
*   **Ondas Progressivas**: A cada nível, a quantidade de inimigos aumenta (até 20) e eles se tornam mais rápidos.

---
Desenvolvido com foco em estética Pixel Art 8-bit.
