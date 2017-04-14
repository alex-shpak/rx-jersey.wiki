## Simplest configuration
```java
resourceConfig.register(RxJerseyServerFeature.class);
resourceConfig.register(RxJerseyClientFeature.class);
```

## Detailed configuration
```java
RxJerseyServerFeature rxJerseyServerFeature = new RxJerseyServerFeature();
rxJerseyServerFeature.register(AuthRequestInterceptor.class)

RxJerseyClientFeature rxJerseyClientFeature = new RxJerseyClientFeature();
rxJerseyClientFeature.register(client);

resourceConfig.register(rxJerseyServerFeature);
resourceConfig.register(rxJerseyClientFeature);
```