# 📋 Test Cases — PROJECT_1 Petstore API

Full documentation of all test cases in the collection, grouped by endpoint.

---

## 🐕 Pet Endpoints

### 1. Add New Pet — `POST /v2/pet`
**Pre-request:** Generates random pet ID, name, category, tag, status, photo URL.

| # | Test | Assertion |
|---|---|---|
| 1 | Status is 200 | HTTP 200 |
| 2 | Correct name | `res.name === petName` |
| 3 | Pet ID is unique number | `res.id > 0` |
| 4 | Status is valid | in `["available","pending","sold"]` |
| 5 | Category name is correct | `res.category.name === categoryName` |
| 6 | Tags are present | non-empty array |

---

### 2. Get Pet By ID — `GET /v2/pet/{{createdPetId}}`
**Pre-request:** Creates a fresh pet via POST then saves its ID.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Status, time, Content-Type | basics |
| 4 | Pet ID matches | `res.id === createdPetId` |
| 5 | All required fields | id, name, status, photoUrls |
| 6–8 | Data types | number, string, array |
| 9 | Status is valid enum | valid list |
| 10 | Name matches created | match |
| 11 | Category has name | `res.category.name` exists |
| 12 | Tags is array | array check |

---

### 3. Update Pet — `PUT /v2/pet`
**Pre-request:** Creates pet → generates updated name, status (pending/sold), category (Fish/Reptiles/Hamsters).

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4 | ID unchanged | `res.id === original` |
| 5 | Name updated | `res.name === updatedName` |
| 6 | Name different | `res.name !== originalName` |
| 7 | Status updated | match |
| 8 | Status valid enum | valid list |
| 9 | Category updated | match |
| 10–14 | Fields, types, arrays | existence and type checks |

---

### 4. Delete Pet — `DELETE /v2/pet/{{createdPetId}}`
**Pre-request:** Sets `createdPetId` immediately, then creates pet via POST.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4–5 | message and type fields | exist |
| 6 | Correct ID deleted | `res.message === id.toString()` |
| 7 | 404 on re-fetch | nested GET returns 404 |
| 8 | 404 says Pet not found | message match |

---

## 🏪 Store Endpoints

### 5. Store Inventory — `GET /v2/store/inventory`

| # | Test | Assertion |
|---|---|---|
| 1 | Has valid status key | contains available/pending/sold key |
| 2 | Has available count | `res.available` is number |
| 3 | All values are numbers | every value is number |

---

### 6. Place Order — `POST /v2/store/order`
**Pre-request:** Creates pet → generates orderId, quantity, future shipDate.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4 | Order ID matches | match |
| 5 | Pet ID matches | match |
| 6–7 | Quantity | match + positive |
| 8–9 | Status | placed + valid enum |
| 10–11 | Complete flag | boolean + false |
| 12 | ShipDate valid | `new Date()` valid |
| 13 | All required fields | id, petId, quantity, shipDate, status, complete |
| 14–15 | Data types | number checks |

---

### 7. Get Order By ID — `GET /v2/store/order/{{createdOrderId}}`
Same tests as Place Order, plus:

| + | ShipDate is in the future | `shipDate > today` |
|---|---|---|

---

### 8. Delete Order — `DELETE /v2/store/order/{{createdOrderId}}`
**Pre-request:** Creates pet → places order → sets env vars.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4–6 | Response structure | message, type, string types |
| 7 | Correct order deleted | `res.message === orderId.toString()` |
| 8 | 404 on re-fetch | nested GET → 404 |
| 9 | 404 says Order not found | message match |

---

## 👤 User Endpoints

### 9. Create User — `POST /v2/user`
**Pre-request:** Generates Indian name, username (`first_last_id`), email, password, phone.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4–6 | Response structure | code, type, message |
| 7 | Message is valid user ID | `parseInt > 0` |
| 8 | Code is 200 | `res.code === 200` |
| 9 | Type is string | type check |
| 10–13 | Verified via GET | 200, username, email, firstName match |

---

### 10. User Login — `GET /v2/user/login`
**Pre-request:** Creates user via POST.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4–6 | Response structure | message, code, type |
| 5 | Message contains session | includes `"logged in user session:"` |
| 6 | Token in message | regex match |
| 7–8 | X-Rate-Limit header | exists, is number |
| 9–10 | X-Expires-After header | exists, is valid date |
| 11 | Code is 200 | `res.code === 200` |

---

### 11. Get User Profile — `GET /v2/user/{{username}}`
**Pre-request:** Creates user via POST.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4 | All required fields | id, username, firstName, lastName, email, phone, userStatus |
| 5–9 | Data matches | username, firstName, lastName, email, phone |
| 10–14 | Data types | number, string, email regex, number, string |
| 15 | Non-existent user → 404 | nested GET with fake name |
| 16 | 404 says User not found | message match |

---

### 12. Update User — `PUT /v2/user/{{username}}`
**Pre-request:** Creates original user → generates Updated_ prefixed values.

| # | Test | Assertion |
|---|---|---|
| 1–7 | Basics + structure | Status, time, Content-Type, code/type/message, code===200 |
| 8 | GET after PUT returns 200 | nested GET → 200 |
| 9–12 | Fields updated | firstName, lastName, email, phone match updated values |
| 13–15 | Different from original | not equal to original values |
| 16 | Username unchanged | match |
| 17 | Updated email format valid | regex |

---

### 13. User Logout — `GET /v2/user/logout`
**Pre-request:** Creates user → logs in → saves session token.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4–6 | Response structure | code, type, message |
| 7 | Code is 200 | `res.code === 200` |
| 8 | Message is ok | `res.message === "ok"` |
| 9–10 | Type/message types | strings |
| 11 | Token was set before logout | not empty |
| 12 | Post-logout login works independently | 200 or 400 |

---

### 14. Delete User — `DELETE /v2/user/{{username}}`
**Pre-request:** Creates user → logs in → saves session token.

| # | Test | Assertion |
|---|---|---|
| 1–3 | Basics | Status, time, Content-Type |
| 4–6 | Response structure | code, type, message |
| 7 | Code is 200 | `res.code === 200` |
| 8 | Message confirms username | `res.message === username` |
| 9–10 | Type/message are strings | type checks |
| 11 | 404 on re-fetch | nested GET → 404 |
| 12 | 404 says User not found | message match |

**Post-request:** Cleans up all environment variables.

---

## 📌 Shared Baseline Checks

Every request includes:

```javascript
pm.test("Status is 200",             () => pm.response.to.have.status(200));
pm.test("Response time under 3000ms",() => pm.expect(pm.response.responseTime).to.be.below(3000));
pm.test("Content-Type is JSON",      () => pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json"));
```
