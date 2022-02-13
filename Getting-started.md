**IMPORTANT:** if you plan to use the API for a plugin for Minecraft 1.7-1.13, please follow the [getting started guide for HeadsPluginAPI 1.9 and older](https://github.com/CC007/HeadsPluginAPI/wiki/Getting-started-(version-1.9-and-older)). 

---



## API dependency
If you want to use the API in your own plugin, you can import the following dependency into your maven project:
```
<!-- HeadsPlugin API -->
<dependency>
    <groupId>com.github.CC007.headsplugin-build</groupId>
    <artifactId>headsplugin-api</artifactId>
    <version>3.0.0</version>
    <scope>provided</scope>
</dependency>

```

### Repository

To use this dependency, you need to add the following repository to your maven project:
```
<repositories>
    <repository>
        <id>hpa</id>
        <url>https://maven.pkg.github.com/CC007/HeadsPluginAPI</url>
    </repository>
</repositories>
```
Be sure to follow [this](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry) guide to be able to connect to that repository.

---

## Javadoc

To get a better description of what all the functions in the API do, you an attach a javadoc file to the HeadsPluginAPI library/dependency. You can find the Javadoc file [here](https://github-registry-files.githubusercontent.com/132484303/f8b34c00-8cd7-11ec-9283-7283a92ddd9a?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20220213%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220213T220256Z&X-Amz-Expires=300&X-Amz-Signature=ba8774eed916fd464108b43e665f98282adf777bbf8747bc84bcf207328fca04&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=132484303&response-content-disposition=filename%3Dheadsplugin-api-3.0.0-javadoc.jar&response-content-type=application%2Foctet-stream).

If you want to look at the javadoc yourself, you can find it here: https://cc007.github.io/HeadsPluginAPI/v3.0.0/apidocs/