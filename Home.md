Welcome to the TIL wiki!

# TODO
## 설계
- 목표를 구체화 하기(github template)
- 일관성 있는 프로젝트 진행을 위한 규칙 정하기(Conventions)
- 구현 기능을 좀 더 가독성 있게 표현해보기(Mermaid Chart)
- 도메인 경계별 Package 구조 설계하기
- 무분별한 Lombok 사용으로 인해 발생할 수 있는 문제 알아보기
- Redis Key format

## 인증/인가
- JWT를 이용한 인증/인가 플로우 정리
- JWT + Spring Security를 이용한 인증/인가 서버 구현
- Spring Security 기반 프로젝트의 TC 작성법(@WithAnonymousUser)
- 인증 후 SecurityContextHolder에 저장된 Principal에 조금 더 쉽게 접근하기

## 구현
- 일관성 있는 예외 처리를 위한 Exception Handler 구성하기

## Test
- 빠르게 실행하고 안전하게 리팩토링 할 수 있는 환경 구성하기(Test Code, TDD, DDD)
- Junit5의 편리한 기능 알아보기
  - https://github.com/choi-ys/develop-memo/tree/master/session07_develop/part02_junit/junit5/src/test/java/io/example/lifecycle/step01_base_junit5
  - [Assertions](https://github.com/choi-ys/develop-memo/blob/master/session10_nextstep/step01.precourse/mission04_assertj.md)
  - Test Life Cycle(@Before*, @After*)
  - Nested Test
  - Parameterzied Test
- Layer별 Test Case 작성이 필요한 설정 알아보기
- TC 작성을 위해 공통적으로 필요한 설정 추출하기
- @WebMvcTest를 조금 더 쉽게 접근하기(RequestBuilder)
- 매번 SpringContext를 로드하는 테스트 수행 속도 개선하기
- TestContainer

## 동작 원리
- @Trasactional의 동작 원리 알아보기
- PersistContext의 동작 원리 알아보기
- Spring Proxy의 동작 원리 알아보기
- Dispatcher Servlet 의 동작 원리 알아보기
- MySQL Lock의 종류와 동작 원리 알아보기

## 자세히 살펴보기
- CheckException과 UnCheckedException 살펴보기
- Isolation Level에 따른 문제점과 해결 방안 알아보기
- GC 알아보기
- IO와 NIO, Blocking과 NonBlocking 알아보기

## 한걸음 더
- JIT Compiler와 GraalVM, HotSpot JVM 살펴보기
- Project Loom 살펴보기

## API Docs
- TC 기반의 API 문서화를 위한 openapi3 + redoc

## Config
- application 구동에 필요한 properties를 가독성 있게 구성해보기(spring:config.activate.on-profile과 spring.profiles.group

## Build
- Docker Image 경량화를 위한 Multi Stage Build
- Jib을 이용한 Application Dockerizing
- PR 시점에 작성된 Test Code 자동 수행 및 Report 하기(github actions)
- 개발 환경과 배포 환경을 가깝게(Docker, Docker Compose)

## AWS
- 실습 환경을 위한 VPC 구성 (public/private subnet, NAT)
- 실습 환경을 위한 RDS 구성 (utf8mb4 parameter group, cluster) 
- 실습 환경을 위한 Elastic Cache 구성(Single or cluster 비교)
- 가독성과 일관성 있는 실습환경 구성을 위한 IaC(Terraform)

## Logging
- Logback
- API G/W

## Monitoring
- Application 상태 진단하기(prometheus, grapana)
- 지연 구간 발견하기 (Trace)

## 성능 테스트
- 시나리오 별 성능 테스트 (k6)

## Server
- Redis
- Kafka

## Devops
- Docker
- K8s
- Helm
- ArgoCD

## MSA
- Service Discovery
- API G/W


---
## Spring 3.3.1의 Pageable 변경 사항
- @EnableSpringDataWebSupport(PageSerializationMode = VIA_DTO)
- 여러 Redis Configurations을 설정하는 방법 : RedisCacheManager.withInitialCacheConfigurations
- RedisSerializer.json() 사용시 주의 사항 : Spring Security 적용된 Project의 경우 Redis에 Session 정보를 저장하는 과정에서 usernamepasswordAuthenticationToken 생성 시 no Creators, like default constructor exist, cannot deserialize from Object value(no delegate- or property-based Creator) 예외 발생에 주의