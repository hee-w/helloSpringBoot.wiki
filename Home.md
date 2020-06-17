**Get full list of products: http://localhost: 9090/api/v1/products**
* GET method 이용하여 모든 상품 보기
![Get full list of products](https://user-images.githubusercontent.com/55985142/84888001-90aafd80-b0d1-11ea-8ab9-676884b3493a.png)
![image](https://user-images.githubusercontent.com/55985142/84888252-f6978500-b0d1-11ea-87c6-0082c4a65ad8.png)
![image](https://user-images.githubusercontent.com/55985142/84888260-f9927580-b0d1-11ea-9a12-b6e1cd81f595.png)
![image](https://user-images.githubusercontent.com/55985142/84888263-fc8d6600-b0d1-11ea-888f-58c74855dc58.png)
![image](https://user-images.githubusercontent.com/55985142/84888271-fe572980-b0d1-11ea-8ce0-c94b70acf010.png)


**Get details of products with id : http://localhost:8080/api/v1/products/{id}**
* GET method 이용하여 특정 id값의 상품 보기

> id=1

![image](https://user-images.githubusercontent.com/55985142/84888495-52620e00-b0d2-11ea-8536-de6c38ea75a6.png)

> id=8

![image](https://user-images.githubusercontent.com/55985142/84888485-5130e100-b0d2-11ea-8b2e-e450f47730f4.png)

> id=5

![image](https://user-images.githubusercontent.com/55985142/84888507-54c46800-b0d2-11ea-88a1-789778d4f79a.png)


**Fetch all products of a category: http://localhost:9090/api/v1/products/category/{category}**
* GET method 이용하여 category 검색

![image](https://user-images.githubusercontent.com/55985142/84892846-43328e80-b0d9-11ea-8395-af03155e8478.png)

> postman url이 한글 지원을 해주지 않아 category를 영어로 바꿔서 다시 실행시켰습니다. 
> 이 부분을 마지막으로 했기 때문에 다른 캡쳐화면과 data.sql 파일에서는 category가 한글로 되어있는점 양해 부탁드립니다. 


**POST http://localhost:9090/api/v1/products**
* POST method 이용하여 상품추가
![image](https://user-images.githubusercontent.com/55985142/84888679-9b19c700-b0d2-11ea-96ba-3548c1b41871.png)
* GET method로 추가된 상품 확인 (id=11)
![image](https://user-images.githubusercontent.com/55985142/84888698-a3720200-b0d2-11ea-9b26-daa10dfc2386.png)

**Update (PUT): modify values of product with id=N**
**PUT http://localhost: 9090/api/v1/products/{id}**

* PUT method 이용하여 상품 update
> id=1인 상품의 name : "누가바" -> "비비빅"으로 변경

![image](https://user-images.githubusercontent.com/55985142/84889162-5fcbc800-b0d3-11ea-8046-c6a155fd2a7e.png)


**Delete (DELETE): delete product with id=N**
**DELETE http://localhost:9090/api/v1/products/{id}**


* DELETE method 이용하여 특정 id값 삭제
> id=2삭제

![image](https://user-images.githubusercontent.com/55985142/84889328-ac170800-b0d3-11ea-9153-488d72e0a2f9.png)

> GET method로 id=2의 상품이 잘 삭제되었는지 확인

![image](https://user-images.githubusercontent.com/55985142/84889466-dcf73d00-b0d3-11ea-87c0-7e67258fb57e.png)



**Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보**

![image](https://user-images.githubusercontent.com/55985142/84889519-f4362a80-b0d3-11ea-8785-1d0a2601c432.png)
![image](https://user-images.githubusercontent.com/55985142/84889531-f7c9b180-b0d3-11ea-9015-bc0dc3ee215f.png)
![image](https://user-images.githubusercontent.com/55985142/84889536-fac4a200-b0d3-11ea-8546-f82d38cd7883.png)
![image](https://user-images.githubusercontent.com/55985142/84889538-fd26fc00-b0d3-11ea-985c-8313b777f8e2.png)
![image](https://user-images.githubusercontent.com/55985142/84889555-031cdd00-b0d4-11ea-8194-7dee3a5336b1.png)