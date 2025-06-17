
## 팟
| 메서드 | 경로 | 설명 |
|--------|------------------------|-------------------------------|
`POST`| `/api/teams/{teamId}/parties` |팟 만들기
`GET`|  `/api/teams/{teamId}/parties` |팟 조회(전체,기간 별, 조건 별 등)
`GET`| `/api/teams/{teamId}/parties/{partyId}` |팟 상세 조회
`PUT`| `/api/teams/{teamId}/parties/{partyId}` |팟 수정하기
`DELETE` | `/api/teams/{teamId}/parties/{partyId}` |팟 삭제하기

## 팟 참가
| 메서드 | 경로 | 설명 |
|--------|------------------------|-------------------------------|
`POST`| `/api/teams/{teamId}/parties/{partyId}/members` |팟 참여하기
`GET`| `/api/teams/{teamId}/parties/{partyId}/members` |팟 참여자 조회하기

## 팟 투표
| 메서드 | 경로 | 설명 |
|--------|------------------------|-------------------------------|
`GET`| `/api/teams/{teamId}/parties/{partyId}/votes` |팟 투표 정보 조회하기
`PUT`| `/api/teams/{teamId}/parties/{partyId}/votes/{voteId}` |팟 투표 정보 수정하기
`POST`| `/api/teams/{teamId}/parties/{partyId}/votes/{voteId}/candidates`|후보 식당 추가하기
`DELETE`| `/api/teams/{teamId}/parties/{partyId}/votes/{voteId}/candidates/{candidateId}` |후보 식당 삭제하기
`POST`| `/api/teams/{teamId}/parties/{partyId}/votes/{voteId}/records` |투표하기

## 팟 정산
| 메서드 | 경로 | 설명 |
|--------|------------------------|-------------------------------|
`POST`| `/api/teams/{teamId}/parties/{partyId}/settlements` |정산 만들기
`POST`| `/api/teams/{teamId}/parties/{partyId}/settlements/{settlementId}/shares`  |정산 요청하기
`PUT`| `/api/teams/{teamId}/parties/{partyId}/settlements/{settlementId}` |정산 완료하기


## 소식
| 메서드 | 경로 | 설명 |
|--------|------------------------|-------------------------------|
`POST` | `/api/notices` |소식 전송
`GET` |  `/api/notices` |소식 전체 조회