# 🛠️ Service Lifecycle and Initialization Process

This page outlines the **lifecycle stages** of a service and describes the **initialization process**, including service identity generation and the service bootstrapping logic. The design ensures compatibility between code-based and zero-code services in a unified and neutral way.

---

## 📦 Service Lifecycle Stages

A service goes through the following three lifecycle stages:

1. **Initialization**  
   The service is loaded, configured, and prepared to handle operations.

2. **Serving**  
   The service becomes active and starts handling incoming requests or logic defined within it.

3. **Shutdown**  
   The service stops accepting new operations, releases resources, and shuts down gracefully.

---

## ⚙️ Service Initialization Process

During the initialization phase, the service undergoes the following key steps:

### 🧾 1. Service Identity Generation

Each service must have a unique identifier known as the **service ID**. The structure of the service ID is:
  `<deploymentId>`_`<serviceId>`
- `deploymentId` refers to the unique ID associated with the current deployment environment.
- `serviceId` refers to the specific identifier of the service itself.

This structure guarantees uniqueness across different deployments and services.

### 🔍 2. Service Bootstrapping Logic

The `ServiceProcessor` is responsible for bootstrapping the service. It performs the following steps:

- It first attempts to **retrieve the `serviceId`** from a provided configuration or environment.
- If the `serviceId` is **not found**, it will:
  - Look for a class annotated with `@Service`.
  - Automatically generate a `serviceId` using the name of that annotated class.

This mechanism makes the service bootstrapping process **code vs zero-code neutral**.

> ✅ **Default behavior:**  
> If no `serviceType` is specified, it is assumed to be `mixed`.  
> This allows the service to support both:
> - Code-based logic, and  
> - Declarative service definitions (e.g., from configuration files).