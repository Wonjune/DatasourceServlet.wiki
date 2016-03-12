### 1. 개요
  - JDBC를 사용하기 위해 JDBC API에 따라 작성한 구현체인 JDBC 드라이버가 필요한 것처럼 DataSource를 사용하기 위해서는 javax.sql 패키지의 구현체가 필요
  - DataSource 를 사용하기 위해 우선 라이브러리를 다운로드하여 웹프로젝트에 적용 필요

### 2. DBCP 라이브러리 다운로드
  - http://commons.apache.org 에 접속 후 컴포넌트 목록에서 DBCP를 선택
  - Downloads 링크에서 최신본(이번 프로젝트의 경우는 commons-dbcp-1.4-bin.zip 파일) 다운로드
  - JDK 1.5 이하를 사용하는 경우는 DBCP 1.3 버전을 사용할 것
  - 다운로드 파일의 압축을 풀고 commons-dbcp-1.4.jar 파일을 WEB-INF/lib 폴더로 넣는다.

### 3. Pool 라이브러리 다운로드
  - http://commons.apache.org 에 접속 후 컴포넌트 목록에서 Pool를 선택
  - Downloads 링크에서 commons-pool-1.6.zip 파일) 다운로드(DBCP 1.4에서는 Pool 2.0 이상 버전을 사용할 수 없음)
  - 다운로드 파일의 압축을 풀고 commons-pool-1.6.jar 파일을 WEB-INF/lib 폴더로 넣는다.