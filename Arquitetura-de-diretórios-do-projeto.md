Arquitetura baseado no DDD com ajustes para o projeto de pequeno porte.

```
src/
├── main/
│   ├── java/com/example/
│   │   ├── Application.java
│   │   ├── config/
│   │   │   ├── SecurityConfig.java
│   │   │   └── WebConfig.java
│   │   ├── domain/
│   │   │   ├── entity/
│   │   │   │   ├── Product.java
│   │   │   │   └── Customer.java
│   │   │   ├── repository/
│   │   │   │   └── ProductRepository.java
│   │   │   └── service/
│   │   │       └── ProductServiceImpl.java
│   │   ├── application/
│   │   │   └── UseCaseProduct.java
│   │   ├── api/
│   │   │   ├── controller/
│   │   │   │   ├── ProductController.java
│   │   │   │   └── CustomerController.java
│   │   │   ├── dto/
│   │   │   │   └── ProductDTO.java
│   │   │   └── mapper/
│   │   │       └── ProductMapper.java
│   │   └── infrastructure/
│   │       ├── logging/
│   │       ├── security/
│   │       └── persistence/
│   └── resources/
│       ├── application.yml
│       └── logback.xml
└── test/
    ├── java/
    └── resources/
```