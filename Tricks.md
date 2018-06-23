# Spring Data

JBacon has created to use with spring data, but can be used with any persist method.

To avoid write a `persist` method on each factory you can create a `SpringDataFactory` like this:

```java
@Component
public abstract class SpringDataFactory<T> extends JBacon<T> implements ApplicationContextAware {

    private CrudRepository<T, Serializable> repository;

    @Override
    @SuppressWarnings("unchecked")
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        Repositories repositories = new Repositories(applicationContext);
        Optional<Object> repositoryFor = repositories.getRepositoryFor(getDefault().getClass());
        this.repository = (CrudRepository<T, Serializable>) repositoryFor.orElse(null);
    }

    @Override
    protected abstract T getDefault();

    @Override
    protected abstract T getEmpty();

    @Override
    protected void persist(T t) {
        this.repository.save(t);
    }
}
```

And yours factory extends now `SpringDataFactory` and override only `getDefault` and `getEmpty`.