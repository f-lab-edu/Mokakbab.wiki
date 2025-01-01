# Home
[🏠 Home](Home)

## 📜 API 명세서
- [API 명세서](https://github.com/f-lab-edu/Mokakbab/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C)
  - [로그인 (Auth) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8-(Auth)-API)
  - [사용자(Members) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90(Members)-API)
  - [모집글(Articles) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%AA%A8%EC%A7%91%EA%B8%80(Articles)-API)
  - [모각밥 참여 (Participations) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%AA%A8%EA%B0%81%EB%B0%A5-%EC%B0%B8%EC%97%AC-(Participations)-API)


## 📊 ERD (Entity Relationship Diagram)

아래는 프로젝트 데이터베이스 설계 ERD입니다:

- [ERD](https://github.com/f-lab-edu/Mokakbab/wiki/%F0%9F%93%8A-ERD-(Entity-Relationship-Diagram))

## 🚀 부하테스트와 성능개선
- [환경과 개요](https://github.com/f-lab-edu/Mokakbab/wiki/%ED%99%98%EA%B2%BD%EA%B3%BC-%EA%B0%9C%EC%9A%94)
### 📈 성능 개선 단계
- [V1](https://github.com/f-lab-edu/Mokakbab/wiki/V1)
   - ✅ [게시물 리스트 가져오기](https://github.com/f-lab-edu/Mokakbab/wiki/%EA%B2%8C%EC%8B%9C%EB%AC%BC%EB%A6%AC%EC%8A%A4%ED%8A%B8%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)
       - ✅ [k6 부하 테스트 결과](https://github.com/f-lab-edu/Mokakbab/wiki/%EA%B2%8C%EC%8B%9C%EB%AC%BC%EB%A6%AC%EC%8A%A4%ED%8A%B8%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0#k6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC)
       - ✅ [프로파일링 결과 및 개선 사항](https://github.com/f-lab-edu/Mokakbab/wiki/%5B%EA%B2%8C%EC%8B%9C%EB%AC%BC%EB%A6%AC%EC%8A%A4%ED%8A%B8%5D%ED%94%84%EB%A1%9C%ED%8C%8C%EC%9D%BC%EB%A7%81-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EA%B0%9C%EC%84%A0-%EC%82%AC%ED%95%AD)

   - ✅ [특정 게시물의 모각밥 참여 리스트 가져오기](https://github.com/f-lab-edu/Mokakbab/wiki/%ED%8A%B9%EC%A0%95-%EA%B2%8C%EC%8B%9C%EB%AC%BC%EC%9D%98-%EB%AA%A8%EA%B0%81%EB%B0%A5-%EC%B0%B8%EC%97%AC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)
       - ✅ [k6 부하 테스트 결과](https://github.com/f-lab-edu/Mokakbab/wiki/%ED%8A%B9%EC%A0%95-%EA%B2%8C%EC%8B%9C%EB%AC%BC%EC%9D%98-%EB%AA%A8%EA%B0%81%EB%B0%A5-%EC%B0%B8%EC%97%AC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0#k6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC)
       - [프로파일링 결과 및 개선 사항](https://github.com/f-lab-edu/Mokakbab/wiki/%5B%EB%AA%A8%EA%B0%81%EB%B0%A5%EC%B0%B8%EC%97%AC%EB%A6%AC%EC%8A%A4%ED%8A%B8%5D%ED%94%84%EB%A1%9C%ED%8C%8C%EC%9D%BC%EB%A7%81-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EA%B0%9C%EC%84%A0-%EC%82%AC%ED%95%AD)
      
   - ✅ [회원가입](https://github.com/f-lab-edu/Mokakbab/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
       - ✅ [k6 부하 테스트 결과](https://github.com/f-lab-edu/Mokakbab/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85#k6-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC)
       - [프로파일링 결과 및 개선 사항](https://github.com/f-lab-edu/Mokakbab/wiki/%5B%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%5D%ED%94%84%EB%A1%9C%ED%8C%8C%EC%9D%BC%EB%A7%81-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EA%B0%9C%EC%84%A0-%EC%82%AC%ED%95%AD)
   - [게시물 이미지 업로드 api]()
       

- [V2 API 개선 결과](#https://github.com/f-lab-edu/Mokakbab/wiki/V2-API-%EA%B0%9C%EC%84%A0-%EA%B2%B0%EA%B3%BC)
   - ✅ [게시물 리스트 API 성능 개선](https://github.com/f-lab-edu/Mokakbab/wiki/%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-API-%EA%B0%9C%EC%84%A0)
   - ✅ [특정 게시물의 모각밥 참여 리스트 API 성능 개선](https://github.com/f-lab-edu/Mokakbab/wiki/%ED%8A%B9%EC%A0%95-%EA%B2%8C%EC%8B%9C%EB%AC%BC%EC%9D%98-%EB%AA%A8%EA%B0%81%EB%B0%A5-%EC%B0%B8%EC%97%AC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%08API-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)

## 📖 Rule
- [Rule](Rule)
- [GitHub Rule](GitHub-Rule)
- [Commit Convention](Commit-Convention)
- [Coding Convention](Coding-Convention)


<!--
  - [결제 (Payments) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EA%B2%B0%EC%A0%9C-(Payments)-API)
  - [댓글(Comments) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%8C%93%EA%B8%80(Comments)-API)
-->