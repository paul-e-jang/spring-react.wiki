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
- Response: JSON -> return Member

### Product Register
- Service: ProductService
- Endpoint: /api/ProductRegister
- Request: form(prodName, thumbImage, stock, price, category, username)

### File Upload
- Service: ProductService
- Endpoint: /api/fileUpload
- Request: form(file, category)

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

### Cart (완료)
- Service: MemberService
- Endpoint: /api/getCart/{username}
- method: post
- Request: username
- Response: JSON -> List<Cart>

### ProductDetail
- Service: ProductService
- Endpoint: /api/details/{product.id}
- Request: product.id
- Response: Object product

### DeliveryRegister (완료)
- Service: DeliveryService
- Endpoint: /api/delivery
- Request: form({"member" : {"username"},"zipcode","nameOfDelivery","address1","address2","mainAddress"}) 