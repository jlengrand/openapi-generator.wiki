This repo proposes a minimal OpenAPI generator for the [Jetbrains HTTP Client](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html)


# Useful links (for me)

* **[An example of generated HTTP Client file for the Petstore](https://github.com/OpenAPITools/openapi-generator/blob/16a320dabd52c4596f918825c0870ba5907b9ed9/samples/client/petstore/jetbrains/http/client/Apis/PetApi.http)**
* The open [PR](https://github.com/OpenAPITools/openapi-generator/pull/14477) on the main project
* The open [Feature Request](https://github.com/OpenAPITools/openapi-generator/issues/14480) on the main project


# Why

The [Jetbrains HTTP Client](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html) is currently not supported in Open API. You can only create them yourself, or get IntelliJ to generate them for you.
With the newly released [Jetbrains HTTP Client CLI](https://blog.jetbrains.com/idea/2022/12/http-client-cli-run-requests-and-tests-on-ci/), I believe this generator can be useful to quickly generate full testing landscape for project APIs, and potentially include them as part of automated CI as well.

# Current status

Current support is pretty basic. For a given OpenAPI file, the current generator creates a HTTP request for each endpoint, with variable parameters w[here](https://github.com/jlengrand/openapi-generator/issues) necessary. It also supports Content-Type headers.
You can find a list of features that I want to add in the longer run over here.

# Checking the output

For the 3.0 Petstore, you can find the generated [README](https://github.com/jlengrand/openapi-generator/blob/feat/jetbrains-http-client/samples/client/petstore/jetbrains/http/client/README.md) as well as one of the generated [API Files](https://github.com/jlengrand/openapi-generator/blob/feat/jetbrains-http-client/samples/client/petstore/jetbrains/http/client/Apis/PetApi.http#addpet).

# Trying it yourself 

Because the generator is currently not merged, you can only try it by cloning my branch. Here is how to do it, and test the generator on an OpenAPI file of your choice

```
$ git clone https://github.com/jlengrand/openapi-generator.git; cd openapi-generator
$ git checkout feat/jetbrains-http-client
$ ./mvnw clean package # I've had issues with JDK 17, possibly use JDK 11
$ java -jar modules/openapi-generator-cli/target/openapi-generator-cli.jar generate  -i modules/openapi-generator/src/test/resources/3_0/petstore.yaml -o outPetstore -g jetbrains-http-client # now generate!
$ cd outPetstore # check output in outPetstore!
```

# How you can help

It's a very first iteration, so I'd love if you could try with your own OpenAPI files and see if you see anything fishy. In which case you can [open an new issue](https://github.com/jlengrand/openapi-generator/issues) or hit me up on [Mastodon](https://mastodon.online/@jlengrand) and [Twitter](https://twitter.com/jlengrand/). 