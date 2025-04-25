# How mimir works
Mimir는 나인크로니클 체인의 데이터를 쉽게 조회할 수 있도록 MongoDB에 데이터를 적재해두고 GQL을 통해 제공합니다.
[Mimir.Worker](https://github.com/planetarium/mimir/tree/main/Mimir.Worker)는 MongoDB에 저장하는 역할을 하며 [Mimir](https://github.com/planetarium/mimir/tree/main/Mimir)에서 Graphql을 제공합니다.
<img width="844" alt="image" src="https://github.com/user-attachments/assets/7f9a4456-a2a1-4af8-96ee-acd8dcfda7f8" />

이렇게 나인크로니클 체인(Headless)에서는 조회하기 힘든 랭킹이나 상점의 데이터를 MongoDB의 인덱스를 통해 빠른 속도로 조회할 수 있습니다.
<img width="1649" alt="image" src="https://github.com/user-attachments/assets/cfcc1ab6-ee66-48eb-b107-dea936b698d2" />

## Worker
먼저 데이터를 조회하려면 데이터가 저장되어있어야합니다. 워커는 크게 두가지 방식으로 데이터를 MongoDB에 적재합니다.
1. Diff Query를 통한 업데이트
2. Tx분석을 통한 업데이트

1번의 경우 [Account Address](https://docs.libplanet.io/5.5.1/api/Libplanet.Action.State.IAccount.html)가 분리되어있는 [Avatar](https://github.com/planetarium/lib9c/blob/development/Lib9c/Model/State/AvatarState.cs), [WorldInformation](https://github.com/planetarium/lib9c/blob/development/Lib9c/Model/WorldInformation.cs)같은 상태에서 사용할 수 있으며 2번의 경우에는 LagacyAddress에 존재하는 상태를 업데이트할 때 사용할 수 있습니다.

### Diff Worker
Headless에는 `accountDiff`로 n블록에서 n + n블록까지의 변화를 확인할 수 있는 쿼리가 있습니다.
<img width="1867" alt="image" src="https://github.com/user-attachments/assets/279b2ff1-bab7-4a7b-9c5f-ad6303e1cb5d" />
체인에서 변경되는 모든 상태들을 확인해 실시간으로 업데이트하는건 불가능하기 때문에 Diff 워커들은 이 쿼리를 활용해 업데이트해야하는 상태를 리스팅합니다.
[BaseDiffHandler](https://github.com/planetarium/mimir/blob/main/Mimir.Worker/Handler/BaseDiffHandler.cs)를 상속받아 [AgentStateHandler](https://github.com/planetarium/mimir/blob/main/Mimir.Worker/Handler/AgentStateHandler.cs)같은 형태로 만들어집니다.
이 diff 워커들은 아래와 같은 과정을 거쳐 데이터를 저장합니다.
```mermaid
flowchart TD
    A[Run diff query to list addresses to update] --> B[Decode Bencodex values into objects]
    B --> C[Convert objects to JSON]
    C --> D[Store JSON data in MongoDB]
```


