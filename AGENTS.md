## Cursor Cloud specific instructions

### Project Overview
autoCode is a Java-based code generator that reads annotated model classes and produces SQL DDL scripts and MyBatis Mapper XML files using Apache Velocity templates. It is a CLI tool (not a web application) with a `main()` entry point.

### Build & Run Commands
All Maven commands **must** include `-Dmaven.compiler.source=8 -Dmaven.compiler.target=8` because the `pom.xml` does not set a source/target level, and JDK 21 (installed in this environment) does not support the default Java 5 target.

- **Compile**: `mvn compile test-compile -Dmaven.compiler.source=8 -Dmaven.compiler.target=8`
- **Test**: `mvn test -Dmaven.compiler.source=8 -Dmaven.compiler.target=8`
- **Package**: `mvn package -Dmaven.compiler.source=8 -Dmaven.compiler.target=8`
- **Run code generator**: `mvn exec:java -Dexec.mainClass="autoCode.Main" -Dexec.classpathScope="test" -Dmaven.compiler.source=8 -Dmaven.compiler.target=8`

### Important Gotchas
- The `config-test.properties` references `project_url=/Users/lvhaizhen/git/autoCode`. On Linux, those output directories must be created manually before running Main: `sudo mkdir -p /Users/lvhaizhen/git/autoCode/src/main/resources/{sql,mapper} /Users/lvhaizhen/git/autoCode/src/main/java/com/joker/common/mapper && sudo chmod -R 777 /Users/lvhaizhen`
- `HelloVelocity.java` references `template/hellovelocity.vm` but the file on disk is `Hellovelocity.vm` (capital H). This is a pre-existing case sensitivity issue that only manifests on Linux.
- The `pom.xml` has duplicate dependency declarations (junit, velocity) that produce warnings but don't break the build.
- No external services (MySQL, Redis, MongoDB, etc.) are needed to run the code generator itself.
