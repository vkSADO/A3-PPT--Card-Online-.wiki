# Game Design Document (GDD)
## PPT Online – Pedra Papel Tesoura Card Game

## 1. Visão Geral

PPT Online é um jogo competitivo multiplayer 1v1 baseado em uma variação estratégica de Pedra–Papel–Tesoura, incorporando cartas, blefe e gestão limitada de recursos.

O jogo foi projetado para:
- Partidas curtas
- Decisões significativas
- Baixa complexidade mecânica
- Alta interação psicológica entre jogadores

---

## 2. Pilar de Design

- Informação imperfeita
- Blefe explícito
- Risco versus recompensa
- Pressão temporal
- Leitura do oponente

---

## 3. Público-Alvo

- Jogadores ocasionais
- Estudantes
- Usuários que buscam partidas rápidas
- Usuários sem interesse em cadastro complexo

---

## 4. Componentes do Jogo

Cada jogador possui:
- 1 deck com 10 cartas
  - 4 Pedra
  - 3 Papel
  - 3 Tesoura
- 1 marcador de pontos

O deck não é reembaralhado.

---

## 5. Objetivo do Jogo

Ser o primeiro jogador a atingir 5 pontos.

---

## 6. Fluxo de Rodada

1. Compra de carta
2. Anúncio (verdadeiro ou blefe)
3. Acusação opcional
4. Revelação simultânea
5. Resolução da rodada
6. Resolução da acusação
7. Descarte

---

## 7. Sistema de Pontuação

- Vitória sem blefe: +1 ponto
- Vitória com blefe: +2 pontos
- Derrota com blefe: −2 pontos
- Empate: 0 pontos

### Acusações
- Correta: +1 ponto e cancelamento do bônus do oponente
- Errada: −2 pontos
- Correta + vitória: +2 pontos
- Errada + derrota: −3 pontos
- Empate: +1 ponto

---

## 8. Condições Especiais

- Deck vazio: −1 ponto por turno sem carta
- Partida encerra automaticamente ao atingir 5 pontos

---

## 9. Experiência Esperada

O jogador deve sentir:
- Tensão ao anunciar
- Risco ao blefar
- Satisfação ao acusar corretamente
- Pressão conforme o deck se esgota

---

## 10. Escopo Atual

Este GDD descreve apenas o núcleo jogável.