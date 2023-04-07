### 문제 상황

repository에서 nativeQuery를 사용하기 위해 Entity에서 DTO와 매핑을 하고 api를 호출했는데 다음과 같은 에러가 발생하였다.

![에러메세지.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/239454df-cd5f-4db8-a2a2-b2468a326f65/%EC%97%90%EB%9F%AC%EB%A9%94%EC%84%B8%EC%A7%80.png)

- Entity 매핑 코드

![nativeQuery 매핑 코드.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ec209f52-97a6-4522-a358-e77858966cf0/nativeQuery_%EB%A7%A4%ED%95%91_%EC%BD%94%EB%93%9C.png)

- RankingDTO 코드
    
    ![RankingDTO 코드.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dd2b6cb6-84a1-458a-a46a-d16124ca43a7/RankingDTO_%EC%BD%94%EB%93%9C.png)
    

### 해결 방안

다음과 같이 RankingDTO 필드와 매핑 코드의 컬럼 순서를 같게 하니 문제가 해결되었다.