## api 명세서 



|인덱스|기능명|설명|요청방식|restAPI|입력데이터(request)|반환데이터(response)|
|:-----:|:-----:|:-----:|:-------:|:-------:|:-------------------|:-------------------|
|회원 |
||로그인|일반 로그인기능|post|/login|LoginInfo{<br>email: email, <br> pwd : pwd <br>}|성공 : ok <br> 실패  : fail|
||로그인|소셜 로그인기능|post|/login/social|LoginInfo{<br>email: email, <br> pwd : pwd <br>}|성공 : ok <br> 실패  : fail|
||회원가입|일반 회원가입|post|/signUp|siginUpInfo{<br>email: email, <br> pwd : pwd <br> nickName : nickName <br>}|성공 : ok <br> 실패  : fail|
||이메일 중복체크| 회원가입, 정보수정, 비회원예약 시 <br> 이메일 중복체크|post|/email/check|emailInfo{<br> email : email <br> }|성공 : ok <br> 실패  : fail|
||이메일 인증코드 발송| 회원가입, 정보수정, <br> 비회원예약 시, 인증실패시 <br> 이메일 인증코드 발송|get|/email/code/send||성공 : ok <br> 실패  : fail|
||이메일 인증코드 체크| 회원가입, 정보수정, 비회원예약 시 <br> 이메일 인증코드체크|post|/email/code/check|emailCode{<br> emailCode : emailCode <br> }|성공 : ok <br> 실패  : fail|
||닉네임 추천| 미 중복되는 닉네임 자동 생성기 |post|/nickName/create|nickNameInfo{<br> nickName : nickName <br> }|성공 : ok <br> 실패  : fail|
||닉네임 중복체크| 회원가입, 정보수정 시 <br> 닉네임 중복체크|post|/nickName/check|nickNameInfo{<br> nickName : nickName <br> }|성공 : ok <br> 실패  : fail|
||비밀번호 재설정| 비밀번호 재설정 |post|/pwd/update|pwdUpdate{<br> pwd : pwd <br> }|성공 : ok <br> 실패  : fail|
||정보 수정| 정보 수정|put|/user/update|userUpdate{<br> email: email, <br> pwd : pwd <br> nickName : nickName <br> }|성공 : ok <br> 실패  : fail|
||회원 탈퇴| 회원 탈퇴 |delete|/user/withdrawal|userWithdrawal{<br> email: email, <br> }|성공 : ok <br> 실패  : fail|
||쿠폰 조회 | 쿠폰 조회 |post|/coupon/search|couponSearch{ <br> memNo: memNo, <br> }|성공 : ok  <br> coupon { <br> Name : name <br> couponNo: couponNo  <br> price : price <br>} <br> 실패  : fail|
||쿠폰 사용 | 쿠폰 사용 |put|/coupon/use|coupon/use{ <br> memNo: memNo, <br> couponNo: couponNo <br> }|성공 : ok  <br> 실패  : fail|
||챌린지 조회 | 각 챌린지 현황 조회 |post|/chal/search|chalSearch{ <br> memNo: memNo, <br> }|성공 : ok  <br> coupon { <br> Name : name <br> couponNo: couponNo  <br> price : price <br>} <br> 실패  : fail|
||챌린지 달성 | 챌린지 달성 |put|/chal/complete|chalComplete{ <br> memNo: memNo, <br> couponNo: couponNo <br> }|성공 : ok  <br> 실패  : fail|
||이용후기 `조회`| 이용후기 조회|get|/review|reviewSearch{ <br> resCode: resCode, <br> }|성공 : ok <br>reviewSearch{ <br> dailyNo: dailuNo <br> title: title <br> content: content <br> createDate: createDate<br> } <br> 실패  : fail|
||이용후기 `작성`| 이용후기 작성 |post|/review|reviewCreate{ <br> resCode: resCode, <br> }|성공 : ok  <br> 실패  : fail|
||이용후기 `삭제`| 이용후기 삭제|delete|/review|reviewDelete{ <br> resCode: resCode, <br> }|성공 : ok  <br> 실패  : fail|
||다이어리 `조회`|다이어리 조회|get|/daily|dailySearch{ <br> memNo: memNo <br>  }|성공 : ok <br> dailySearch{ <br> memNo: memNo <br> title: title <br> content: content <br> }  <br> 실패  : fail|
||다이어리 `등록`|다이어리 등록|post|/daily|dailyCreate{ <br> memNo: memNo <br> title: title <br> content: content <br> }|성공 : ok  <br> 실패  : fail|
||다이어리 `수정`|다이어리 수정|put|/daily|dailyUpdate{ <br> memNo: memNo <br> title: title <br> content: content <br> }|성공 : ok  <br> 실패  : fail|
||다이어리 `삭제`|다이어리 삭제|delete|/daily|dailyCreate{ <br> memNo: memNo <br> daliyNo : daliyNo <br> }|성공 : ok  <br> 실패  : fail|
||문의하기 `조회`|문의하기 조회|get|/chat|chatSearch{ <br> memNo : memNo <br> chatNo : chatNo<br> chatContent : chatContent <br> }|성공 : ok  <br> 실패  : fail|
||문의하기 `생성`|문의하기 생성|post|/chat|chatCreate{ <br> memNo: memNo <br> chatContent : chatContent <br> }|성공 : ok  <br> 실패  : fail|