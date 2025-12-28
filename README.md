# TP13 - SOAP Web Service for Bank Account Management

This project demonstrates the implementation of a SOAP Web Service using **Spring Boot**, **Apache CXF**, and **Spring Data JPA**. The service, `BanqueWS`, allows for the management of bank accounts (`Compte`).

## Technologies Used
- **Java 17**
- **Spring Boot 3** (Web, Data JPA)
- **Apache CXF** (JAX-WS implementation)
- **H2 Database** (In-memory database)
- **Lombok**

## Service Description
The `BanqueWS` web service exposes the following operations:

- **`createCompte(double solde, TypeCompte type)`**: Creates a new bank account with an initial balance and type (CREDIT/DEBIT).
- **`getCompteById(Long id)`**: Retrieves the details of a specific account by its ID.
- **`getComptes()`**: Returns the list of all registered bank accounts.
- **`deleteCompte(Long id)`**: Deletes an account by its ID.

## Test Results
Below are the screenshots of the SOAP requests and responses tested (e.g., using SoapUI or similar tools).

### 1. Create Account (`createCompte`)
![Create Account Test](img.png)

### 2. Get Account by ID (`getCompteById`)
![Get Account By ID Test](img_1.png)

### 3. Get All Accounts (`getComptes`)
![Get All Accounts Test](img_2.png)

### 4. Delete Account (`deleteCompte`)
![Delete Account Test](img_3.png)