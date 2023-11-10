토이프로젝트 3단계 API 명세서

## 여행(Trip)
* [`/trips` - 여행 등록](여행등록)
* [`/trips?` - 여행 전체 조회](여행전체조회)
* [`/trips/{id}` - 여행 단일 조회](여행단일조회)
* [`/trips/{id}` - 여행 수정](여행수정)

## 여정(Itinerary)
* [`/itineraries` - 여정 리스트 등록](여정리스트등록)
* [`/itineraries/{id}` - 여정 수정](여정수정)

## 회원가입, 로그인(Auth)
* [`/auth/signup` - 회원가입](회원가입)
* [`/auth/login` - 로그인](로그인)

## 좋아요(Like)
* [`/trips/{id}/likes` - 여행 좋아요 등록](여행좋아요등록)
* [`/trips/{id}/likes` - 여행 좋아요 취소](여행좋아요취소)
* [`/trips/liked` - 사용자가 좋아요 한 여행 전체 조회](사용자좋아요여행전체조)

## 댓글(Comment)
* [`/trips/{id}/comments` - 여행 댓글 등록](여행댓글등록)
