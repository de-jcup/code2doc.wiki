#Eclipse
from root project simply call

```shell
gradlew eclipse
```
Now import from Eclipse:
File->Import->Existing projects

#### Settings done for eclipse via gradle build
- will setup every project with UTF-8 encoding
- will setup java class compiler to Version 6 
- will do project setups (gradle standard)

- .gitignore is already setup for ignoring generated eclipse parts

#Others
Sorry currently not supported out of the box
- settings above must be done manually or gradle build script must be extended