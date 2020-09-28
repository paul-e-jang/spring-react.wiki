## 계정관련 필요 table Listup

**ERD 윤곽
![](https://github.com/soominJung0413/Start-Vue.js-/blob/master/ERD_temp.JPG)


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



## 상품정보
**Product**
* Prod_Id : 상품 정보 
* Prod_name : 상품명
* Prod_thumnail : 썸네일파일명

**Prod_connect_Detail**
* Prod_connect_Id : 상품의 PK값
* Detail_Id : 상품 세부내용의 PK값

**Prod_Detail**
* Prod_Detail_Id : 상품 ID (추후 상품의 고유키의 fk 로 넘어갈 가능성 높음)
* Provider : 상품 제공자 , seller 고객테이블 과 FK
* Content : 상품의 설명
* Regdate : 등록일
* UpdateDate : 수정일
* Stock : 제고수량
* Options : 상품 옵션
* Details : 상품 의 세부 정보
* Price : 가격

**Prod_coonect_Review**
* Prod_Id : 상품 PK 값
* Review_Id : 리뷰 PK 값

**Review**
* Review_Id : 리뷰의 PK
* Reviewer : Member 테이블의 고유키 FK
* Review_Thumbnaiil : 리뷰의 썸네일 파일명
* Review_Score : 리뷰 점수
* Review_RegDate : 리뷰 작성일
* Review_UpdateDate : 리뷰 수정일
* Review_Content : 리뷰 내용

**Member_connect_Purchase**
* Member_Id : Member 테이블의 고유키
* Purchase_Id : 상품 구매의 고유키

**Purchase**
* Purchase_Id : 주문번호
* Purchase_date : 결제일
* Prod_Id : 상품테이블과 FK
* Order_status : 주문상태

**Purchase_connect_Detail**
* Purchse_Id : 주문번호 PK
* Purch_Detail_Id : 주문상세테이블 PK

**Purchase_Detail**
* Purch_Detail_Id : 주문상세번호(추후 주문번호와 FK 될 가능성이 높음)
* Member_Id : 멤버테이블과 FK
* Delivery_Id : 배송 테이블 FK
* Payment_Id : 결제 테이블 FK


**Delivery**
* Delivery_Id : 배송번호 ( 추후 주문번호에 FK 가질 가능성이 높음 )
* Company_Id : 배송사 고유번호
* Delivery_Method : 배송방법
* Delivery_Duration : 배송기간
* Delivery_Complete : 배송완료 여부

**Payment**
* Payment_Id : 결제사 고유 값
* Payment_Type : 결제 타입