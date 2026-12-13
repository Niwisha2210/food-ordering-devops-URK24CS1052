# Activity 7 – Architecture Comparison

## 1. Comparison Between Monolithic and Microservices Architecture

| Criteria | Monolithic Architecture | Microservices Architecture |
|---|---|---|
| Structure | One integrated application | Independent services |
| Deployment | Entire application is deployed as one unit | Services can be deployed independently |
| Scaling | Application is scaled as a whole | Selected services can be scaled |
| Fault Isolation | Failure may affect more parts of the application | Failures can be isolated when designed properly |
| Development Complexity | Simpler to develop initially | More complex due to distributed communication |
| Technology Flexibility | Usually uses a uniform technology stack | Different services can use different technologies |

## 2. Recommendation

For the SmartBite Food Ordering and Delivery Management System, I would choose Microservices Architecture. It allows different functionalities such as User, Restaurant, Menu, Order, Payment and Delivery to operate independently. It also supports independent deployment and scaling, making it suitable for a food ordering platform that may grow and handle increasing numbers of users and orders.

## Conclusion

Microservices architecture provides better flexibility, scalability and fault isolation for a growing food ordering platform.