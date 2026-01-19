# Payment Gateway – Low Level Design (LLD)

> **Goal**: Design a **plug-and-play payment gateway** that supports multiple providers (Razorpay, Stripe, etc.), is easy to extend, and follows clean OOP + SOLID principles.

This design uses **Factory**, **Template Method**, and **Proxy** patterns (plus a light Facade via `PaymentService`).

---

## 1. Requirements

### Functional

* Support multiple payment providers
* Standard payment flow (validate → auth → pay → post-process)
* Logging, security, throttling
* Easy to add a new payment gateway

### Non‑Functional

* Extensible (Open–Closed Principle)
* Loose coupling (DIP)
* Testable
* Production‑friendly structure

---

## 2. High-Level Architecture

```
Client
  |
  v
PaymentService (Facade)
  |
  v
PaymentProxy (Security, Logging)
  |
  v
IPaymentGateway
  |
  +--> RazorpayPayment
  +--> StripePayment
```

---

## 3. Design Patterns Used

| Pattern         | Where              | Why                           |
| --------------- | ------------------ | ----------------------------- |
| Factory         | `PaymentFactory`   | Create gateways dynamically   |
| Template Method | `PaymentProcessor` | Fixed payment flow            |
| Proxy           | `PaymentProxy`     | Security, logging, throttling |
| Facade          | `PaymentService`   | Simple client API             |

---

## 4. Core Data Models

```cpp
struct PaymentRequest {
    double amount;
    string currency;
    string orderId;
    string userId;
};
```

```cpp
struct PaymentResponse {
    bool success;
    string transactionId;
    string message;
};
```

---

## 5. Payment Gateway Interface

```cpp
class IPaymentGateway {
public:
    virtual PaymentResponse pay(const PaymentRequest& request) = 0;
    virtual ~IPaymentGateway() = default;
};
```

* Client depends on abstraction
* Enables easy mocking & testing

---

## 6. Template Method – PaymentProcessor

```cpp
class PaymentProcessor {
public:
    PaymentResponse process(const PaymentRequest& request) {
        validate(request);
        authenticate();
        auto response = executePayment(request);
        postProcess(response);
        return response;
    }

protected:
    virtual void authenticate() = 0;
    virtual PaymentResponse executePayment(const PaymentRequest&) = 0;

    virtual void validate(const PaymentRequest& request) {
        if (request.amount <= 0)
            throw runtime_error("Invalid amount");
    }

    virtual void postProcess(const PaymentResponse& response) {
        // logging, metrics, DB update
    }
};
```

**Why Template Method?**

* Payment flow is fixed
* Gateways customize only required steps

---

## 7. Concrete Payment Gateways

### Razorpay

```cpp
class RazorpayPayment : public PaymentProcessor, public IPaymentGateway {
protected:
    void authenticate() override {
        cout << "Razorpay authentication" << endl;
    }

    PaymentResponse executePayment(const PaymentRequest& request) override {
        return {true, "RZP123", "Payment successful via Razorpay"};
    }

public:
    PaymentResponse pay(const PaymentRequest& request) override {
        return process(request);
    }
};
```

### Stripe

```cpp
class StripePayment : public PaymentProcessor, public IPaymentGateway {
protected:
    void authenticate() override {
        cout << "Stripe token validation" << endl;
    }

    PaymentResponse executePayment(const PaymentRequest& request) override {
        return {true, "STP456", "Payment successful via Stripe"};
    }

public:
    PaymentResponse pay(const PaymentRequest& request) override {
        return process(request);
    }
};
```

---

## 8. Factory Pattern – Gateway Creation

```cpp
enum class PaymentProvider {
    RAZORPAY,
    STRIPE
};

class PaymentFactory {
public:
    static unique_ptr<IPaymentGateway> create(PaymentProvider provider) {
        switch (provider) {
            case PaymentProvider::RAZORPAY:
                return make_unique<RazorpayPayment>();
            case PaymentProvider::STRIPE:
                return make_unique<StripePayment>();
            default:
                throw runtime_error("Unsupported provider");
        }
    }
};
```

**Adding a new gateway** = new class + one factory entry

---

## 9. Proxy Pattern – Security & Logging

```cpp
class PaymentProxy : public IPaymentGateway {
private:
    unique_ptr<IPaymentGateway> realGateway;

public:
    PaymentProxy(unique_ptr<IPaymentGateway> gateway)
        : realGateway(move(gateway)) {}

    PaymentResponse pay(const PaymentRequest& request) override {
        log(request);
        rateLimit(request.userId);
        return realGateway->pay(request);
    }

private:
    void log(const PaymentRequest& request) {
        cout << "Logging order " << request.orderId << endl;
    }

    void rateLimit(const string& userId) {
        // throttling logic
    }
};
```

**Why Proxy?**

* No change to gateway code
* Cross‑cutting concerns isolated

---

## 10. Payment Service (Facade)

```cpp
class PaymentService {
public:
    PaymentResponse makePayment(PaymentProvider provider,
                                const PaymentRequest& request) {
        auto gateway = PaymentFactory::create(provider);
        PaymentProxy proxy(move(gateway));
        return proxy.pay(request);
    }
};
```

---

## 11. Client Usage

```cpp
int main() {
    PaymentService service;

    PaymentRequest request{500.0, "INR", "ORDER123", "USER42"};

    auto response = service.makePayment(PaymentProvider::RAZORPAY, request);
    cout << response.message << endl;
}
```

---

## 12. UML Class Diagram (PlantUML)

```plantuml
@startuml

interface IPaymentGateway {
    + pay(request: PaymentRequest): PaymentResponse
}

abstract class PaymentProcessor {
    + process(request: PaymentRequest): PaymentResponse
    # validate(request): void
    # authenticate(): void
    # executePayment(request): PaymentResponse
    # postProcess(response): void
}

class RazorpayPayment
class StripePayment
class PaymentProxy
class PaymentFactory
class PaymentService

PaymentProcessor <|-- RazorpayPayment
PaymentProcessor <|-- StripePayment

IPaymentGateway <|.. RazorpayPayment
IPaymentGateway <|.. StripePayment
IPaymentGateway <|.. PaymentProxy

PaymentProxy --> IPaymentGateway
PaymentService --> PaymentFactory
PaymentFactory --> IPaymentGateway

@enduml
```

---

## 13. Extension Guide (Interview Gold)

### Add PayPal

1. Create `PaypalPayment`
2. Extend `PaymentProcessor`
3. Implement `IPaymentGateway`
4. Add one case in `PaymentFactory`

✅ No other code changes

---

## 14. Possible Enhancements

| Feature             | Pattern                 |
| ------------------- | ----------------------- |
| Retry & Idempotency | Decorator / Proxy       |
| Card / UPI / Wallet | Strategy                |
| Failover gateways   | Chain of Responsibility |
| Webhooks            | Observer                |
| Async payments      | Command                 |

---

## 15. One‑Line Interview Summary

> “This payment gateway uses **Template Method** for a standard payment flow, **Factory** for dynamic provider creation, and **Proxy** for security and logging, making the system fully extensible and plug‑and‑play.”
