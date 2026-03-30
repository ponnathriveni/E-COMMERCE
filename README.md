Distributed E-Commerce Order Engine (FastAPI)

Project Overview

This project is a high-performance, robust backend engine designed to simulate real-world e-commerce challenges like high-concurrency traffic, inventory conflicts, and payment failures. Built with FastAPI, it implements sophisticated distributed logic to ensure data consistency and system reliability.

Key Distributed Features (Tasks 1-20)
1. Concurrency Control (Task 4 & 12): Uses threading.Lock to prevent Race Conditions, ensuring two users cannot buy the last item simultaneously.
2. Atomic Transactions (Task 5 & 7): Implemented an "All-or-Nothing" order placement. If a payment fails, the system automatically triggers a Rollback to restore inventory.
3. Stock Reservation (Task 3 & 15): Real-time inventory deduction upon adding to cart, preventing overselling before the order is even placed
4. Fraud Detection (Task 17): Rate-limiting logic that flags users making more than 3 order attempts per minute.
5. Failure Injection (Task 18): A built-in simulation mode that randomly triggers payment failures to test system recovery and data integrity.
6. Audit Logging (Task 16): An immutable event log tracking every user action with high-precision timestamps.

 API Endpoints (The 15 CLI Steps)
 The backend provides a full suite of RESTful endpoints:
 
 #Endpoint/Description
 1. POST /products/addRegisters new items into the inventory.
 2. GET /productsLists all available products and their live stock.
 3. POST /cart/addReserves stock and adds items to a specific user's cart.
 4. DELETE /cart/removeRemoves items and releases reserved stock back to inventory.
 5. GET /cart/{user_id}Fetches the current state of a user's cart.
 6. POST /coupon/applyApplies SAVE10 or FLAT200 discounts to a user session.
 7. POST /order/placeProcesses payment and creates an immutable order record.
 8. POST /order/cancel/{id}Cancels an order and restores items to the product pool.
 9. GET /ordersDisplays all processed orders and their current status.
 10. GET /inventory/low-stockIdentifies items with stock counts below 3.
 11. POST /order/returnProcesses partial or full returns of purchased items.
 12. GET /simulate/concurrencyTriggers a race condition test between two threads.
 13. GET /logsProvides a full audit trail of the system's operations.
 14. POST /simulate/failure-modeForces the next transaction to fail for testing rollbacks.🚀 Getting Started1. InstallationBashpip install fastapi uvicorn

2. Run the ServerBashuvicorn main:app --reload
3. Interactive Documentation
Once the server is running, access the Swagger UI to test all 15 steps manually:
http://127.0.0.1:8000/docs
 Testing the "Rollback" Logic
 To demonstrate the Failure Injection System to the judges:
 1. Call /simulate/failure-mode.
 2. Attempt to /order/place.
 3. Observe the 500 Internal Server Error with the message: "Payment Failed. Inventory rolled back."
 4. Check /products to verify stock was successfully restored.
