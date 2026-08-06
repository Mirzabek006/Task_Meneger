# Task Manager - Spring Boot Application

Spring Boot bilan yaratilgan Task Manager (Vazifalarni boshqarish tizimi) loyihasi.

## Texnologiyalar

- Java 17
- Spring Boot 3.2.0
- Spring Data JPA
- H2 Database (in-memory)
- Maven

## Loyiha strukturasi

```
task-manager/
├── src/
│   ├── main/
│   │   ├── java/com/taskmanager/
│   │   │   ├── TaskManagerApplication.java
│   │   │   ├── controller/
│   │   │   │   └── TaskController.java
│   │   │   ├── service/
│   │   │   │   └── TaskService.java
│   │   │   ├── repository/
│   │   │   │   └── TaskRepository.java
│   │   │   └── model/
│   │   │       └── Task.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
└── pom.xml
```

## REST API Endpoints

### Barcha vazifalarni olish
```
GET /api/tasks
```

### ID bo'yicha vazifa olish
```
GET /api/tasks/{id}
```

### Yangi vazifa yaratish
```
POST /api/tasks
Content-Type: application/json

{
  "title": "Vazifa nomi",
  "description": "Vazifa tavsifi",
  "priority": "HIGH",
  "dueDate": "2024-12-31T23:59:59"
}
```

### Vazifani yangilash
```
PUT /api/tasks/{id}
Content-Type: application/json

{
  "title": "Yangilangan nom",
  "description": "Yangilangan tavsif",
  "priority": "MEDIUM",
  "status": "IN_PROGRESS",
  "dueDate": "2024-12-31T23:59:59"
}
```

### Vazifani o'chirish
```
DELETE /api/tasks/{id}
```

### Status bo'yicha vazifalarni olish
```
GET /api/tasks/status/{status}
```
Statuslar: `PENDING`, `IN_PROGRESS`, `COMPLETED`

### Priority bo'yicha vazifalarni olish
```
GET /api/tasks/priority/{priority}
```
Prioritetlar: `LOW`, `MEDIUM`, `HIGH`

### Vazifalarni qidirish
```
GET /api/tasks/search?title=vazifa
```

### Vazifa statusini yangilash
```
PATCH /api/tasks/{id}/status?status=COMPLETED
```

## Loyihani ishga tushirish

### Talablar
- Java 17 yoki undan yuqori versiyasi
- Maven 3.6+

### Qadamlar

1. Loyiha katalogiga o'ting:
```bash
cd task-manager
```

2. Loyihani qurish:
```bash
mvn clean install
```

3. Ilovani ishga tushiring:
```bash
mvn spring-boot:run
```

4. Brauzerda oching:
```
http://localhost:8080
```

### H2 Console
Database console uchun:
```
http://localhost:8080/h2-console
```

Connection details:
- JDBC URL: `jdbc:h2:mem:taskdb`
- Username: `sa`
- Password: (bo'sh)

## Task Model

```java
{
  "id": 1,
  "title": "Vazifa nomi",
  "description": "Vazifa tavsifi",
  "priority": "HIGH",
  "status": "PENDING",
  "createdAt": "2024-01-01T10:00:00",
  "dueDate": "2024-12-31T23:59:59"
}
```

## Priority (Prioritet)
- LOW - Past
- MEDIUM - O'rtacha
- HIGH - Yuqori

## Status (Holat)
- PENDING - Kutilmoqda
- IN_PROGRESS - Bajarilmoqda
- COMPLETED - Tugatildi
