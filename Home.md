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

### Action Worker
Action워커도 결과적으로 상태를 Mongodb에 적재하는 것이 목표입니다.
[BaseActionHandler](https://github.com/planetarium/mimir/blob/main/Mimir.Worker/ActionHandler/BaseActionHandler.cs)를 상속받은 [ItemSlotStateHandler](https://github.com/planetarium/mimir/blob/main/Mimir.Worker/ActionHandler/ItemSlotStateHandler.cs)같은 핸들러들이 상태를 적재합니다.
LagacyAddress의 상태들은 Diff처럼 완벽하게 업데이트 해야될 상태를 리스팅할 수 없습니다. 따라서 Tx 리스트를 쿼리해서 받아온 다음 해당 Tx에서 실행된 액션 리스트를 보고 해당 액션 리스트에서 업데이트가 될 가능성을 지닌 상태를 전부 업데이트 합니다.

## Initializer
위 두가지 방식의 워커로 상태를 실시간으로 업데이트할 수 있습니다. 하지만 워커가 돌기 시작한 블록 이후의 변화된 상태만 적재하기 때문에 이전에 상태에 대해서는 MongoDB에 존재하지 않습니다.
그래서 [SnapshotInitializer](https://github.com/planetarium/mimir/blob/main/Mimir.Initializer/Initializer/SnapshotInitializer.cs)를 통해 체인에 존재하는 모든 상태를 최초 한번 순회하며 업데이트 해줘야합니다.

## Worker 정리
Mimir가 동작하는 방식은 간단합니다. Initializer로 최초 모든 상태를 조회해 MongoDB에 저장한 다음 Worker들이 최신 상태로 계속 업데이트를 해주는 방식으로 실시간 데이터를 제공합니다.

# Graphql
이제 MongoDB에 저장한 상태를 GQL을 통해 조회를 해야합니다. 하지만 나인크로니클 체인에 있는 상태는 너무 많아 그에 대응하는 스키마를 전부 만들어서 GQL로 제공하기에는 시간이 너무 오래걸립니다.
그래서 Mimir는 [hotchocolate](https://chillicream.com/docs/hotchocolate/v15)을 사용해 스키마를 상태 모델을 통해 Generate해서 제공합니다.
하지만 [Lib9c에 존재하는 상태 모델](https://github.com/planetarium/lib9c/tree/development/Lib9c/Model)들을 그대로 사용할 순 없습니다.
그래서 Hot Chocolate이 원하는 구조로 모델을 재정의해 만들어두었습니다. https://github.com/planetarium/mimir/blob/main/Lib9c.Models/States
이 모델을 통해 상태를 그대로 GQL 쿼리로 조회할 수 있습니다. https://github.com/planetarium/mimir/blob/main/Mimir/GraphQL/Queries/Query.cs