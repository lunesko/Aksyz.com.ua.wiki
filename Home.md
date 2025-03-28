`discount-aggregator/
├── backend/
│   └── [Spring Boot проект]
├── frontend/
│   └── [HTML/CSS/JS проект]
└── [README.md](http://readme.md/)


Backend проект (Spring Boot)


backend/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── discountaggregator/
│   │   │               ├── DiscountAggregatorApplication.java
│   │   │               ├── config/
│   │   │               │   ├── WebConfig.java
│   │   │               │   └── SchedulingConfig.java
│   │   │               ├── controller/
│   │   │               │   └── DiscountController.java
│   │   │               ├── dto/
│   │   │               │   ├── DiscountDto.java
│   │   │               │   └── DiscountFilterDto.java
│   │   │               ├── exception/
│   │   │               │   ├── GlobalExceptionHandler.java
│   │   │               │   └── ResourceNotFoundException.java
│   │   │               ├── model/
│   │   │               │   └── Discount.java
│   │   │               ├── repository/
│   │   │               │   └── DiscountRepository.java
│   │   │               └── service/
│   │   │                   ├── DiscountService.java
│   │   │                   └── WebScraperService.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-dev.properties
│   │       ├── application-prod.properties
│   │       └── db/
│   │           └── changelog/
│   │               ├── db.changelog-master.xml
│   │               └── changes/
│   │                   └── 01-create-discounts-table.xml
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── discountaggregator/
│                       ├── controller/
│                       │   └── DiscountControllerTest.java
│                       ├── repository/
│                       │   └── DiscountRepositoryTest.java
│                       └── service/
│                           ├── DiscountServiceTest.java
│                           └── WebScraperServiceTest.java
├── .gitignore
├── Dockerfile
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
Frontend проект (HTML/CSS/JS)


frontend/
├── public/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── api.js
│   │   ├── ui.js
│   │   └── main.js
│   ├── images/
│   │   └── placeholder.png
│   ├── favicon.ico
│   └── index.html
├── .gitignore
├── Dockerfile
├── nginx.conf
├── package.json
└── README.md`