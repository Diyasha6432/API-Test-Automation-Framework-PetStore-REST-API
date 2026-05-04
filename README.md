# 🐾 Petstore API Test Collection — PROJECT_1

A Postman collection for automated API testing of the [Swagger Petstore API](https://petstore.swagger.io). Covers **Pet**, **Store**, and **User** endpoints with dynamic data generation, pre-request setup, and post-response assertions.

---

## 📁 Project Structure

```
petstore-api-tests/
├── PROJECT_1_postman_collection.json   # Main Postman collection
├── environment/
│   └── petstore_environment.json       # Postman environment template
├── docs/
│   └── test-cases.md                   # Detailed test case documentation
└── README.md
```

---

## 🧪 Test Coverage

### 🐕 Pet Endpoints
| Request | Method | Endpoint | Tests |
|---|---|---|---|
| Add New Pet | POST | `/v2/pet` | Status 200, correct name, unique ID, valid status, category, tags |
| Get Pet By ID | GET | `/v2/pet/{id}` | Status 200, ID match, all required fields, valid data types |
| Update Pet | PUT | `/v2/pet` | Status 200, name/status/category updated, ID unchanged |
| Delete Pet | DELETE | `/v2/pet/{id}` | Status 200, correct ID deleted, 404 on re-fetch |

### 🏪 Store Endpoints
| Request | Method | Endpoint | Tests |
|---|---|---|---|
| Store Inventory | GET | `/v2/store/inventory` | Valid status keys, `available` count, all values are numbers |
| Place Order | POST | `/v2/store/order` | Status 200, order/pet/quantity match, status=placed, complete=false |
| Get Order By ID | GET | `/v2/store/order/{id}` | Status 200, all fields match, shipDate in future |
| Delete Order | DELETE | `/v2/store/order/{id}` | Status 200, correct ID, 404 on re-fetch |

### 👤 User Endpoints
| Request | Method | Endpoint | Tests |
|---|---|---|---|
| Create User | POST | `/v2/user` | Status 200, valid user ID in message, verified via GET |
| User Login | GET | `/v2/user/login` | Status 200, session token present, rate-limit headers |
| Get User Profile | GET | `/v2/user/{username}` | Status 200, all fields match, email format valid, 404 for fake user |
| Update User | PUT | `/v2/user/{username}` | Status 200, all fields updated, verified via GET |
| User Logout | GET | `/v2/user/logout` | Status 200, message=ok, session cleared |
| Delete User | DELETE | `/v2/user/{username}` | Status 200, username in message, 404 on re-fetch |

---

## ⚙️ How It Works

Each request is **fully self-contained** — the pre-request script creates any required data (pet, order, user) before the main request runs. No manual setup or environment seeding is needed.

**Key design patterns used:**
- Environment variables are set **before** `pm.sendRequest()` calls to avoid async timing issues
- Data is randomly generated on each run (names, IDs, statuses, dates)
- Post-deletion is verified with a follow-up GET inside the test script
- Environment variables are cleaned up after delete requests

---

## 🚀 Getting Started

### Prerequisites
- [Postman](https://www.postman.com/downloads/) (v10+ recommended)
- Internet access to reach `petstore.swagger.io`

### Import the Collection

1. Open Postman
2. Click **Import** → **Upload Files**
3. Select `PROJECT_1_postman_collection.json`
4. (Optional) Import `environment/petstore_environment.json` as the active environment

### Run All Tests

**In Postman:**
- Open the collection → Click **Run collection** (Collection Runner)
- Set iterations if desired, click **Run PROJECT_1**

**Via Newman (CLI):**
```bash
# Install Newman
npm install -g newman

# Run the collection
newman run PROJECT_1_postman_collection.json

# Run with HTML report
npm install -g newman-reporter-htmlextra
newman run PROJECT_1_postman_collection.json -r htmlextra
```

---

## 🌐 Base URL

```
https://petstore.swagger.io/v2
```

No authentication required. The API is public and open.

---

## 📊 Environment Variables

These are set dynamically by pre-request scripts. The table below shows all variables used:

| Variable | Description | Set By |
|---|---|---|
| `petId` | Generated pet ID | Add New Pet (pre-req) |
| `petName` | Generated pet name | Add New Pet (pre-req) |
| `petStatus` | Random status (available/pending/sold) | Add New Pet (pre-req) |
| `categoryId` | Random category ID | Add New Pet (pre-req) |
| `categoryName` | Random category name | Add New Pet (pre-req) |
| `createdPetId` | Saved after pet creation | Add New Pet (test) |
| `orderId` | Generated order ID | Place Order (pre-req) |
| `createdOrderId` | Saved after order creation | Place Order (test) |
| `userId` | Generated user ID | Create User (pre-req) |
| `username` | Generated username | Create User (pre-req) |
| `sessionToken` | Extracted from login response | User Login (test) |

---

## 🗂️ API Reference

Full Swagger documentation: [https://petstore.swagger.io](https://petstore.swagger.io)

---

## 📝 Notes

- The Petstore is a **public demo API** — data may be shared or wiped by other users
- IDs are randomly generated to reduce collision risk
- Response time threshold is set to **3000ms** across all requests
- The `Delete Pet` and `Delete User` requests include a nested GET to confirm deletion
