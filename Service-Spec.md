# 📦 Specs (Specifications)

The `@ServiceSpec` annotation is part of the **AppOps Specification Framework** that enables developers to define business-driven specifications in a structured, hierarchical manner.

---

## 📌 What are Specs?

**Specs** represent **business-level behavior** or configuration within a service. These specifications are designed to be domain-driven and variant-aware, capturing real-world use cases in an organized and scalable way.

Specs follow a **3-tier hierarchical model**:

Spec
└── Domain (e.g., Delivery)
└── Type (e.g., SmallPackage)
└── Variants (e.g., Delicate, Eatable, HasExpiry, Valuable)

# 🔖 `@ServiceSpec` Annotation (Java)

The `@ServiceSpec` annotation is used to define a **business specification** class in Java. This structure helps encapsulate behavior specific to a domain, type, and its variants.

Each spec class represents a unique, isolated, and configurable business scenario — promoting clean, extendable service logic.

---

## 🧩 Annotation

```java
@ServiceSpec(
    domain = "Delivery",
    type = "SmallPackage",
    variants = { "Delicate", "Eatable", "HasExpiry", "Valuable" }
)