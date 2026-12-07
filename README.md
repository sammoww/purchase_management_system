# Purchase Management System (Spring Boot)

REST API for tracking inventory items and the purchases made against them. It covers paginated listings, search, and DTO-based request and response models.

## Features

- **Items:** CRUD, with a paginated listing and name search built on JPA Specifications.
- **Purchases:** record purchases and look them up by item, with paginated responses.
- **Purchase details:** line-level detail per purchase, paginated.
- **Clean API layer:** request and response DTOs are mapped with ModelMapper, so entities are never exposed directly.
- **Transactional writes:** repository updates are wrapped in `@Transactional` so a failed write is rolled back.

## Tech stack

Java 17 · Spring Boot 3.3 · Spring Data JPA (Hibernate 6) · JPA Specifications · ModelMapper · MySQL · Lombok · Maven

## Project structure

```
src/main/java/com/example/pms/
├── item/             # Item entity, DTO, Specification, service, controller
├── purchase/         # Purchase entity, request/response DTOs, Specification
└── purchaseDetails/  # PurchaseDetail entity, DTO, Specification
```

## API (selected)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/item/getItems?page=0&size=10` | Paginated item list |
| GET | `/item/getItemByName?name=pen` | Search items by name (paginated) |
| POST | `/item/addItem` | Create an item |
| PUT | `/item/updateItem/{id}` | Update an item |
| DELETE | `/item/deleteItem/{id}` | Delete an item |
| POST | `/purchase/savePurchase` | Record a purchase |
| GET | `/purchase/getPurchase/{itemId}` | Purchases for an item (paginated) |
| DELETE | `/purchase/deletePurchase/{id}` | Delete a purchase |
| GET | `/purchaseItemDetail/getDetails?page=0&size=10` | Paginated purchase details |
| GET | `/purchaseItemDetail/getPurchaseDetail/{purchaseId}` | Details for one purchase |

## Running locally

Requirements: Java 17+, MySQL 8, with a database called `purchase_management`.

```bash
export DB_USERNAME=root
export DB_PASSWORD=your_password
./mvnw spring-boot:run
```

The API starts on `http://localhost:9096`.
