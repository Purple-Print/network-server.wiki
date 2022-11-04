### Spring Security Forbidden 403에러
![image](https://user-images.githubusercontent.com/70558461/199870937-b3ffe2c6-da30-43cf-b3c5-ba885939bdb7.png)
위 사진과 같이 권한을 설정함

<pre>
<code>
public enum UserRole {
    USER("USER"), ROLE_ADMIN("ADMIN");

    private String text;
    UserRole(String text) {this.text = text;}

    public String getText() { return text; }
}
</code>
</pre>

위와 같이 사용자 권한을 부여했을 때 권한이 일치해도 403 forbidden 에러가 발생함
![image](https://user-images.githubusercontent.com/70558461/199872592-a0f58812-0247-4bc6-bd2b-969b85b561ed.png)


## Spring Security는 config에서 정의한 권한이 USER인 경우 토큰에서 추출한 권한은 ROLE_USER인지 확인함

### 문제 해결

<pre>
<code>
public enum UserRole {
    ROLE_USER("ROLE_USER"), ROLE_ADMIN("ROLE_ADMIN");

    private String text;
    UserRole(String text) {this.text = text;}

    public String getText() { return text; }
}
</code>
</pre>

### ROLE_ 이라는 접두어가 자동으로 붙어서 권한을 확인하기 때문에 DB에 권한을 저장하는 경우에도 ROLE_ 접두어를 붙여서 저장해야함

### 해결 후 결과
![image](https://user-images.githubusercontent.com/70558461/199872748-4a7a4e42-1a3a-4cea-b2b0-4fd8dc89a0d8.png)


[참고 자료](https://ruzun88.github.io/spring/security/403-forbidden.html#filter-%E1%84%83%E1%85%B3%E1%86%AF%E1%84%8B%E1%85%A7%E1%84%83%E1%85%A1-%E1%84%87%E1%85%A9%E1%84%80%E1%85%B5)