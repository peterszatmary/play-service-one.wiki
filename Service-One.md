# Service One

...

## Usage

is used as microservice in ... TODO ... project.

You can use this project also standalone or with other two

- play-service-backend
- play-main-microservice-arch

### 


- GET /calculation/big 
- @controllers.Application.doBigCalculation()
- does some mocked calculation (return just random number value in some big delay)

```java
 public F.Promise<Result> doBigCalculation() {
        return F.Promise.promise(() -> calculationSystem.calculationBig()) // non-blocking with F.Promise.promise
                .map(x -> {
                    Map<String, Integer> data = new HashMap<>();
                    data.put("result", x);
                    return data;
                })
                .map(Json::toJson)
                .map(jsonResponse -> (Result) ok(jsonResponse))
                .recover(t -> badRequest(t.getMessage() + "\n"));
    }
```


- GET /calculation/small 
- @controllers.Application.doSmallCalculation() 
- does some mocked calculation (return just random number value in some  small delay)


```java
 public F.Promise<Result> doSmallCalculation() {
        return F.Promise.promise(() -> calculationSystem.calculationSmall()) // non-blocking with F.Promise.promise
                .map(x -> {
                    Map<String, Integer> data = new HashMap<>();
                    data.put("result", x);
                    return data;
                })
                .map(Json::toJson)
                .map(jsonResponse -> (Result) ok(jsonResponse))
                .recover(t -> badRequest(t.getMessage() + "\n"));
    }
```

- GET /showRunProperties 
- @controllers.Application.showRunProperties()
- shows just run properties, not insteresting for repo purpose



## Deployment

```shell
./activator stage
```

or with other projects

```shell
./activator stage -Dhttp.port=9001
```

or in development mode

```shell
./activator run
```

or with other projects

```shell
./activator run -Dhttp.port=9001
```

## Configuration


See **conf/mock.conf.**

```java
big.exception=false
big.delay=5000
small.exception=false
small.delay=2 
```

As you see you can here change the dellays for calculations and also tell if ends with error or not.



