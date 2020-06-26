
Welcome to the jaemin wiki!

***
### 조건
![](https://user-images.githubusercontent.com/52397398/85826974-35a79380-b7c0-11ea-8b05-30cc9bb0cdd4.JPG)
![](https://user-images.githubusercontent.com/52397398/85826981-37715700-b7c0-11ea-8f3c-8bdb80abea26.JPG)


***
### Main URL: http://localhost:9090/api/v1/ 
![](https://user-images.githubusercontent.com/52397398/85826982-3809ed80-b7c0-11ea-9ac2-4be213f0b5dc.JPG)
***
### API method
1. Create/Add(POST):create new product
![](https://user-images.githubusercontent.com/52397398/85528643-20f3c000-b647-11ea-903a-4b854137ee07.JPG)

***

2. Retrieve/Get(GET): 
Get full list of products:
![](https://user-images.githubusercontent.com/52397398/85528642-205b2980-b647-11ea-91c7-3b5a597c082a.JPG)
![](https://user-images.githubusercontent.com/52397398/85528638-1fc29300-b647-11ea-9af8-665de24949af.JPG)
![](https://user-images.githubusercontent.com/52397398/85528637-1fc29300-b647-11ea-85d4-bd15554419ab.JPG)
product table
![](https://user-images.githubusercontent.com/52397398/85528619-1b967580-b647-11ea-8c9d-b4aa23ba619d.png)

Get details of products with id = N:
![](https://user-images.githubusercontent.com/52397398/85528634-1f29fc80-b647-11ea-995e-cc7aaa61cc37.JPG)

Fetch all products  of a category
![](https://user-images.githubusercontent.com/52397398/85528632-1e916600-b647-11ea-9a50-c37bd2a023af.JPG)

3.Update(PUT):modify values of product with id = N
![](https://user-images.githubusercontent.com/52397398/85528630-1df8cf80-b647-11ea-8449-3d54f5252d8c.JPG)

4.Delete(DELETE):delete product with id = N
![](https://user-images.githubusercontent.com/52397398/85528629-1df8cf80-b647-11ea-9c4b-23fe1c7326db.JPG)
delete된 후 table
![](https://user-images.githubusercontent.com/52397398/85528628-1d603900-b647-11ea-8652-2bdda87467ae.JPG)


***
### Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡쳐해서 보여라.
![](https://user-images.githubusercontent.com/52397398/85528626-1d603900-b647-11ea-94af-5b4a640106b8.JPG)
![](https://user-images.githubusercontent.com/52397398/85528622-1cc7a280-b647-11ea-86ff-6fc3989a57b8.JPG)

mapping의 모든 정보
![](https://user-images.githubusercontent.com/52397398/85609702-4dccc500-b691-11ea-8739-4a73eb630249.JPG)

> getProductById()
![](https://user-images.githubusercontent.com/52397398/85609719-51f8e280-b691-11ea-8fd8-9e9018c6a491.JPG)

> getAllProducts()
![](https://user-images.githubusercontent.com/52397398/85609726-532a0f80-b691-11ea-824e-f9868275273d.JPG)

> updateProduct()
![](https://user-images.githubusercontent.com/52397398/85609732-53c2a600-b691-11ea-83da-133119b66ea2.JPG)

> deleteProduct()
![](https://user-images.githubusercontent.com/52397398/85609720-51f8e280-b691-11ea-8f36-bf124a0eebba.JPG)

> findByCategory()
![](https://user-images.githubusercontent.com/52397398/85609722-52917900-b691-11ea-81c3-f1205edd5cea.JPG)

> postProduct()
![](https://user-images.githubusercontent.com/52397398/85609729-532a0f80-b691-11ea-9c28-3969f1a43d17.JPG)

