# Introduction

In Tomcat, TSL/SSL encryption is implemented in three way:

1. With JSSE, the Java TSL/SSL encryption
2. With Tomcat native (tc-native) through APR and OpenSSL
3. With Tomcat native for netty (tc-native-netty) which is a fork of tc-native and integrated into netty

In Tomcat three different types of connector for the HTTP 1.1 protocol exist:

1. APR connector (with tc-native)
2. NIOEndpoint
3. NIO2Endpoint

Tomcat provides a standardized way for using a TSL/SSL implementation into a connector. For that, abstract classes and interfaces have been defined in the package `org.apache.tomcat.util.net`. For example, the JSSE implementation in Tomcat extends and implemented from these classes and interfaces. In NIO2 the interaction with the JSSE implementation is hidden through generic methods for a TSL/SSL interaction.

# The idea

The idea is to integrate OpenSSL directly into Tomcat without using netty or a lot of C code. For this we take the code of tc-native-netty and use as most as possible the code of Tomcat instead of netty.

Concretely, our OpenSSL implementation should be used by the connector NIO2. For that we follow the structure given by Tomcat for a TLS/SSL implementation, the same as the JSSE implementation. At the end, it should be possible to specify in the file `conf/server.xml` the type of SSL implementation to use for the connector NIO2.

Expected some little changes we will not modify Tomcat for our implementation. We will provide a JAR that can be added to the Tomcat's class path.

In consequence, the connector NIO2 will have two possibilities for the TLS/SSl encryption, one with JSSE, one with OpenSSL through tc-native-netty. All of that without changing a lot of code into Tomcat or creating a new connector. Just by adding a JAR to the classpath and doing some configuration. But for that, Tomcat must be modified a little as explained below.

# Problems

If we look at the code of `org.apapche.tomcat.util.net.NIO2Endpoint`, we see that the SSL interaction is quite independent of the SSL implementation. The SSL methods called are implementation independent because they are from abstract classes and interfaces and hide the SSL implementation logic. But, the SSL context is from the Java TSL/SSL implementation and is not implementation independent.

In consequence, for adding a new TSL/SSL implementation to the connector NIO2, we need to provide an implementation independent context.

# The solution

We create an abstract class `SslContext` which define abstract methods that every contexts of TSL/SSL implementations must define. After that, we create two classes extending `SslContext`:
1. `JSSESslContext` which has an instance of the `javax.net.ssl.SSLContext` and simply call the methods of `javax.net.ssl.SSLContext`
2. `OpenSslContext` which use the OpenSSL context. Making the bridge between the defined methods and OpenSSL is not obvious. But we can take inspiration from the netty `io.netty.handler.OpenSslCOntext`

Finally, we need to replace `javax.net.ssl.SSLContext` by our class `SslContext` in:

* `org.apache.util.net.NIO2Endpoint`
* `org.apache.util.net.SSLUtil`
* In consequence in `org.apache.util.net.jsse.JSSESocketFactory` because it implements `org.apache.util.net.SSLUtil`

To define which methods to add in our class `SslCOntext`, we search in the code of Tomcat (for the Nio2 connector) which methods of `javax.net.ssl.SSLContext` where called and we add the methods with the same signature to our classe `SslContext`

Here are the abstract methods of `SslCOntext`

```java
    public abstract void init(KeyManager[] kms, TrustManager[] tms, SecureRandom sr) throws KeyManagementException;
    public abstract SSLSessionContext getServerSessionContext();
    public abstract SSLEngine createSSLEngine();
    public abstract SSLServerSocketFactory getServerSocketFactory();
    public abstract SSLParameters getSupportedSSLParameters();
    protected abstract void initiateProtocol(String protocol) throws NoSuchAlgorithmException;
```

# Conclusion

To summarize, integrating OpenSSL directly into Tomcat requires to:

* add two classes, `SslContext` and `JSSESslContext`
* modify one line of code in three classes (`NIO2Endpoint`, `SSLUtil`, `JSSESocketFactory`)
* modify the file `conf/server.xml` to use the connector NIO2 with the OpenSSL implementation
* add our JAR in the Tomcat class path

Our JAR, will contain many classes to permit the use of OpenSSL in NIO2. The most important are listed:
* `OpenSslContext extends SslContext`
* `OpenSslEngine extends javax.net.ssl.SSLEngine`
* `OpenSslImplementation extends org.apache.util.net.SSLImplementation`
* `OpenSslSession extends javax.net.ssl.SSLSession`
* `OpenSslSocketFactory implements org.apache.tomcat.util.net.SSLUtil`
* `OpenSslSupport implements org.apache.tomcat.util.net.SSLSessionManager, org.apache.tomcat.util.net.SSLSupport`