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
