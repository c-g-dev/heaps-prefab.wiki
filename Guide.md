# Prefab System Guide

`.prefab` files are zip archives with the following internal structure:

```
/res
/src
prefab.json
```

## Structure of `prefab.json`

The `prefab.json` file is inspired by nayata's prefab system, with some modifications. Future updates may refine this structure to better align with this project's goals. Below is the typedef for `PrefabConfig`, shown as raw Markdown inside a code block:

```
typedef Field = { 
    name: String, 
    type: String, 
    data: String, 
    original: String, 
    value: String 
};

typedef PrefabConfig = {
    var name: String;
    var type: String; // Path to the class this prefab ultimately compiles to
    @:optional var builderClass: String; // Path to the builder
    @:optional var src: String; // Used for resources (e.g., bitmap source). May be generalized in the future.

    @:optional var children: Array<PrefabConfig>;
    @:optional var parent: String;

    @:optional var link: String;
    @:optional var field: Array<Field>;

    // Transform and display properties
    @:optional var x: Float;
    @:optional var y: Float;
    @:optional var scaleX: Float;
    @:optional var scaleY: Float;
    @:optional var rotation: Float;
    @:optional var blendMode: String;
    @:optional var visible: Bool;
    @:optional var alpha: Float;
    @:optional var width: Float;
    @:optional var height: Float;
    @:optional var smooth: Int;
    @:optional var dx: Float;
    @:optional var dy: Float;
    @:optional var color: Int;
    @:optional var align: Int;
    @:optional var range: Int;
    @:optional var speed: Int;
    @:optional var loop: Int;
    @:optional var text: String;
    @:optional var atlas: String;
    @:optional var font: String;
    @:optional var path: String;
}
```

## How Does the System Work?

### Step 1: Inside `Loader.init()`

1. **File Extraction**: The `/src` and `/res` folders from each `.prefab` are extracted to the OS's `TEMP` folder. You can scope prefabs per project by passing a name to `Loader.init(\"my-project-name\")`. Without a name, it defaults to `TEMP/heaps-prefabs/default`, shared across all projects.
2. **Classpath Update**: The `/src` folder is added to the classpath. Be cautious with package naming in `/src` to avoid conflicts.
3. **Resource Registration**: All contents of `/res` are registered with the Heaps resource system using `LocalRes` from `heaps-local-res`, scoped to the `TEMP` folder.
   - **Note**: Use `LocalRes` to access resources within prefabs, as the standard Heaps resource system won’t find them otherwise after import.
4. **Builder Inclusion**: If `prefab.json` specifies a `builderClass`, it’s forcibly included in compilation via `Compiler.include()`.

### Step 2: Inside the `Prefabs` Build Macro

1. **Prefab Registration**: All `prefab.json` files in the `TEMP` folder are read, and a field is generated in `Prefabs.hx` for each prefab.
2. **Simplified Field Structure**:


```haxe
class Prefabs {
    public static var MyPrefab: () -> path.to.MyPrefabBaseClass = new PrefabBuilder(<temp path>, <config file contents>).createConstructor();
}
```

3. **Actual Implementation**:


```haxe
class Prefabs {
    public static var MyPrefab: () -> path.to.MyPrefabBaseClass = 
        PrefabBuilders
            .getBuilder( // Returns a LazyBuilder that resolves the correct PrefabBuilder dynamically
                path.to.MyPrefabBaseClass, // Class reference for typing
                <temp path>, 
                <config file contents>
            )
            .createConstructor(); // Resolves and calls the appropriate builder’s createConstructor
}
```

## Prefab Builders

You can associate builders with specific types using `PrefabBuilders.assignBuilder()` for autowiring:

```haxe
assignBuilder(h2d.Bitmap, BitmapBuilder);
assignBuilder(h2d.Object, PrefabBuilder);
assignBuilder(h2d.Anim, AnimBuilder);
assignBuilder(h2d.Graphics, GraphicsBuilder);
assignBuilder(h2d.Mask, MaskBuilder);
assignBuilder(h2d.ScaleGrid, ScaleGridBuilder);
assignBuilder(h2d.Text, TextBuilder);
assignBuilder(h2d.Interactive, InteractiveBuilder);
```

Look at these examples to see how prefabs are made. I'd suggest building your own PrefabBuilder for maximum control instead of relying on the system to resolve it for you, because if it downcasts then it might miss out on some features you're expecting and it could be unclear what is happening from the developer perspective. Because there is a lot of macro code, it could be hard to debug, so always try to be as explicit as possible. 

### Builder Resolution Logic
1. If `prefab.json` specifies a `builderClass`, use it.
2. Otherwise, look for an autowired builder matching `prefab.type`.
3. If no match is found, default to `h2d.Object`.

## Examples
Explore the provided examples to understand prefab creation. Explicitly defining builders is the best way to ensure clarity and control in your workflow.