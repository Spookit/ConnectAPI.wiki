# Introduction
ConnectAPI is a java library to call methods over socket, in other word, it allows you to invoke/call java method on another process/machine.

# Basic Usage
### Bridge Class
Bridge Class should be an interface, this will be the visible connector on your java code.
```java
package thito.connectapi.test;

public interface ExampleBridge {

	public int getAverage(int...numbers);
	
}
```
### Machine A (Example) Server Class
In this example, MachineA class will act as a server.
```java
package thito.connectapi.test;

import java.io.IOException;
import thito.connectapi.ConnectAPI;

public class MachineA {

	public static void main(String[]args) {
		try {
			// MachineA will act as a server, which can send and receive client requests
			// Specify port parameter on ConnectAPI constructor.
			ConnectAPI api = new ConnectAPI(8080, "theSameToken");
			api.addConnector(new ExampleHandler());
		} catch (IOException e) {
			System.out.println("Cannot start ConnectAPI");
			e.printStackTrace();
		}
	}

}
```
## Connector Handler Class
All method-invocation requests will be held in a Connector Class.
This class is written on Server Machine
```java
package thito.connectapi.test;

import java.util.Arrays;

public class ExampleHandler implements ExampleBridge {

	@Override
	public int getAverage(int... numbers) {
		return Arrays.stream(numbers).sum() / numbers.length;
	}

}
```
### Machine B (Example) Client Class
In this example, MachineB class will act as a Client
```java
package thito.connectapi.test;

import java.io.IOException;

import thito.connectapi.ConnectAPI;
import thito.connectapi.Connection;

public class MachineB {

	public static void main(String[]args) throws IOException {
		// MachineB will act as a client which only send request, so
		// you don't have to use constructor with port parameter in it.
		ConnectAPI api = new ConnectAPI("theSameToken");
		ExampleBridge bridge = 
				api.createBridge(new Connection("localhost", 8080), ExampleBridge.class);
		// the code below invokes the #getAverage(int...) method from the Server.
		int average = bridge.getAverage(80,90,65,75);
		System.out.println(average);
	}
}
```