# 요약

|구분|상세|URI|
|---|---|:---|
|회원가입|계정 선택|[GET] /oauth2/authorization/google|
| |회사 이름 검색하기|[GET] /api/companies?name=%s|
| |팀 검색|[GET] /api/companies?company-id=%dname=%s|
| |회원가입 (회원 정보 저장)|[POST] /api/auth/sing-up|
| |구글 연동 해제| |
|마이|혼밥 모드 ON/OFF|[PUT] /api/me/meal/alone|
| |알러지, 비선호 음식 수정|[PUT] /api/me/meal/tags|
| |로그아웃|[POST] /api/auth/sign-out|
| |탈퇴|[DELETE] /api/auth/account|
|리뷰|리뷰 작성하기|[POST] /api/teams/{team-id}/restaurants/{restaurant-id}/reviews|
| |리뷰 조회하기|[GET] /api/teams/{team-id}/restaurants/{restaurant-id}/reviews|
| |리뷰 상세 조회| |
| |리뷰 수정|[PUT] /api/teams/{team-id}/restaurants/{restaurant-id}/reviews/{review-id}|
| |리뷰 삭제|[DELETE] /api/teams/{team-id}/restaurants/{restaurant-id}/reviews/{review-id}|
| |리뷰 등록|[POST] /api/teams/{team-id}/restaurants/{restaurant-id}/reviews|
|기타|이미지 등록을 위한 URL 발급|[GET] /api/images/uri|
| |이미지 삭제|[DELETE] `/api/images`|


# 1. 회원가입
## 1-1. 계정 선택
회원 버튼을 누르면, 구글 계정 선택 페이지로 redirect 됩니다.<br>
이후 계정을 누르면, 모여락 DB에 계정이 없을 때, 정보가 내려옵니다. 계정이 있을 때 로그인에 성공합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td>
   
   ![image](https://github.com/user-attachments/assets/9fe794af-4192-4340-8f09-6ecf2af7f851)
  </td>
  <td>
 
   
   ![image](https://github.com/user-attachments/assets/e2c00d84-afa2-442d-b239-4b7a5253a62b)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[GET] `/oauth2/authorization/google`</td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 1-2. 회사 이름 검색하기
회사 이름을 바탕으로, 모여락 DB에 저장 된 회사 List를 조회합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">
   
   ![image](https://github.com/user-attachments/assets/8524a11a-4212-4a6b-8383-c064e960838e)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[GET] `/api/companies?name=%s`</td>
 </tr>
 <tr>
  <td>요청 param</td>
  <td> 
   * name : String <br/>
     검색 하고자하는 회사 이름
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 1-3. 팀 검색
모여락 DB 상에 등록되어 있는 팀을 검색합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">
   
![image](https://github.com/user-attachments/assets/af71d026-79ad-4b1f-8fd6-e21dde7a4118)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[GET] `/api/companies?company-id=%dname=%s`</td>
 </tr>
 <tr>
  <td>요청 param</td>
  <td> 
   * company-id : Long <br/>
     검색 대상 회사 ID <br/>
   * name : String <br/>
     검색 하고자하는 팀 이름
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 1-4. 회원가입 (회원 정보 저장)
회원 테이블에 입력 된 정보를 저장힙니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">
   
![image](https://github.com/user-attachments/assets/f80fcf2d-436d-4e4a-8f75-64b80c83eb83)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[POST] `/api/auth/sing-up`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 1-5. 구글 연동 해제
회원 탈퇴 시, 연동 해제가 필요합니다.
이 부분은 추가로 작성할 예정입니다.

# 2. 마이
## 2-1. 혼밥 모드 ON/OFF 
혼밥 모드 ON/OFF 상태를 동기화합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">
   
![image](https://github.com/user-attachments/assets/a3a0968a-09b6-4985-9344-4fb6170c11aa)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[PUT] `/api/me/meal/alone`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 2-2. 알러지, 비선호 음식 수정
알러지와 비선호 음식을 수정합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">
   
![image](https://github.com/user-attachments/assets/cc939bd9-1a07-4d5a-bb2c-504c5b878aa4)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[PUT] `/api/me/meal/tags`</td>
 </tr>
 <tr>
  <td>요청 body</td>
    type : 관리를 위한 태그 (ALLERGY | DISLIKE)
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 2-3. 로그아웃
로그아웃을 하며, 토큰을 clear 합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

![image](https://github.com/user-attachments/assets/9493188f-d22d-4fc6-8c7a-c7beed3b58e6)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[POST] `/api/auth/sign-out`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 2-3. 탈퇴
회원을 탈퇴합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

![image](https://github.com/user-attachments/assets/f25dcbfc-0529-4aab-8139-724ea060e007)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[DELETE] `/api/auth/account`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

***

# 3. 리뷰
## 3-1. 리뷰 작성하기
리뷰를 작성합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

![image](https://github.com/user-attachments/assets/30fdebce-31bc-426f-b2b6-72cf937b06d7)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[POST] `/api/teams/{team-id}/restaurants/{restaurant-id}/reviews`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 3-2. 리뷰 조회하기
각 회사, 팀 내에서 등록한 리뷰를 리스트로 조회합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

![image](https://github.com/user-attachments/assets/15eb93ba-d977-4282-ad9c-040b1df49909)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[GET] `/api/teams/{team-id}/restaurants/{restaurant-id}/reviews`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 3-3. 리뷰 상세 조회
와이어 프레임만 봤을 때, 필요한지는 추가적으로 확인이 필요합니다.

## 3-4. 리뷰 수정
리뷰를 등록한 사람이, 리뷰 내용을 수정합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

-
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[PUT] `/api/teams/{team-id}/restaurants/{restaurant-id}/reviews/{review-id}`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 3-4. 리뷰 삭제
리뷰를 등록한 사람이, 리뷰를 삭제합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

-
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[DELETE] `/api/teams/{team-id}/restaurants/{restaurant-id}/reviews/{review-id}`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 3-5. 리뷰 등록
리뷰를 등록합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

![image](https://github.com/user-attachments/assets/368c347e-3d33-45c5-ba26-210fd3033bcd)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[POST] `/api/teams/{team-id}/restaurants/{restaurant-id}/reviews`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

***

# 4. 기타
## 4-1. 이미지 등록을 위한 URL 발급
이미지를 presigned URL 방식으로 등록하기 위해, 사전의 인증을 받은 URL을 조회합니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

![image](https://github.com/user-attachments/assets/5cec6626-0009-4e2e-b329-bd9d318d5aab)
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[GET] `/api/images/uri`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>

## 4-2. 이미지 삭제
등록 된 이미지를 삭제하기 위한 요청을 보냅니다.
<table>
 <tr>
  <th colspan="2">화면</th>
 </tr>
 <tr>
  <td colspan="2">

-
  </td>
 </tr>
 <tr>
  <td>요청 URI</td>
  <td>[DELETE] `/api/images`</td>
 </tr>
 <tr>
  <td>요청 body</td>
  <td> 
  </td>
 </tr>
 <tr>
  <td>응답</td>
  <td></td>
 </tr>
</table>
