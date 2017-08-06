Let’s get started with RestServer. The first thing you need to do, if you haven’t already done so, is download the RestServer library.

## Installing with Gradle
Modify your build.gradle to include:

    repositories {
        mavenCentral()
        maven { url "https://jitpack.io" }
    }

    compile 'com.github.skornei:restserver:1.0.0+'

## Configuring Your Project

Init module in you class.

```java
private RestServer restServer;

...

restServer = new RestServer(8080);
restServer.addController(PingController.class);
restServer.setConverter(new JsonConverter());

...

restServer.start(); or restServer.stop();
```

Create classes for controllers. Don’t worry though, this part is easy.

```java
@RestController("/ping")
public class PingController {

    @GET
    public void ping() {
        ...
    }

    private static String getStackTrace(Throwable throwable) {
        StringWriter stringWriter = new StringWriter();
        throwable.printStackTrace(new PrintWriter(stringWriter));
        return stringWriter.toString();
    }

    @ExceptionHandler
    @Produces(ResponseType.TEXT_PLAIN)
    public void handleThrowable(Throwable throwable, ResponseInfo response) {
        String throwableStr = getStackTrace(throwable);
        response.setBody(throwableStr.getBytes());
    }
}
```