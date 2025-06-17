작성중..

## 팟
| 메서드 | 경로 | 설명 |
|--------|------------------------|-------------------------------|
`POST`| `/api/teams/{teamId}/parties` |팟 만들기
`GET`|  `/api/teams/{teamId}/parties` |팟 조회(전체,기간 별, 조건 별 등)
`GET`| `/api/teams/{teamId}/parties/{partyId}` |팟 상세 조회
`PUT`| `/api/teams/{teamId}/parties/{partyId}` |팟 수정하기
`DELETE` | `/api/teams/{teamId}/parties/{partyId}` |팟 삭제하기
`POST`| `/api/teams/{teamId}/parties/{partyId}/members` |팟 참여하기
`GET`| `/api/teams/{teamId}/parties/{partyId}/members` |팟 참여자 조회하기
`POST`| `/api/teams/{teamId}/parties/{partyId}/restaurants`|후보 식당 추가하기
`POST`| |투표하기
`POST`| |투표 확정
`POST`| |정산 만들기
`POST`| |정산 요청하기
`PUT`| |정산 확정하기


## 소식
| 메서드 | 경로 | 설명 |
|--------|------------------------|-------------------------------|
`POST` | |소식 전송
`GET` | |소식 전체 조회