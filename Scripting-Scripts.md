see file config/script-module-configuration.xml

and schemas doc/schema/net/anwiba/schema/module/scripting/configuration.xsd

### Groovy
Configuration
```xml
<script:script>
 <script:language>GROOVY</script:language>
 <script:groovyScript>
  <script:uri>LoadShapeFile.groovy</script:uri>
 </script:groovyScript>
</script:script>
``` 
Example
```groovy
import net.anwiba.scripting.groovy.JGISShellGroovyScript
@groovy.transform.BaseScript JGISShellGroovyScript facade

map().
  add("Bundesl\u00e4nder",
    layerReference(
      "\$SYSTEM{jgisshell.workingpath}/data/bundeslaender.shp"
    )
  );
``` 
### Java
Configuration
```xml
<script:script>
 <script:language>JAVA</script:language>
 <script:javaClass>
  <script:name>net.anwiba.script.java.LoadShapeFile</script:name>
 </script:javaClass>
</script:script>
``` 
Example
```java
package net.anwiba.script.java.example;

import java.io.IOException;
import java.lang.reflect.InvocationTargetException;

import net.anwiba.commons.message.IMessageCollector;
import net.anwiba.commons.process.cancel.ICanceler;
import net.anwiba.commons.reflection.annotation.Injection;
import net.anwiba.commons.reflection.annotation.Nullable;
import net.anwiba.gis.api.IFacade;
import net.anwiba.scripting.api.java.IScript;

public class LoadShapeFile implements IScript {

  @Nullable
  @Injection
  private final IMessageCollector monitor = null;

  @Nullable
  @Injection
  private final ICanceler canceler = null;

  @Injection
  private final IFacade facade = null;

  @Override
  public void excecute() throws InterruptedException, InvocationTargetException {
    try {
        facade
          .map()
          .add("Bundesl\u00e4nder", //$NON-NLS-1$
            facade.layerReference(
             "$SYSTEM{jgisshell.workingpath}/data/bundeslaender.shp" //$NON-NLS-1$
            )
          );
    } catch (final IOException exception) {
        throw new InvocationTargetException(exception);
    }
  }
}
``` 
