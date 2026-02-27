
O sistema utiliza um banco NoSQL com modelo flexível.

## Collections principais

### Users
- id
- externalProviderId
- createdAt

### Matches
- id
- playerA
- playerB
- status
- winner
- createdAt

### Rounds
- id
- matchId
- roundNumber
- actions
- result