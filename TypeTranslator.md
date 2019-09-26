# Page On Maintenance
You can use TypeTranslator when you have a method to invoke, but the client does not have class parameter required on the server.
For example;
In Server Machine, you have this bridge:
```java
package thito.connectapi.test;

public interface ExampleServerMachineBridge {

	public SecretResult getAverage(SecretPassage n);
	
	public static class SecretResult {
		public int result;
		public SecretResult(int res) {
			result = res;
		}
	}
	public static class SecretPassage {
		public int[] array;
		public SecretPassage(int...array) {
			this.arrg
	}
}
```
as you can see, the method `getAverage` uses `SecretPassage` class and `SecretResult` class.
but let see on Client Machine Bridge
```java
package thito.connectapi.test;

public interface ExampleClientMachineBridge {

	public int getAverage(int...array);
	
}
```
the Client machine doesn't know what is `SecretPassage` and `SecretResult` class!

To fix this case, you can use TypeTranslator and register it on Server class.
Example for this case
```java
package thito.connectapi.test;

import thito.connectapi.TypeTranslator;
import thito.connectapi.test.ExampleServerMachineBridge.SecretResult;

public class ExampleSecretResultTranslator implements TypeTranslator {

	@Override
	public String getTargetTypeName() {
		return "thito.connectapi.test.ExampleServerMachineBridge.SecretResult";
	}

	@Override
	public Object wrap(Object o) {
		// on this example, the integer will stringified.
		return o.toString();
	}

	@Override
	public Object unwrap(Object o) {
		// after wrapped, the unwrapper will reparse it back to an int
		return new SecretResult(Integer.parseInt((String)o));
	}
	
}
```
```java
package thito.connectapi.test;

import thito.connectapi.TypeTranslator;
import thito.connectapi.test.ExampleServerMachineBridge.SecretPassage;

public class ExampleSecretPassageTranslator implements TypeTranslator {

	@Override
	public String getTargetTypeName() {
		return SecretPassage.class.getName();
	}

	@Override
	public Object unwrap(Object o) {
		return new SecretPassage((int[])o);
	}

	@Override
	public Object wrap(Object o) {
		return o;
	}

}
```
and then register it (on Server Side)
```java
		ConnectAPI api; // the api instance
		api.registerTranslator(int.class.getName(), new ExampleSecretResultTranslator());
		api.registerTranslator(int[].class.getName(), new ExampleSecretPassageTranslator());
```

without TypeTranslator, it will throw error
```
Exception in thread "main" java.lang.reflect.UndeclaredThrowableException
	at com.sun.proxy.$Proxy0.getAverage(Unknown Source)
	at thito.connectapi.test.MachineB.main(MachineB.java:16)
Caused by: java.util.concurrent.ExecutionException: java.lang.Exception: we don't have that class: thito.connectapi.test.ExampleClientMachineBridge
	at java.util.concurrent.FutureTask.report(Unknown Source)
	at java.util.concurrent.FutureTask.get(Unknown Source)
	at thito.connectapi.ConnectAPI.lambda$0(ConnectAPI.java:130)
	... 2 more
Caused by: java.lang.Exception: we don't have that class: thito.connectapi.test.ExampleClientMachineBridge
	at thito.connectapi.ErrorResponse.Throw(ErrorResponse.java:21)
	at thito.connectapi.ConnectorServer.lambda$1(ConnectorServer.java:115)
	at java.util.concurrent.FutureTask.run(Unknown Source)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(Unknown Source)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(Unknown Source)
	at java.lang.Thread.run(Unknown Source)
```
but if you used TypeTranslator, there will be no error.