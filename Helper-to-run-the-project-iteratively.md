Writing this mostly because I don't want to pollute the repo with a .sh file that I'll have to ignore 😊.

To recompile and regenerate : 

```
mvn clean package -DskipTests
./bin/generate-samples.sh bin/configs/jetbrains-http-client-petstore-new.yaml
```

or all together : 

```
mvn clean package -DskipTests; ./bin/generate-samples.sh bin/configs/jetbrains-http-client-petstore-new.yaml
```

--- 

Editor : https://editor-next.swagger.io/
Definition used : https://raw.githubusercontent.com/OpenAPITools/openapi-generator/master/modules/openapi-generator/src/test/resources/3_0/petstore.yaml

---

Code is in 

```
JetbrainsHttpClientClientCodegen, 
jetbrains-http-client
README.mustache
api.mustache
model.mustache
jetbrains-http-client-petstore-new.yaml
```

and output is in 

```
samples/client/petstore/jetbrains/http/client
(and samples/client/petstore/jetbrains-bkp/http/client)
PetApi.http
StoreApi.http
UserApi.http
README.md
```

Full list of variables in operations : 

https://github.com/openapitools/openapi-generator/wiki/Mustache-Template-Variables