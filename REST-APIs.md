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
- Request: Form(id, pw, name, email, gender, birth, phone, seller, level, delFlag, deleteDate)
- Response: JSON(user info or exception)

### Product List
- Service: ProductService
- Endpoint: /api/productList/{pid}
- Request: pid
- Response: JSON
***

***
