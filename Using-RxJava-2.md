## Jersey Server
register `RxJerseyServerFeature` in `resourceConfig`
```java
resourceConfig.register(RxJerseyServerFeature.class);
```
Or
```java
RxJerseyServerFeature rxJerseyServerFeature = new RxJerseyServerFeature()
                .register(AuthInterceptor.class);

resourceConfig.register(rxJerseyServerFeature);
```

Update your resource, see example:
```java
@Path("/")
public class HelloResource {

    @GET
    public Maybe<HelloEntity> getAsync() {
        return Maybe.just(new HelloEntity());
    }


    public static class HelloEntity {
        public String hello = "world";
    }
}
```

## Inteceptor
You can use RxJava enabled interceptors
```java
public class SimpleInterceptor implements CompletableRequestInterceptor {
    public Completable intercept(ContainerRequestContext requestContext) {
        return Observable.complete();
    }
}
```

## Important notes
 - It's recommended to use `io.reactivex.Maybe` which could be 0 or 1 item or an error.
 - Multiple elements emitted in `Observable` or `Flowable` will be treated as error.
 - Empty `Observable`/`Maybe` will be treated as `204: No content`.
 - `Completable` will be executed and `204: No content` will be returned.
