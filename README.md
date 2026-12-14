# BACKROOMS DOOM — Level 0 Protocol

Jogo de tiro em primeira pessoa (FPS) escrito **100% em HTML, CSS e JavaScript nativo**, sem dependências externas e sem necessidade de `npm`, compiladores ou servidores especiais. Combina a jogabilidade e a barra de status clássica de *Doom* (1993) com a estética dos *Backrooms*: paredes mono-amarelas, carpetes úmidos, teto acústico com lâmpadas fluorescentes piscando, zumbido elétrico de 60 Hz e filtro opcional de filmadora VHS.

---

## Como Executar o Jogo

Não é preciso instalar nada! Escolha qualquer uma das opções abaixo:

### Opção 1: Jogar online
1. Clique [aqui](https://xboard.github.io/backrooms-doom/) ou navegue até [https://xboard.github.io/backrooms-doom/](https://xboard.github.io/backrooms-doom/)  e divirta-se.

### Opção 2: Abrir diretamente no navegador (Recomendado)
1. Baixe ou clone este repositório.
2. Dê um **duplo clique** no arquivo `index.html` (ou arraste-o para dentro de uma aba do Chrome, Firefox, Edge ou Safari).
3. Jogue imediatamente — tudo funciona offline via `file://`.

### Opção 3: Via servidor HTTP local (Opcional)
Se preferir servir via HTTP local usando Python ou qualquer servidor estático:

```bash
python3 -m http.server 8080
```

Depois acesse `http://localhost:8080` no navegador.

*(Nota: o arquivo `index.html` é totalmente autocontido e usa apenas APIs nativas do navegador: HTML5 Canvas 2D, Web Audio API e Pointer Lock API.)*

---

## Modos de Jogo

No menu inicial, você pode escolher entre dois modos:

- **Labirinto Infinito (Procedural):** Gera dinamicamente saguões com pilares, corredores amarelos interligados, zonas de carpete encharcado, salas escuras e lâmpadas fluorescentes instáveis. É possível informar uma **Seed** numérica para repetir o mesmo labirinto ou gerar uma seed aleatória. Ao alcançar a porta de saída verde, uma nova profundidade é criada preservando suas armas, munição e saúde.
- **Setores Fixos:** Campanha dividida em três setores temáticos:
  1. **Nível 0 — O Saguão Infinito:** Papel de parede mono-amarelo clássico e salas de manutenção escuras.
  2. **Nível 0.2 — Setor Remodelado:** Corredores apertados com falha elétrica e luzes estroboscópicas.
  3. **Nível 1 — Zona Habitável:** Galpão subterrâneo em concreto úmido até a saída final Async.

---

## Controles

> **Dica:** Após iniciar uma partida, clique dentro da tela do jogo para travar o cursor do mouse (*Pointer Lock*) e mirar livremente.

| Tecla / Comando | Ação |
| :--- | :--- |
| `W` `A` `S` `D` ou `↑` `↓` | Movimentar e esquivar |
| `Mouse` (ou `←` `→`) | Mirar / Girar câmera |
| `Clique Esquerdo` | Atirar / Golpear |
| `Shift` | Correr |
| `E` ou `Espaço` | Abrir portas / Atravessar porta de saída |
| `F` | Ligar / Desligar lanterna |
| `1` `2` `3` `4` | Trocar de arma |
| `Tab` ou `M` | Exibir / Ocultar o Automapa |
| `V` | Ativar / Desativar filtro Camcorder VHS |
| `P` ou `Esc` | Pausar o jogo |

---

## Arsenal, Itens e Entidades

### Armas
1. **Pé de Cabra (`1`):** Ataque corpo a corpo infinito, útil para economizar munição.
2. **Pistola 9mm (`2`):** Precisa e confiável para corredores longos.
3. **Escopeta Pump (`3`):** Disparo de 7 projéteis com alto dano a curta distância.
4. **Submetralhadora MP5 (`4`):** Alta cadência de tiro contra grupos de entidades.

### Suprimentos
- **Água de Amêndoa:** Restaura `+25` de saúde e `+15%` de bateria da lanterna.
- **Kit Médico Async:** Restaura `+45` de saúde.
- **Colete Hazmat:** Adiciona `+50` de proteção.
- **Munição / Cartuchos / Baterias:** Reabastecem balas 9mm, cartuchos calibre 12 e carga da lanterna.
- **Cartões de Acesso (Amarelo / Vermelho):** Destrancam portas de segurança nos setores fixos.

### Entidades
- **Bacteria (Howler):** Ágil e agressiva nos corredores amarelos iluminados.
- **Smiler:** Oculta-se em salas completamente escuras com olhos e sorriso brilhantes; use a lanterna (`F`) para detectar o ambiente antes de avançar.
- **Skin-Stealer:** Resistente e perigosa em combates próximos.
