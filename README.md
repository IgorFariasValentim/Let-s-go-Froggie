# 🐸 Let's Go Froggie

Jogo 2D de plataforma e aventura desenvolvido no **GameMaker** utilizando **GML (GameMaker Language)**.

---

## 🎮 Visão Geral

Projeto estruturado com foco em exploração de fases, diálogos com NPCs, coleta de itens, combate/desvio de inimigos e progressão por salas.

### 🗺️ Salas (`rooms/`)
- `rm_telainicial` — Tela inicial do jogo
- `rm_fases` — Seleção / estrutura de fases
- `rm_parque` — Fase do parque
- `rm_floresta` — Fase da floresta

### 🧩 Principais Mecânicas e Sistemas
- **Jogador e Movimentação:** Máquina de estados (`scripts/player_states`), câmera (`obj_camera`) e rastro de dash (`obj_rastrodash`)
- **Interface e Fluxo:** Menu (`obj_menusin`), pausa (`obj_pause`), HUD de vida (`obj_hud_vida`), inventário (`obj_inventario`) e transições de fase (`obj_transition_next`, `obj_transition_restart`)
- **Diálogos e NPCs:** Sistema de diálogo (`obj_dialogo`, `scr_dialogo`) com múltiplos personagens
- **Obstáculos e Progressão:** Plataformas móveis (`obj_flyplataform_h`, `obj_flyplataform_v`), armadilhas, espinhos, baús (`obj_bau`), chaves e portas (`obj_chave`, `obj_cadeado`, `obj_portacomchave`) e coletáveis (`obj_moeda`, `obj_maca`)
- **Inimigos:** Diversos tipos como `obj_aranha`, `obj_caracol`, `obj_esqueleto`, `obj_fantasma`, `obj_mosq`, `obj_ratue` e variantes de sapos

---

## 🛠️ Como Abrir o Projeto

1. Instale o **GameMaker** (IDE oficial).
2. Clone este repositório:
   ```bash
   git clone https://github.com/IgorFariasValentim/Let-s-go-Froggie.git
   ```
3. Abra o arquivo `Lets go Froggie Project.yyp` pelo GameMaker e execute o projeto (`F5`).
