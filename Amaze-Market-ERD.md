## 계정관련 필요 table Listup
![](https://github.com/soominJung0413/Start-Vue.js-/blob/master/erd.PNG)


**회원: member**
* 필요컬럼: 고객아이디, 비밀번호, 이름, 이메일, 성별, 주민번호앞6자리, 전화번호, 회원가입일, 판매가능여부, 등급, 회원탈퇴여부, 탈퇴일
(판매가능여부 컬럼에 따라 판매자로도 등록할 수 있게 함)
* username, password, name, email, gender, birth, phone, enrollDate, seller, level, delFlag, deleteDate

**배송지: delivery**
* 필요컬럼: 고객아이디, 주배송지, 부배송지
* username, mainAddress, subAddress

**관리자: admin**
* 필요컬럼: 관리자아이디, 비밀번호, 이름, 등급
* username, password, name, level

**고객불만신고: complain**
* 필요컬럼: 고객아이디, 고객불만내용, 신고일, 답변내용, 답변일
* username, complain, regDate, answer, ansDate



## 상품정보
**Product**
* 필요컬럼: 상품번호 , 상품명, 썸네일명, 판매자, 등록일, 재고량, 가격, 옵션
* number, name, thumbnail, seller, regDate, stock, price, option

**Review**
* 필요컬럼: 리뷰번호, 상품번호, 작성자이름, 썸네일명, 점수, 게시일, 내용
* id, number, reviewer, thumbnail, score, regDate, content

**Purchase**
* 필요컬럼: 주문번호, 주문자명, 상품명, 구매일, 도착여부
* order_num, member_id, prod_id, purchaseDate, arrive

**shipping_information**
* 필요컬럼: 배송번호, 주문번호, 수령자명, 운송수단, 요소기간, 배송여부
* num, order_num, member_id, method, duration, complete