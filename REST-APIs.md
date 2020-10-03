# THIS PAGE introduces REST service apis at spring-boot
please refer to classpath:/apis

### Authentication
- Service: (spring security)
- Endpoint: /api/authorization
- Request: Form(username[emailAddress/username], passsword)
- Response: JSON(user info or exception)

### Register
- Service: MemberService
- Endpoint: /api/register
- Request: Form(username, password, name, email, gender, birth, phone, *enrollDate, seller, *level, *delFlag, *deleteDate)
* *=Generated Value
- Response: JSON(user info or exception)

### Product List
- Service: ProductService
- Endpoint: /api/productList/{pid}
- Request: pid
- Response: JSON

### Curation
- Service: ProductService
- Endpoint: /api/Curation/{pid}
- Request: pid
- Response: JSON 

### Cart
- Service: MemberService
- Endpoint: /api/cart
- Request: id
- Response: JSON
