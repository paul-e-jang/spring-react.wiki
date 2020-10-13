# THIS PAGE introduces REST service apis at spring-boot
please refer to classpath:/apis

### Authentication (완료)
- Service: (spring security)
- Endpoint: /api/authorization
- Request: Form(username[emailAddress/username], passsword)
- Response: JSON(user info or exception)

### MemberRegister (완료)
- Service: MemberService
- Endpoint: /api/MemberRegister
- Request: Form(username, password, name, emailAddress, gender, birth, phone, *enrollDate, seller, *level, *delFlag, *deleteDate)
* *=Generated Value
- Response: JSON(user info or exception)

### LoadUsername (완료)
- Endpoint: /api/fetchUser
- Response: JSON( username : String , authenticated : boolean )

### Get Member
- Service: MemberService
- Endpoint: /api/getMember?username=:username
- Request: username
- Response: JSON -> Member객체

### Product Register
- Service: ProductService
- Endpoint: /api/ProductRegister
- Request: form(prodName, thumbImage, stock, price, category, username) *추후 form에 options 추가하고, ProductRegister에서 db에 저장하는 것 추가 필요

### File Upload
- Service: ProductService
- Endpoint: /api/fileUpload
- Request: form(file, username, pid) *현재는 form(file)만 받도록 되어 있음

### All Product List
- Service: ProductService
- Endpoint: /api/listProductAll
- Response: JSON -> return List<Product>

### Product List
- Service: ProductService
- Endpoint: /api/SearchResult?key=:key
- Request: key
- Response: JSON -> return List<Product>

### Curation
- Service: ProductService
- Endpoint: /api/Curation/{pid}
- Request: pid
- Response: JSON 

### Cart
- Service: MemberService
- Endpoint: /api/getCart/{username}
- method:post
- Request: username
- Response: JSON -> List<Products>

### ProductDetail
- Service: ProductService
- Endpoint: /api/details/{product.id}
- Request: product.id
- Response: JSON -> {"options": "내용"}으로 출력되는 것으로 구현되어 있으나, 현재 Product Register에는 form에 options가 빠져 있어 db저장 미구현함 (구현필요)

### DeliveryRegister (완료)
- Service: DeliveryService
- Endpoint: /api/delivery
- Request: form({"member" : {"username"},"zipcode","nameOfDelivery","address1","address2","mainAddress"}) 