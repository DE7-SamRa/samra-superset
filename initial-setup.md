# Initial-Setup
본 페이지에서는 설치 과정을 설명함

## EC2 인스턴스
- OS : Ubuntu
- Amazon Machine Image(AMI) : Ubuntu Server 24.04 LTS
- Instance : m7i-flex.large (프리 티어 기준 사용 가능한 고성능 인스턴스)
- Storage : 30GiB (충분한 공간을 주지 않으면 compose 시 용량 초과로 인해 실패)
- Inbound Rules : 0.0.0.0:8088 (Superset 사용을 위한 8088 포트 개방)

## Docker & Superset 설치
두 공식 홈페이지의 설명에 따라 install_airflow.sh 작성
- Docker : https://docs.docker.com/engine/install/ubuntu/#upgrade-docker-engine-1
- Superset : https://superset.apache.org/docs/6.0.0/installation/docker-compose

### 1. sh 파일 실행
로컬에 git clone을 하였다면, ```Installing Superset``` 단계는 주석처리 후 진행
```
sh install_superset.sh
```
### 2. 설정 추가
./superset/docker/docker-init.sh 수정을 통해 아이디 및 비밀번호 변경
```
38번째 줄
ADMIN_PASSWORD="${ADMIN_PASSWORD:-yourpassword}"
57번째 줄
--username yourusername
```
Superset에서 Snowflake Database를 사용하기 위해 ./superset/docker/requirements-local.txt 파일을 생성 후 두 줄 추가
```
snowflake-sqlalchemy
snowflake-connector-python
```

### 3. Superset 실행
build를 실행하는 docker compose 진행
```
sudo docker compose -f docker-compose-image-tag.yml up -d --build
```
