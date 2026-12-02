# First Spring App

## 1. Application Description

This project is a simple web application developed using Spring Boot.

The application displays a greeting message on a web page. It provides a `/greeting` endpoint that accepts an optional `name` parameter.

If the user does not provide a name, the application displays "Hello, World!". If a name is provided, the application displays a personalized greeting.

The page is rendered using a Thymeleaf HTML template and includes the Vistula University logo.

## 2. Technologies Used

- Java
- Spring Boot
- Spring Web (Spring MVC)
- Thymeleaf
- HTML
- Maven

## 3. Application Use Cases

### Use Case 1: Default Greeting

**URL:**
`http://localhost:8080/greeting`

**Expected result:**
The page displays: Hello, World!

### Use Case 2: Personalized Greeting

**URL:**
`http://localhost:8080/greeting?name=Ghita`

**Expected result:**
The page displays: Hello, Ghita!

## 4. Screenshots

### Default Greeting

![Default Greeting](Screenshot%202026-12-02%20at%2023.37.41.png)

### Personalized Greeting

![Personalized Greeting](Screenshot%202026-12-02%20at%2023.37.01.png)
