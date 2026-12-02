<h1 align="center">Hi, I’m Aashir Shaikh 👋</h1>

<p align="center"><strong>Java Full-Stack Developer</strong></p>

<p align="center">
  <a href="https://aashirshaikh07.github.io/event-driven-ecommerce-architecture/"><img src="https://img.shields.io/badge/View%20live%20portfolio-086054?style=for-the-badge&amp;logo=githubpages&amp;logoColor=white" alt="View live portfolio" /></a>
  <a href="https://github.com/Aashirshaikh07/event-driven-ecommerce-architecture"><img src="https://img.shields.io/badge/Explore%20the%20architecture-24292F?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Explore the architecture and source code" /></a>
</p>

## About me

I build full-stack applications with **Java, Spring Boot, and React**. I work across user interfaces, REST APIs, and the Kafka events that connect backend services. I’m especially interested in what happens when a request times out, a message arrives twice, or a user returns to an interrupted checkout.

## Tech stack

![Java 21](https://img.shields.io/badge/Java-21-A53B29?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4A8727?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-16738F?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-386785?logo=mysql&logoColor=white)

## Featured project

**Event-Driven E-Commerce Architecture**

I built a four-repo platform with a React storefront and Spring Boot services for orders, payments, and email notifications. It follows a purchase from product selection through Razorpay checkout to order confirmation.

In a local Razorpay Test Mode run, I blocked the browser’s payment verification request. The payment service reconciled the signed webhook, published the payment outcome through Kafka, and the order still reached **Confirmed**. [Read the recovery walkthrough](https://github.com/Aashirshaikh07/event-driven-ecommerce-architecture#checkout-to-confirmation)
