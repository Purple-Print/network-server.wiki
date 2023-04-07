### 문제 상황

repository에서 nativeQuery를 사용하기 위해 Entity에서 DTO와 매핑을 하고 api를 호출했는데 다음과 같은 에러가 발생하였다.
![에러메세지](https://user-images.githubusercontent.com/70558461/230583410-949f412a-c2e7-497a-8cdc-3ef713aeada2.png)


- Entity 매핑 코드

![nativeQuery 매핑 코드](https://user-images.githubusercontent.com/70558461/230583375-aa07380e-0d09-4432-9e40-1b9f0ff16ebb.png)


- RankingDTO 코드
    
![RankingDTO 코드](https://user-images.githubusercontent.com/70558461/230583247-2e776095-48cc-4ed1-8149-4eb1f29a3644.png)


### 해결 방안

![매핑 코드](https://user-images.githubusercontent.com/70558461/230583228-5ca104c7-a7c3-419b-bf61-7b810a29e3ea.png)

다음과 같이 RankingDTO 필드와 매핑 코드의 컬럼 순서를 같게 하니 문제가 해결되었다.