# docker 실행
- /local 폴더 이동
- docker-compose up -d
  - 수행 내용
    - mysql run
    - drop table & create table
    - load csv

# docker mysql 접속
<img width="429" alt="image" src="https://github.com/user-attachments/assets/7bf090d9-dab3-4bf2-8b28-4297ac260fe7">

- exec 탭
- 명령어 mysql -u root -p
- 비밀번호 rootpassword 입력
- 데이터베이스 변경
  - use mydb 


# mysql select 시 한글 "?" 로 보이는 현상 해결 

<img width="1371" alt="image" src="https://github.com/user-attachments/assets/11b5319d-5820-4895-be10-a4d479f64870">


- 임시 해결책
  - 쿼리 실행전 다음 명령어 수행
  - SET NAMES utf8mb4;