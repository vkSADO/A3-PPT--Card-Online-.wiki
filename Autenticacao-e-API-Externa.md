
O sistema não possui cadastro local de usuários.
A autenticação é obrigatória e realizada exclusivamente via conta Google.

## Fluxo de Autenticação
1. O cliente solicita login com Google
2. O usuário autentica-se
3. O Google retorna um ID Token
4. O cliente envia o token ao backend
5. O backend valida o token junto à API externa
6. O backend gera um JWT interno
7. O JWT é utilizado nas demais requisições

## Dados Persistidos
- Identificador interno do usuário
- Identificador do provedor externo
- Data do primeiro login

Nenhuma senha ou dado sensível é armazenado.