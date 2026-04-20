# Payment Gateway Simulation

A C++ project simulating a Payment Gateway System using Object-Oriented Programming (OOP) principles and various Design Patterns.

## Features
- **Simulation of Multiple Banking Systems**: Features integrations with dummy systems mimicking Paytm and Razorpay.
- **Design Patterns Implemented**:
  - **Strategy Pattern**: Different banking systems encapsulate their specific logic.
  - **Template Method Pattern**: The `PaymentGateway` base class defines the standard step-by-step payment flow (validate, initiate, confirm).
  - **Proxy Pattern**: A `PaymentGatewayProxy` wraps the actual payment gateway to seamlessly add a retry mechanism without altering the actual gateway logic.
  - **Singleton Pattern**: Managed unified API service (`PaymentService`) and `GatewayFactory`.
  - **Factory Pattern**: A `GatewayFactory` for dynamically allocating specific Gateway instances.

## Prerequisites
- C++ Compiler (supporting C++11 or later) like `g++` or `clang++`.

## How to Compile & Run
1. Open up a terminal.
2. Compile the source code:
   ```bash
   g++ -std=c++11 payment.cpp -o payment
   ```
3. Run the compiled executable:
   ```bash
   ./payment
   ```

## Structure overview
- `PaymentRequest`: Data structure holding the payment session info (Sender, Receiver, Amount, Currency).
- `BankingSystem`: Interface defining processing behavior.
- `PaymentGateway`: Base class outlining the template `processPayment` method.
- `PaymentGatewayProxy`: Interceptor object retrying failures.
- `GatewayFactory`: A Singleton factory to request new Gateways (e.g. `PAYTM`, `RAZORPAY`).
- `PaymentService`: A Singleton wrapper for unified usage across the application.
