Starting with version 4.0.0, Shoulder Surfing Reloaded provides a public interface to access previously internal values for third party mod developers through its API package.
The API can be accessed in the following way:

```java
import com.github.exopandora.shouldersurfing.api.client.IShoulderSurfing;

IShoulderSurfing instance = IShoulderSurfing.getInstance();
```

> [!NOTE]
> A mod loader specific implementation must be present at runtime.
