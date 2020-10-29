## 계정관련 필요 table Listup
![](https://github.com/bashpound/spring-react/blob/master/src/main/resources/table/%ED%85%8C%EC%9D%B4%EB%B8%94%20ERD.JPG)

**회원: member**
* 필요컬럼: 고객아이디, 비밀번호, 이름, 이메일, 성별, 주민번호 앞6자리, 전화번호, 회원가입일, 판매가능여부, 등급, 회원탈퇴여부, 탈퇴일
(판매가능여부 컬럼에 따라 판매자로도 등록할 수 있게 함)
* *id, username, password, name, email, gender, birth, phone, *enrollDate, is_seller, *levels, *delFlag, *deleteDate

**배송지: delivery**
* 필요컬럼: 고객아이디, 배송지이름, 우편번호, 동, 상세주소, 주배송지
* *id, *username, zipcode, name_of_delivery, address1, address2, *is_main_address

**관리자: admin**
* 필요컬럼: 관리자아이디, 비밀번호, 이름, 등급
* *id, username, password, name, levels

**고객불만신고: complain**
* 필요컬럼: 고객아이디, 제목, 내용, 신고일, 답변, 답변일
* *id, *username, subject, context, *regDate, answer, *ansDate

## 상품정보
**Product**
* 필요컬럼: 상품번호 , 상품명, 썸네일명, 판매자, 등록일, 재고량, 가격, 옵션
* *id, Prod_number, name, *thumbnail, *seller, *regDate, stock, price, options

**Review**
* 필요컬럼: 리뷰번호, 상품번호, 작성자이름, 썸네일명, 점수, 게시일, 내용
* *id, Prod_number, reviewer, *thumbnail, score, *regDate, content

**Purchase**
* 필요컬럼 : 주문번호, 유저이름, 상품번호, 구매일, 도착여부
* *id, *orderNumber, *username, *ProdNumber, *purchaseDate, *arrive

**shipping_information**
* 필요 컬럼: 상품 번호, 상품명, 주문자, 주문번호, 운송사, 송장번호, 배송상태
* *id, *shppingNumber, *ProdNumber, *username, *orderNumber, *Courier, *parcel_number, *delivery_state
