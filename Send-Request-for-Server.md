Client class can send method-invocation request but not with receive method-invocation request. But Server class can do both. To create a ConnectAPI instance for Server class, you can use `new ConnectAPI(int port, String token)` constructor for it. You can also use the existing ConnectAPI instance (from `new ConnectAPI(String token)`), all you need to do is to start the internal server using `ConnectAPI#restartServer(int port)`.
```java
package thito.connectapi.test;

import java.io.IOException;

import thito.connectapi.ConnectAPI;
import thito.connectapi.Connection;

public class MachineA {

	public static void main(String[]args) {
		try {
			// This time, MachineA will act as Server class, but now it
			// will send request to another server class
			// Specify port parameter on ConnectAPI constructor.
			ConnectAPI api = new ConnectAPI(8080, "theSameToken");
			ExampleBridge bridge = api.createBridge(new Connection("127.0.0.1", 8012), ExampleBridge.class);
			int averaged = bridge.getAverage(219,421,51,421);
			System.out.println(averaged);
		} catch (IOException e) {
			System.out.println("Cannot start ConnectAPI");
			e.printStackTrace();
		}
	}

}
```