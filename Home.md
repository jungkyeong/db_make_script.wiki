## 사용법
1. db_table_make.sh 파일에서 생성하고자 하는 테이블과 DB 명을 아래의 변수에 수정

`CREATE_TARGET_TABLE="test_table" # insert your create target table`
`CREATE_TARGET_DB="test_db" # insert your create target db`

2. 테이블에 사용하고자 하는 컬럼명 설정 -> 아래의 커맨드에 생성하고자 하는 컬럼명의 이름과 타입을 맞춰서 수정
`CREATE TABLE public.$CREATE_TARGET_TABLE(`
    `index serial PRIMARY KEY,`
    `test_string VARCHAR(32),`
    `test_time TIMESTAMP`
    `);`


## 스크립트 동작 flow
1. 로컬에 있는 postgresql DB를 사용자가 패스워드를 입력하여 초기 생성되어 있는 admin 계정으로 접근
2. DB와 테이블이 중복 생성되어 있는지 확인 -> 동일한 명의 테이블이 있다면 종료
3. 데이터베이스가 생성되었고 테이블이 없다 판단되면 테이블 생성
