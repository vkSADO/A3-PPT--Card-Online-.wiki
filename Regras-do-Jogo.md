
## Estrutura da Partida
- Cada partida ocorre entre dois jogadores
- Não há espectadores
- Não há reconexão automática (versão inicial)

## Componentes
Cada jogador possui:
- Um deck de 10 cartas:
  - 4 Pedra
  - 3 Papel
  - 3 Tesoura
- Um marcador de pontos

## Objetivo
Ser o primeiro jogador a atingir 5 pontos.

## Fluxo da Rodada

### Compra
Cada jogador compra 1 carta do próprio deck e mantém em segredo.

### Anúncio
Cada jogador anuncia Pedra, Papel ou Tesoura.
O anúncio pode ser verdadeiro ou blefe.

### Acusação (opcional)
Cada jogador pode acusar o oponente de blefe.
- Apenas 1 acusação por rodada
- A acusação é secreta até a revelação

### Revelação
As cartas reais são reveladas simultaneamente.

### Resolução da Rodada
- Vitória sem blefe: +1 ponto
- Vitória com blefe: +2 pontos
- Derrota com blefe: −2 pontos
- Empate: ninguém pontua

### Resolução da Acusação
- Acusação correta: +1 ponto para o acusador e cancelamento do bônus de blefe do oponente
- Acusação errada: −2 pontos
- Acusação correta + vitória: +2 pontos
- Acusação errada + derrota: −3 pontos
- Acusação em empate: +1 ponto

### Descarte
A carta utilizada é descartada.
O deck não é reembaralhado.
Ao ficar sem cartas, o jogador perde 1 ponto por turno sem carta.