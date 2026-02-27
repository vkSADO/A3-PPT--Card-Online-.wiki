
O sistema adota uma arquitetura cliente-servidor com backend distribuído em nuvem.

## Cliente
- Desenvolvido em Godot Engine com C#
- Responsável apenas pela interface do usuário
- Envia intenções do jogador ao servidor
- Não contém lógica crítica de regras

## Backend
- Desenvolvido em ASP.NET Core
- Atua como autoridade única do jogo
- Responsável por:
  - Autenticação
  - Pareamento de jogadores
  - Execução das regras
  - Sincronização das rodadas
  - Persistência de dados

## Comunicação
- HTTP/REST para autenticação e gerenciamento
- SignalR para comunicação síncrona em tempo real

## Persistência
- Banco NoSQL distribuído
- Dados persistidos:
  - Usuários mínimos
  - Partidas
  - Histórico de resultados