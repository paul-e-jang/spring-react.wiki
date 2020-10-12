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

### Product List
- Service: ProductService
- Endpoint: /api/SearchResult?key=:key
- Request: key
- Response: JSON -> return List<Product>

### LoadUseranme (완료)
- Endpoint: /api/fetchUser
- Response: JSON( username : String , authenticated : boolean )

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
- Endpoint: /api/cart/{member.id}
- Request: member.id
- Response: JSON

### ProductDetail
- Service: ProductService
- Endpoint: /api/details/{product.id}
- Request: product.id
- Response: JSON

### DeliveryRegister (완료)
- Service: DeliveryService
- Endpoint: /api/delivery
- Request: form(username, zipcode, name_of_delivery, address1, address2, is_main_address)