## Jersey Client

Register Jersey feature
```java
RxJerseyClientFeature rxJerseyClientFeature = new RxJerseyClientFeature();
rxJerseyClientFeature.register(client)
resourceConfig.register(rxJerseyClientFeature);
```
Default client will be used if not provided

## Proxy client
You can inject proxy client with `@Remote` annotation
```java
@Path("/example/")
public class GithubResource {

    @Remote("https://api.github.com/")
    private GithubApi githubApi;

    @GET
    @Path("github")
    public Single<GithubRepository> getRepository() {
        return githubApi.getRepository("alex-shpak", "rx-jersey").toSingle();
    }
}
```

You can use relative path as annotation value. For example if your root path is `/app/` then `@Remote("/endpoint/")` will point client to `/app/endpoint/`