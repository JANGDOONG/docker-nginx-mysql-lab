# Nginx + MySQL (Docker Compose)

## 목적
- Docker Compose로 web + db 환경을 구성
- 컨테이너는 휘발성이므로 설정과 데이터를 외부로 분리
- 민감정보는 .env로 관리하고 GitHub에는 포함하지 않음

## 구성
- web: nginx
- db: mysql
- db_data: MySQL 데이터 영속화를 위한 named volume

## 파일 구조
- docker-compose.yml : 전체 서비스 설계도
- nginx/default.conf : nginx 설정 파일 (read-only 마운트)
- .env : DB 계정/비밀번호 등 민감정보 (로컬 전용)
- .gitignore : .env Git 추적 제외

## 실행 방법

    docker compose up -d
    docker compose ps
    curl -i http://localhost:8080

## 볼륨 검증 (DB 데이터 유지 확인)
- MySQL 컨테이너에서 테스트 데이터를 생성한다.
- 컨테이너를 삭제 후 재생성한다.
- 동일한 데이터가 유지되는 것을 확인한다.

### 검증 절차

    docker exec -it db-mysql mysql -ujangdong -p dongdb

    CREATE TABLE test (id INT PRIMARY KEY, msg VARCHAR(50));
    INSERT INTO test VALUES (1, 'hello volume');
    SELECT * FROM test;

    docker compose down
    docker compose up -d
    docker exec -it db-mysql mysql -ujangdong -p dongdb -e "SELECT * FROM test;"

## 보안 고려
- .env로 민감정보 분리 후 .gitignore로 GitHub 노출 방지
- DB 포트를 외부에 노출하지 않고 내부 네트워크로만 통신
- nginx 설정 파일을 read-only(:ro)로 마운트하여 설정 위변조 방지

