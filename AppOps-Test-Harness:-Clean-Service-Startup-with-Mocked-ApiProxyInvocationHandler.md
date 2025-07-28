# AppOps Slim Test Harness & MockApiProxyInvocationHandler

## Overview

This documentation describes a **universal test harness** for AppOps-based services, using a custom `MockApiProxyInvocationHandler` and a reusable `ServiceStartTestHarness`.  
With this pattern, you can **start any AppOps microservice** (including polymorphic and user services) in a test context, with service API calls intercepted and safely mocked.  
You can use these classes by adding them to your test or main build as a JAR, then invoking the harness and mock handler before service startup.

---

```mermaid
flowchart TD
    A([Test Harness:<br>ServiceStartTestHarness])
    B{{Injects<br>Mock Handler}}
    C([ServiceSlimModule.<br>proxyInvocationHandler])
    D([MockApiProxyInvocationHandler])
    E([Intercepts<br>Service API Calls])
    F([Returns<br>Mock Responses])
    G([Service EntryPoint<br>Startup])
    H([Service Boots Without<br>Real Dependencies])

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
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

---

## Mock Handler Implementation

**(src/main/java/org/appops.slim.base.mockSlim/MockApiProxyInvocationHandler.java)**
```java
package org.appops.slim.base.mockSlim;

import java.lang.reflect.Method;
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashMap;
import java.util.Map;
import org.appops.slim.base.invocation.ApiProxyInvocationHandler;

public class MockApiProxyInvocationHandler extends ApiProxyInvocationHandler {
    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println(" MockApiProxyInvocationHandler.invoke() called for method: " + method.getName());
        String declaringClass = method.getDeclaringClass().getSimpleName();
        switch (declaringClass) {
            case "ServiceMetaManager":
                return handleServiceMetaManagerCall(method, args);
            default:
                return handleGenericServiceCall(method, args);
        }
    }

    private Object handleServiceMetaManagerCall(Method method, Object[] args) {
        System.out.println("Mocking ServiceMetaManager." + method.getName() + "()");
        switch (method.getName()) {
            case "registerServiceMeta": return "MOCK_REGISTERED";
            case "getServiceMeta":
            case "getServiceRoute":
            case "getOpMeta": return null;
            case "getAllRoutes":
            case "readAllServices":
            case "getServicesByPage":
            case "getServiceInterfaces":
            case "getOperations":
            case "getFilteredServices":
            case "getOperationParameters": return new ArrayList<>();
            default: return null;
        }
    }

    private Object handleGenericServiceCall(Method method, Object[] args) {
        System.out.println(" Mocked " + method.getDeclaringClass().getSimpleName() + "." + method.getName());
        Class<?> returnType = method.getReturnType();
        if (returnType == void.class) return null;
        if (returnType == String.class) return "MOCK_RESPONSE";
        if (returnType == boolean.class || returnType == Boolean.class) return true;
        if (returnType == int.class || returnType == Integer.class) return 0;
        if (returnType == long.class || returnType == Long.class) return 0L;
        if (Collection.class.isAssignableFrom(returnType)) return new ArrayList<>();
        if (Map.class.isAssignableFrom(returnType)) return new HashMap<>();
        return null;
    }
}
```

---

## Service Harness Implementation

**(src/main/java/org/appops.slim.base.mockSlim/ServiceStartTestHarness.java)**
```java
package org.appops.slim.base.mockSlim;

import java.lang.reflect.Field;
import org.appops.slim.base.injection.ServiceSlimModule;

public class ServiceStartTestHarness {
    public void injectStaticMockHandler() throws Exception {
        Field staticHandlerField = ServiceSlimModule.class.getDeclaredField("proxyInvocationHandler");
        staticHandlerField.setAccessible(true);
        staticHandlerField.set(null, new MockApiProxyInvocationHandler()); 
        System.out.println("Custom MockApiProxyInvocationHandler injected into ServiceSlimModule.");
    }
}## # 
```
---