# ⚡ NEON DASH

> **Um jogo Endless Runner 2D com estética Synthwave / Cyberpunk, áudio sintetizado em tempo real e suporte completo a controles (USB/Bluetooth), desenvolvido 100% em tecnologias Web front-end.**

---

## 🎯 Sobre o Projeto

O **NEON DASH** é um jogo de ação e reflexo inspirado em clássicos como *Geometry Dash* e *Chrome Dino*, projetado para rodar diretamente no navegador sem necessidade de servidores ou dependências externas, sendo ideal para hospedagem via **GitHub Pages**.

O jogador controla um cubo cibernético em alta velocidade através de **5 Setores progressivos**, desviando de obstáculos geométricos, coletando orbes de energia para multiplicar combos, ativando power-ups e cumprindo missões dinâmicas para subir de patente e desbloquear novos núcleos visuais.

---

## ✨ Funcionalidades Principais

* **🕹️ Física Responsiva & Movimentação Avançada:**
  * Pulo variável (segurar o botão aumenta a altura do salto).
  * **Pulo Duplo** com indicador visual de propulsores no HUD.
  * **Dash Aéreo** com impulso horizontal, onda de choque e invulnerabilidade momentânea.
* **🌆 Progressão por 5 Setores & Mudança Atmosférica:**
  * Avance do *Setor 01 (Subúrbios Neon)* até o *Setor 05 (Ômega Infinito)* com transições suaves de céu, sol synthwave, horizonte urbano e grade 3D.
* **⚡ Power-ups & Sistema de Combo:**
  * **Orbes de Energia:** Aumentam o multiplicador de pontos de `x1` até `x8`.
  * **Escudo Protetor:** Absorve uma colisão e destrói o obstáculo.
  * **Ímã de Orbes:** Atrai automaticamente os orbes próximos por 7 segundos.
  * **Boost Pads:** Pistas luminosas no chão que concedem bônus instantâneos.
* **🎯 Missões Dinâmicas, Patentes & Skins Desbloqueáveis:**
  * 3 missões ativas por partida que promovem o jogador de *Novato* a *Mestre Overdrive* e liberam núcleos exclusivos (*Gold Overlord* e *Prism Overdrive*).
* **🎮 Suporte a Controles (Gamepad API):**
  * Menu de configurações para alternar entre **Teclado/Toque**, **Controle com Fio (USB)**, **Controle Sem Fio (Bluetooth)** ou **Automático**, incluindo detector em tempo real e resposta háptica (**vibração/rumble**).
* **🔊 Áudio Procedural (Web Audio API):**
  * Trilha synthwave pulsante e efeitos sonoros gerados 100% via código JavaScript, sem necessidade de arquivos `.mp3` ou `.wav`.
* **🏆 Persistência de Dados (LocalStorage):**
  * Salva automaticamente o **Top 5 Recordes Locais**, skins desbloqueadas, total de missões concluídas e preferências de controle.

---

## 🎮 Controles

| Ação | Teclado | Mouse / Touch | Controle (Xbox / PS / Genérico) |
| :--- | :---: | :---: | :---: |
| **Pular / Pulo Duplo** | `Espaço`, `↑` ou `W` | Clique ou Toque na tela | `A` / `X` / `R1` / `D-Pad ↑` |
| **Dash Aéreo** | `Shift`, `↓` ou `S` | — | `B` / `O` / `R2` |
| **Pausar / Missões** | `P` ou `ESC` | Botão `⏸` no topo | `Start` / `Options` |
| **Reinício Rápido** | `R` ou `Espaço` | Botão *Jogar Novamente* | `A` / `X` |

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 Canvas 2D:** Renderização gráfica a 60 FPS com efeitos de brilho neon, partículas, ondas de choque e parallax multi-camadas.
* **CSS3 Moderno:** Interface responsiva com efeito *Glassmorphism*, animações suaves e tipografia arcade (*Orbitron* & *Plus Jakarta Sans*).
* **JavaScript (ES6+ Orientado a Objetos):** Arquitetura modular dividida em gerenciadores de Áudio, Ambiente, Efeitos, Jogador, Entidades e Loop Principal.
* **Web Audio API & Gamepad API:** Síntese sonora nativa e integração direta com controles físicos.

---

## 🚀 Como Executar ou Publicar no GitHub Pages

1. Faça o download ou clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/neon-dash.git
   ```
2. Para jogar localmente, basta abrir o arquivo `index.html` em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).
3. Para publicar online no **GitHub Pages**:
   * Acesse **Settings** > **Pages** no seu repositório do GitHub.
   * Em **Source**, selecione a branch `main` e a pasta `/ (root)`.
   * Clique em **Save** e acesse o link gerado pelo GitHub!

---

## 👨‍💻 Autor

Desenvolvido como projeto prático de desenvolvimento de jogos Web.