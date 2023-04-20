# 회원 기능
## 회원 가입
  - POST /api/members/signup: 회원 가입
## 로그인/로그아웃
  - POST /api/members/signin: 로그인
  - POST /api/members/signout: 로그아웃
## 회원 정보 수정/탈퇴
  - PUT /api/members/{memberId}: 회원 정보 수정
  - DELETE /api/members/{memberId}: 회원 탈퇴

# 문제 기능
## 문제 등록/수정/삭제
  - POST /api/problems: 문제 등록
  - PUT /api/problems/{problemId}: 문제 수정
  - DELETE /api/problems/{problemId}: 문제 삭제

## 문제 조회(카테고리, 난이도, 검색 등)
  - GET /api/problems: 문제 목록 조회(카테고리, 난이도, 검색 등)
  - GET /api/problems/{problemId}: 문제 상세 조회

## 문제 풀이 기록(정답/오답)
  - POST /api/problems/{problemId}/solve: 문제 풀이 기록 등록
  - GET /api/problems/{problemId}/solve: 문제 풀이 기록 조회

# 복습 기능
## 복습 기록 조회(문제, 날짜, 시간대 등)
  - GET /api/reviews: 복습 기록 조회(문제, 날짜, 시간대 등)
## 복습 알림 기능(알림 설정, 전송)
  - POST /api/reviews/alerts: 복습 알림 설정
  - PUT /api/reviews/alerts/{alertId}: 복습 알림 수정
  - DELETE /api/reviews/alerts/{alertId}: 복습 알림 삭제
# 오답노트
## 오답노트 작성/수정/삭제
  - POST /api/problems/{problemId}/notes: 오답노트 작성
  - PUT /api/problems/{problemId}/notes/{noteId}: 오답노트 수정
  - DELETE /api/problems/{problemId}/notes/{noteId}: 오답노트 삭제
# 관리자 기능
## 회원 관리(조회, 삭제, 권한 부여/제거)
  - GET /api/admin/members: 회원 목록 조회
  - DELETE /api/admin/members/{memberId}: 회원 삭제
## 문제 관리(조회, 삭제)
  - GET /api/admin/problems: 문제 목록 조회
  - DELETE /api/admin/problems/{problemId}: 문제 삭제