Welcome to the TIL wiki!

# TODO
## 인증/인가
- JWT를 이용한 인증/인가 플로우 정리
- JWT + Spring Security를 이용한 인증/인가 서버 구현
- Spring Security 기반 프로젝트의 TC 작성법(@WithAnonymousUser)
- 인증 후 SecurityContextHolder에 저장된 Principal에 조금 더 쉽게 접근하기

## AWS
- 실습 환경을 위한 VPC 구성 (public/private subnet, NAT)
- 실습 환경을 위한 RDS 구성 (utf8mb4 parameter group, cluster) 
- 실습 환경을 위한 Elastic Cache 구성(Single or cluster 비교)
- 가독성과 일관성 있는 실습환경 구성을 위한 IaC(Terraform)

## Build
- Docker Image 경량화를 위한 Multi Stage Build
- Jib을 이용한 Application Dockerizing

## Config
- application 구동에 필요한 properties를 가독성 있게 구성해보기(spring:config.activate.on-profile과 spring.profiles.group

## API Docs
- 문서 기반의 프로젝트 구현을 위한 github template 알아보기
- TC 기반의 API 문서화를 위한 openapi3 + redoc

## Test
- 명확한 구현 및 오류 조기 발견을 위한 Test Case 작성
- Layer별 Test Case 작성이 필요한 설정 알아보기
- TC 작성을 위해 공통적으로 필요한 설정 추출하기
- @WebMvcTest를 조금 더 쉽게 접근하기(RequestBuilder)