# RetrofitServiceGenerator
This class helps to create Retrofit service.

```java
PhotoKingdomService service;
service = RetrofitServiceGenerator.createService(PhotoKingdomService.class);
```

# PhotoKingdomService
This interface defines HTTP requests for [Retrofit 2](http://square.github.io/retrofit/).

## Declaration
```java
// Multipart Content-Type (e.g. images)
@Multipart
@POST("upload/avatar")
Call<AvatarImage> uploadAvatarImage(@Part MultipartBody.Part file);

// POST
@POST("api/residents")
Call<Resident> createResident(@Body Resident resident);

// GET (collection)
@GET("api/continents")
Call<List<Continent>> getContinents();

// GET (object)
@GET("api/continents/{id}")
Call<Continent> getContinentById(@Path("id") int continentId);
```

# Request and Response
## Model
Use **@SerializedName(String value)** annotation to serialize response body

**value** must be same as field name of return object

```java
public class Continent {
    @SerializedName("Id")
    private int id;
    @SerializedName("Name")
    private String name;
    
    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```
## Collection
```java
PhotoKingdomService service;
service = RetrofitServiceGenerator.createService(PhotoKingdomService.class);

// Returns a collection
Call<List<Continent>> call = service.getContinents();
        call.enqueue(new Callback<List<Continent>>() {
            @Override
            public void onResponse(Call<List<Continent>> call, Response<List<Continent>> response) {
                if (response.isSuccessful()) {
                    // response.body() is list of continents
                    List<Continent> continents = response.body();
                } else {
                    // response.errorBody().string()
                }
            }

            @Override
            public void onFailure(Call<List<Continent>> call, Throwable t) {
                Log.d(TAG, t.getMessage());
            }
        });
```

## Object
```java
...
int continentId = 1;
// Returns an object
Call<Continent> call = service.getContinentById(continentId);
        call.enqueue(new Callback<Continent>() {
            @Override
            public void onResponse(Call<Continent> call, Response<Continent> response) {
                if (response.isSuccessful()) {
                    // response.body() is a continent
                    Continent continent = response.body();
                } else {
                    ...
                }
            }

            @Override
            public void onFailure(Call<Continent> call, Throwable t) {
                ...
            }
        });
```