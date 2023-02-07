<div  align="center">
  <img width="40%" src=" " alt="">
</div>
<p align="center">
  <img width="383" alt="스크린샷" src="https://user-images.githubusercontent.com/109403559/210197169-d2ebddb1-9ba5-4999-b759-63ce4349bc65.png"/>
</p>
</br>
<h3 align="center"> StackOverflow Clone </h3>
<br>


## 📂Project Information

<br>

- **팀 명 :**  Team 신스틸러
- **프로젝트 명 :** 스택오버플로우 클론코딩
- **프로젝트 기간 :** 2022.12.15 - 2022.01.02
- **팀원 :** 김태현(팀장), 이민훈(부팀장), 진희주, 김혜인, 전예린, 권해정
- **발표 문서 :** [💁🏻 사용자 요구사항 명세서 ](https://docs.google.com/spreadsheets/d/168JUeKaabCkAvCFBatJvYupZNaH3dFTM/edit?usp=sharing&ouid=109413448814502923968&rtpof=true&sd=true)
- **배포 링크 :** [💁🏻 배포 링크 ](http://pre26.s3-website.ap-northeast-2.amazonaws.com/)

본 프로젝트는 Stackoverflow 서비스를 모방하여 만들었습니다.

<br>

## 👨‍👩‍👧‍👦 Team

<br>

| 김태현<br>(BE, 팀장) | 이민훈<br>(FE,부팀장) | 진희주<br>(BE) | 김혜인<br>(BE) | 전예린<br>(FE) | 권해정<br>(FE) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img alt="김태현" src="https://user-images.githubusercontent.com/96982575/210198376-8791b7b8-ceda-4248-a8b9-e820d7a68966.jpg" height="100" width="100"> | <img alt="이민훈" src="https://user-images.githubusercontent.com/96982575/210198509-d3b3be53-0542-4f01-9b4b-a34d5f4251de.jpg" height="100" width="100"> | <img alt="진희주" src="https://user-images.githubusercontent.com/96982575/210198379-c536d038-bf25-4bce-bd67-1e057626bddf.jpg" height="100" width="100"> | <img alt="김혜인" src="https://user-images.githubusercontent.com/96982575/210198512-645a7014-5d90-4f4d-83d8-ac644aa4c05c.png" height="100" width="100"> | <img alt="전예린" src="https://user-images.githubusercontent.com/96982575/210198515-b8223c5b-e652-42e9-92f5-08dba32fb832.jpeg" height="100" width="100"> | <img alt="권해정" src="https://user-images.githubusercontent.com/109403559/210201071-ac78b5fd-19a5-42ab-830d-b8ab56558209.jpg" height="100" width="100">
| [@taebong98](https://github.com/taebong98) |    [@lmimoh](https://github.com/lmimoh) | [@jinhuiju](https://github.com/jinhuiju) | [@gimhae-person](https://github.com/gimhae-person) | [@sweetyr928](https://github.com/sweetyr928) | [@dongrri22](https://github.com/dongrri22)
|<p align="left">- Question CRUD기능 <br/> - AWS(EC2,RDS) <br/> - 배포환경 구축 </p>|<p align="left">- PL 수행 <br/>- APP 설계 및<br/>공통 모듈 구현 <br/> s3 배포  </p>|<p align="left">- Answer CRUD 기능 <br/>- AWS(EC2,RDS)<br/> - 배포환경 구축 </p>|<p align="left"> <br/>- Member CRUD 기능 <br/> - JWT 적용 <br/>- AWS(EC2,RDS) <br/> - 배포환경 구축 </p>|<p align="left">- 룸 CRUD 기능<br/>- 룸 관련 제한 기능<br/>- 날씨 외부 API</p>|

<br>

## 📊Database ERD

<br>

> 데이터 테이블은 다음과 같이 설정했습니다.

![Untitled](https://user-images.githubusercontent.com/110888559/210211757-f987c4a5-30ad-48e5-92ba-af4791b7457b.png)

현재는 vote테이블을 분리하지 않고 구현해 중복 투표가 가능합니다. <br>
회원의 중복투표를 막기 위해 설계한 question_vote, answer_vote 테이블은 구현 진행 중에 있습니다.

<br>


## 📖API Document

<br>

> API 문서는 다음의 링크에서 확인 가능합니다.

<br>


[📖 26조 Stackoverflow 클론 코딩 api문서 확인하기](http://43.200.68.32:8080/swagger-ui.html)

<br>

## 🔍Functions

<br>

>Member
- 회원 가입
- 회원 정보 수정
- 로그인
- 마이페이지 조회
- 회원 전체 조회 (구현중)
- 회원 탈퇴

<br>

>Question
- 질문 등록
- 질문 수정
- 질문 전체 조회
- 질문 상세 조회
- 질문 삭제
- 질문 추천/비추천

<br>

>Answer
- 답변 등록
- 답변 수정
- 답변 삭제 
- 답변 추천/비추천

<br>

## 📚Tech Stacks

<br>

<div align=center> 
  <img src="https://img.shields.io/badge/java-007396?style=for-the-badge&logo=java&logoColor=white"> 
  <img src="https://img.shields.io/badge/html5-E34F26?style=for-the-badge&logo=html5&logoColor=white"> 
  <img src="https://img.shields.io/badge/css-1572B6?style=for-the-badge&logo=css3&logoColor=white"> 
<br>

  <img src="https://img.shields.io/badge/mysql-4479A1?style=for-the-badge&logo=mysql&logoColor=white">  
  <img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=black"> 
  <img src="https://img.shields.io/badge/amazonaws-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white">
  <img src="https://img.shields.io/badge/springsecurity-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white">
<br>

  <img src="https://img.shields.io/badge/javascript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">  
  <img src="https://img.shields.io/badge/springboot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
  <img src="https://img.shields.io/badge/apache tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=white">
  <img src="https://img.shields.io/badge/git-F05032?style=for-the-badge&logo=git&logoColor=white">