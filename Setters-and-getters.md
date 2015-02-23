Very often when writing java programs, you find yourself writing set- and get-methods for every property in each class. This can be very tiresome, even if most IDE:s has built in support for generating them. When constructing a model in CodeGen, you can easily generate set:ers and get:ers in the following way:

```java
File f = new File("org/example/codegen/Game.java")
    .add(new Class("Game").public_()
        .add(new Field("width", Default.INT_PRIMITIVE))
        .add(new Field("height", Default.INT_PRIMITIVE))
        .add(new Field("entities", Default.list(
            new Type("org.example.codegen.Entity")
        )).final_())
        .call(new SetGetAdd())
    ).call(new AutoImports())
;
```

The code above will be generated into the following:
```java
package org.example.codegen;

import java.util.List;

public class Game {
    private int width;
    private int height;
    private final List<Entity> entities;
    
    /**
     * Sets the width of this Game.
     * @param width the new value.
     * @return a reference to this object.
     */
    public Game setWidth(int width) {
        this.width = width;
        return this;
    }
    
    /**
     * Gets the width of this Game.
     * @return the width.
     */
    public int getWidth() {
        return this.width;
    }
    
    /**
     * Sets the height of this Game.
     * @param height the new value.
     * @return a reference to this object.
     */
    public Game setHeight(int height) {
        this.height = height;
        return this;
    }
    
    /**
     * Gets the height of this Game.
     * @return the height.
     */
    public int getHeight() {
        return this.height;
    }
    
    /**
     * Adds the specified entity to this Game.
     * @param entity the new value.
     * @return a reference to this object.
     */
    public Game add(Entity entity) {
        this.entities.add(entity);
        return this;
    }
    
    /**
     * Gets the entities of this Game.
     * @return the entities.
     */
    public List<Entity> getEntities() {
        return this.entities;
    }
}
```

Note that the width and height properties are made private by default since to specified that you wanted to generate getters for them. CodeGen also recognize "entities" as a collection and creates a adder rather than a setter for it.