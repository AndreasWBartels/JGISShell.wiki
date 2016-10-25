## Java Doc

Open Menu Help -> API

## Scripts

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
## Anchor Points
Configuration

see file config/script-module-configuration.xml
and schemas doc/schema/net/anwiba/schema/module/scripting/configuration.xsd

###Initialisation
Configuration
```xml
  <initializer>
    <script:language>GROOVY</script:language>
    <script:groovyScript>
        <script:uri>LoadMap.groovy</script:uri>
    </script:groovyScript>
  </initializer>
``` 
Groovy Binding
* facade

Java Injection
* IFacade

### Closing
Configuration
```xml
  <closer>
    <script:language>GROOVY</script:language>
    <script:groovyScript>
        <script:uri>WriteMap.groovy</script:uri>
    </script:groovyScript>
  </closer>
``` 
Groovy Binding
* facadeChapter 

Java Injection
* IFacade

### Mode
Configuration
```xml
  <modes>
    <mode>
        <name>FOO</name>
        <description>Foo and so on</description>
        <icon>net/anwiba/script/icons/misc.png</icon>
        <initializer>
          :
        </initializer>
        <script>
          :
        </script>
        <closer>
          :
        </closer>
    </mode>
  </modes>
``` 
Groovy Binding
* coordinate
* coordinateReferenceSystem
* geometryReceiver
* facade

Java Injection
* ICoordinate
* ICoordinateReferenceSystem
* IGeometryReceiver
* IFacade

### Toolbar
Configuration
```xml
  <toolbar>
    <toolbaritem>
        <menu:name>Load Backup</menu:name>
        <menu:icon>net/anwiba/script/icons/misc.png</menu:icon>
        <menu:tooltip>&lt;html&gt;Load Backup&lt;br&gt;(Scripting Example)&lt;/html&gt;</menu:tooltip>
        <script:script>
          :
        </script:script>
    </toolbaritem>
    <toolbaritem>
        :
    </toolbaritem>
  <toolbar>
``` 
Groovy Binding
* monitor
* canceler
* facade

Java Injection
* IMessageCollector
* ICanceler
* IFacade

### Menu
Configuration
```xml
  <menu:menus>
    <menu:menu>
        <menu:name>Scripting</menu:name>
        <menu:submenu>
          <menu:name>Deutschland</menu:name>
          <menu:menuitem>
            <menu:name>Deutschland</menu:name>
            <script:script>
                :
            </script:script>
          </menu:menuitem>
            :
        <menu:submenu>
          :
        <menu:menuitem>
          <menu:name>Create Polygons</menu:name>
          <script:script>
            :
          </script:script>
        </menu:menuitem>
        :
    <menu:menu>
        :
  <menu:menus>
``` 
Groovy Binding
* monitor
* canceler
* facade

Java Injection
* IMessageCollector
* ICanceler
* IFacade

### Popup Menus
Configuration
```xml
    <popup:popup>
        <popup:type>{Anchor Point}</popup:type>
        <popup:menuitem>
          <popup:name>Map Popup Script (groovy)</popup:name>
          <popup:applicable>
            <popup:script>
                :
            </popup:script>
          </popup:applicable>
          <script:script>
            :
          </script:script>
        </popup:menuitem>
        <popup:menuitem>
          <popup:name>Map Popup Script (java)</popup:name>
          <script:script>
            :
          </script:script>
        </popup:menuitem>
    </popup:popup>
  </popup:popups>
``` 
Groovy Binding
* monitor
* canceler
* facade

Java Injection
* IMessageCollector
* ICanceler
* IFacade

### Map Popup Menu
Configuration
```xml
    <popup:popup>
        <popup:type>Map</popup:type>
        <popup:menuitem>
        ```:
        </popup:menuitem>
         :
    </popup:popup>
``` 
Groovy Binding
* monitor
* canceler
* facade

Java Injection
* IMessageCollector
* ICanceler
* IFacade

### Legend Popup Menu
Configuration
```xml
    <popup:popup>
        <popup:type>Layer</popup:type>
        <popup:menuitem>
           :
        </popup:menuitem>
         :
    </popup:popup>
``` 
Groovy Binding
* monitor
* canceler
* facade

Java Injection
* IMessageCollector
* ICanceler
* IFacade

### Layer Manager Popup Menu
Configuration
```xml
    <popup:popup>
        <popup:type>LAYER_MANAGER</popup:type>
        <popup:menuitem>
           :
        </popup:menuitem>
         :
    </popup:popup>
``` 
Groovy Binding
* monitor
* canceler
* facade
* path
* dataStoreReference
* layerReference

Java Injection
* IMessageCollector
* ICanceler
* IFacade
* IDataStoreReference
* ILayerReference