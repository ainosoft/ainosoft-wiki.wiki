# AppOps Slim Test Harness & MockApiProxyInvocationHandler

## Overview

This documentation describes a **universal test harness** for AppOps-based services, using a custom `MockApiProxyInvocationHandler` and a reusable `ServiceStartTestHarness`.  
With this pattern, you can **start any AppOps service** in a test context, with service API calls intercepted and safely mocked.  
You can use these classes by adding them to your test or main build as a JAR, then invoking the harness and mock handler before service startup.

---

```mermaid
flowchart TD
    A([Test Harness:<br>ServiceStartTestHarness])
    B{{Injects<br>Mock Handler}}
    C([ServiceSlimModule.<br>proxyInvocationHandler])
    D([MockApiProxyInvocation<br>Handler])
    E([Intercepts<br>Service API Calls])
    F([Returns<br>Mock Responses])
    G([Service EntryPoint<br>Startup])

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

## Directory & File Structure

- **appops-br-slim-base**  
  - `src/main/java/org/appops.slim.base.mockSlim/`
    - `MockApiProxyInvocationHandler.java` - Custom handler to mock all service API calls.
    - `ServiceStartTestHarness.java` - Harness to inject the handler and bootstrap any service.

- **appops-amur-polymorphic-service-host (example)**
  - `src/test/java/startServiceTest/PolymorphicServiceMockStart.java` - Test showing how to use the harness to boot a polymorphic service.

---

## Key Concepts

### MockApiProxyInvocationHandler

- A subclass of `ApiProxyInvocationHandler` that intercepts all service calls.
- Provides mock responses for methods, especially ServiceMetaManager and common service API interfaces.
- Ensures service startup does not depend on real ServiceStore, DB, remote endpoints, etc.

### ServiceStartTestHarness

- Utility class to inject your static mock handler into the `ServiceSlimModule`.
- Can be called before starting any service entry point.
- Makes it possible to run service boot tests in isolation.

---

## How It Works

### Step-by-Step Flow

1. **Prepare the Mock Handler**  
   - The handler is designed to intercept all service API calls, returning safe defaults or empty collections.

2. **Inject the Handler**  
   - Use `ServiceStartTestHarness.injectStaticMockHandler()` to set the static proxy handler in Guice's `ServiceSlimModule`.

3. **Start the Service**  
   - Create and start your service entry point as usual (`entryPoint.startService(args)`).
   - All service API calls will now be handled by your mock.

4. **Test Initialization**  
   - The service will start without requiring real infrastructure or external dependencies.

---

## Usage Example

### 1. Add JAR Dependency

- Build and package `appops-br-slim-base` with `MockApiProxyInvocationHandler.java` and `ServiceStartTestHarness.java`.
- Add the JAR to your target service's classpath.

### 2. Write a Test

**Example: Polymorphic Service Startup Test**

```java name=PolymorphicServiceMockStart.java
package startServiceTest;

import org.junit.jupiter.api.Test;
import org.appops.amur.polymorphic.service.host.PolymorphicServiceHostEntryPoint;
import org.appops.slim.base.mockSlim.ServiceStartTestHarness;

public class PolymorphicServiceMockStart {

    @Test
    public void testStartServiceWithStaticMockHandler() throws Exception {
        String[] args = { "--profile=test", "--service=user" };
        new ServiceStartTestHarness().injectStaticMockHandler();
        PolymorphicServiceHostEntryPoint entryPoint = new PolymorphicServiceHostEntryPoint();
        entryPoint.startService(args);
        // Optionally add assertions here
    }
}
```

**You can use this pattern for any service entry point.**

