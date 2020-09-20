# 계정관련 필요 table Listup
**회원: member**
* 필요컬럼: 고객아이디, 비밀번호, 이름, 이메일, 성별, 주민번호앞6자리, 전화번호, 회원가입일, 판매가능여부, 등급, 회원탈퇴여부, 탈퇴일
(판매가능여부 컬럼에 따라 판매자로도 등록할 수 있게 함)
* id, pw, name, email, gender, birth, phone, enrollDate, seller, level, delFlag, deleteDate

**배송지: delivery**
* 필요컬럼: 고객아이디, 주배송지, 부배송지
* id, mainAddress, subAddress

**관리자: admin**
* 필요컬럼: 관리자아이디, 비밀번호, 이름, 등급
* id, pw, name, level

**고객불만신고: complain**
* 필요컬럼: 고객아이디, 고객불만내용, 신고일, 답변내용, 답변일
* id, complain, regDate, answer, ansDate