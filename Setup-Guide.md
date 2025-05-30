## EC2 인스턴스
```bash
- 개발 및 작업, 웹 서비스를 위한 서버

- 인스턴스 생성
$ 이름 : add_more
$ AMI : Ubuntu Server 24.04 LTS(HVM), SSD Volume Type
$ 아키텍쳐 : 64bit(x86)
$ 인스턴스 유형 : t2.medium ( 2vCPU / 4GB RAM / 0.0611 USD per hour )
$ key pair : add_more (.pem)
$ 보안 그룹 : 지정 중
$ storage : 8GB
$ 인스턴스 개수 : 2
```

## AWS RDS
```bash
$ 엔진 유형 : postgreSQL
$ 엔진 버전 : PostgreSQL 17.2-R2
$ 템플릿 : 프리티어
$ 가용성 및 내구성 : 단일 AZ DB 인스턴스 (1개)
$ DB인스턴스 식별자 : ADD-MORE
$ 마스터 사용자 이름 : add_more
$ 인스턴스 : db.t4g.micro (2vCPUs / 1gb RAM / 2,085Mbps
$ 할당 스토리지 : 20gb
$ 포트 : 5432
```

## BACKEND
```bash
$ git clone ssh~
$ cd backend
$ pdm install
$ source .venv/bin/activate
```
## FRONTEND
```bash
$ git clone ssh~
$ cd frontend/my-app
$ pnpm install
```

