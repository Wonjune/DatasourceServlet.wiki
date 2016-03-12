###1. 톰캣서버 설정
  - context.xml 파일에 아래부분을 추가한다.
```
    <Resource name="jdbc/studydb" auth="Container" type="javax.sql.DataSource"
              maxActive="10" maxIdle="3" maxWait="10000" username="study"
              password="study" driverClassName="com.mysql.jdbc.Driver"
              url="jdbc:mysql://localhost/studydb" closeMethod="close" />
```

###2. Resource 태그의 속성들
  - name : JNDI 이름. Context의 lookup()을 사용하여 자원을 찾을 때 사용. java:comp/env 디렉토리에서 찾을수 있음
  - auth : 자원관리의 주체. Application 또는 Container가 가능
  - type : 자원의 타입. 패키지 이름을 포함한 클래스 이름(fully-qualified java class name)
  - driverClassName : JDBC 드라이버 클래스의 이름. 패키지 이름 포함
  - url : DB 커넥션 URL
  - username : DB 사용자 이름
  - password : DB 사용자 암호
  - maxActive : DataSource로 부터 꺼낼 수 있는 커넥션의 최대 개수. 기본값은 8개
  - maxIdle : DataSource에서 유지될 수 있는 사용하지 않는 커넥션의 최대 개수. 최대 개수 초과시 반납되는 커넥션은 닫음. 기본값은 8개
  - maxWait : 발급한 커넥션 갯수가 최대값에 도달한 상태에서 다시 커넥션을 요청할 경우 커넥션을 준비하기 위해 기다리는 최대 밀리초. 최대 밀리초가 넘었는데도 반납되는 커넥션이 없으면 예외를 던진다. 기본값은 -1로서 커넥션 반납시까지 무제한 대기
  - closeMethod : 톰캣 서버가 종료될 때, 자원 해제를 위해서 호출하는 메서드. 매개변수가 없어야 함. 

###3. 웹어플리케이션 설정
  - web.xml 파일에 아래와 부분을 추가한다.
```
 <re