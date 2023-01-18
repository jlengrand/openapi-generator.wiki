* The PR : https://github.com/OpenAPITools/openapi-generator/pull/14477
* The issue : https://github.com/OpenAPITools/openapi-generator/issues/14480
* Contributing : https://github.com/openapitools/openapi-generator/blob/master/CONTRIBUTING.md

---

Useful page : https://openapi.tools/

---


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

Generate output for Adyen from CLI

```
java -jar modules/openapi-generator-cli/target/openapi-generator-cli.jar generate  -i ../adyen/adyen-openapi/yaml/ManagementService-v1.yaml -o outAdyen -g jetbrains-http-client
```

Debug 

```
./bin/generate-samples.sh bin/configs/jetbrains-http-client-petstore-new.yaml -- --global-property debugOperations=true > report
```

OpenAPI Examples : 

* GitHub : https://github.com/github/rest-api-description
* Stripe : https://github.com/stripe/openapi
* Netlify : https://github.com/netlify/open-api
* Digital Ocean : https://github.com/digitalocean/openapi
* Azure : https://github.com/Azure/azure-rest-api-specs
* Box : https://github.com/box/box-openapi
* Adyen : https://github.com/Adyen/adyen-openapi