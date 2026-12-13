# Activity 6 – API Gateway and Microservices Best Practices

## 1. What does an API Gateway do?

An API Gateway acts as a single entry point between the client application and the microservices.

Its main responsibilities are:

1. **Single Entry Point:** Provides one common access point for clients.
2. **Request Routing:** Routes client requests to the appropriate microservice.
3. **Authentication:** Verifies users before allowing access.
4. **Rate Limiting:** Controls the number of requests to prevent overloading.

**Example:**

When a customer clicks the Place Order button in SmartBite, the API Gateway receives the request and forwards it to the Order Service.

## 2. Five Microservices Best Practices

1. **Single Responsibility:** Each microservice should perform one specific business function.
2. **Loose Coupling:** Services should be independent and have minimal dependencies on other services.
3. **Independent Deployment:** Each service should be deployable without redeploying the entire application.
4. **Fault Isolation:** Failure in one service should not bring down the entire application.
5. **Independent Scaling:** Services should be scaled based on their individual requirements.

## Conclusion

An API Gateway simplifies communication between clients and microservices. Following microservices best practices improves scalability, maintainability, reliability and flexibility in the SmartBite application.