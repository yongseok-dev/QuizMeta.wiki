# Table
## member
- id: 회원 고유 번호 (PK)
- email: 회원 이메일 주소 (UNIQUE 제약 조건)
- password: 회원 비밀번호
- name: 회원 이름
- created_at: 회원 가입 일시 (기본값: 현재 시각)
- updated_at: 회원 수정 일시
- deleted_at: 회원 삭제 일시

## problem
- id: 문제 고유 번호 (PK)
- member_id: 문제 작성자의 회원 고유 번호 (FK)
- category_id: 문제 카테고리의 고유번호 (FK)
- question: 문제 내용
- answer: 문제 정답
- type: 문제 유형 (선다형, OX형, 단답형, 서술형 등)
- created_at: 문제 가입 일시 (기본값: 현재 시각)
- updated_at: 문제 수정 일시
- deleted_at: 문제 삭제 일시

## category
- id: 카테고리 고유 번호 (PK)
- name: 카테고리 이름(NOT NULL)
- created_at: 카테고리 가입 일시 (기본값: 현재 시각)
- updated_at: 카테고리 수정 일시
- deleted_at: 카테고리 삭제 일시

## choice
- id: 보기 고유 번호 (PK)
- problem_id: 보기가 속한 문제의 고유 번호 (FK)
- choice: 보기 내용
- is_correct: 보기가 정답인지 여부 (Boolean)
- created_at: 회원 가입 일시 (기본값: 현재 시각)
- updated_at: 회원 수정 일시
- deleted_at: 회원 삭제 일시

## solve
- id: 문제 푼 기록의 고유 아이디 (PK)
- member_id: 문제를 푼 회원의 아이디 (FK)
- problem_id: 푼 문제의 아이디 (FK)
- is_correct: 문제를 맞췄는지 여부 (Boolean)
- note: 문제를 푸는 도중 작성한 메모
- created_at: 문제를 푼 일시 (기본값: 현재 시각)
- updated_at: 문제를 푼 기록 수정 일시
- deleted_at: 문제를 푼 기록 삭제 일시

## note
- id: 오답노트의 고유 아이디 (PK)
- member_id: 오답노트를 작성한 회원의 아이디 (FK)
- problem_id: 오답노트를 작성한 문제의 아이디 (FK)
- content: 오답노트의 내용
- created_at: 오답노트를 작성한 일시 (기본값: 현재 시각)
- updated_at: 오답노트 수정 일시
- deleted_at: 오답노트 삭제 일시

## review
- id: 리뷰의 고유 아이디 (PK)
- member_id: 리뷰를 작성한 회원의 아이디 (FK)
- problem_id: 복습 대상이 되는 문제의 아이디 (FK)
- content: 리뷰의 내용
- next_review_at: 다음 복습 일시
- interval: 복습 간격
- repetition: 복습 반복 횟수
- easiness_factor: 기억 난이도 계수
- created_at: 리뷰를 작성한 일시 (기본값: 현재 시각)
- updated_at: 리뷰 수정 일시
- deleted_at: 리뷰 삭제 일시

## alert 
- id: 알림 아이디 (PK)
- member_id: 알림을 받을 유저 아이디 (FK)
- message: 알림 메시지
- created_at: 알림 생성 일시 (기본값: 현재 시각)
- updated_at: 알림 읽은 일시 (null: 읽지 않음)
- deleted_at: 알람 삭제 일시