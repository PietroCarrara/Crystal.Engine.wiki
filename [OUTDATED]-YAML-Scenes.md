# YAML Scenes

CrystalEngine stores its scenes using the YAML format. It is a very powerful tool that you must know in order to use the engine. In this page, we will go through the process of creating a very basic one:
![](https://i.imgur.com/Xmo0zdg.png)

The most basic scene we can have is this:

```yaml
name: main
```

This yields the classic CornFlowerBlue empty scene.

Let's enhance the scene with some resources: Suppose you have a sprite named "Sprites/mg.png" and you want to use it in the scene. You can add a reference to it via the `resources` property:
```yaml
name: main

resources:
  MonoGameLogo: "Sprites/mg"
```
The resource is now accessbile through `scene.Resource<Texture2D>("MonoGameLogo")`

Okay, we can now use this resource in our scene. The next step is to add a entity to hold this sprite:
```yaml
name: main

resources:
  MonoGameLogo: "Sprites/mg"

entities:
  - logo:
    - Crystal.ECS.Components.Position
    - Crystal.ECS.Components.Graphical.Sprite:
      - Crystal.Engine.Resource:
        - "MonoGameLogo"

```

Yes, I know, its a bit verbose, but we will later see a trick to deal with this. For now, let's focus on the `logo` entity. An entity is just a list of components, and that is what we are doing: Instantiating objects that implement `IComponent` and attaching them to `logo`.

If you look at the `Crystal.ECS.Components.Position` class, you'll see that there is a constructor in the form `Position(Vector2? pos = null)`. This means it is possible to instantiate a position without any parameters, and that's what we are doing right here.

Now, the same is not true for `Crystal.ECS.Components.Graphical.Sprite` class. It's constructor is in the form `Sprite(Texture2D texture, Vector2? origin = null)`. That means we have to provide _at least_ a Texture2D (which the type of our MonoGameLogo resource). We can reference our content using a `Resource` object, which takes as parameter the identifier of the resource (in this case, "MonoGameLogo").

Okay, seems kinda nice, but there is a dangerous catch here: if you've used YAML before, you probably know that `"Hello"` and `Hello` are equivalent: they both represent YAML for the string _Hello_. But **this is not true when listing entity components**. Since we are creating objects, we needed a way to tell the difference between a class name and just a regular string. For this reason, **inside the components**, a unquoted string is a new object instance, and a quoted string (single or double) represents a regular string. (This is why "MonoGameLogo" is quoted)

Okay, now that you know about the catch in the components, let's talk about something good: anchors. YAML has a way of letting us write less through the use of block references. This means we can create a reference named `Position` and point it to `Crystal.ECS.Components.Position`, and now we can just add a position to our entity:
```yaml
name: main

# This is not used by the engine
# It is just a convenience so we don't have to type long names all the time
aliases:
  - Types:
    - &Resource Crystal.Engine.Resource

  - Components:
    - &Position Crystal.ECS.Components.Position
    - &Sprite Crystal.ECS.Components.Graphical.Sprite

resources:
  MonoGameLogo: "Sprites/mg"

entities:
  - logo:
    - *Position
    - *Sprite :
      - *Resource :
        - "MonoGameLogo"

```

The names and organization is completely arbitraty and up to you to decide any patterns, so use what fits you.

Okay, if you've been running this code, you must be wondering why you're still getting the empty scene. That is because we haven't added any **Renderers** to the scene. Renderers are pretty similar to a system, except that instead of updating the game state, they render the game state. So let's add the `Crystal.ECS.Systems.Graphical.CameraSpriteRenderer`, that draws entities that have both a `Position` and a `Sprite` attached (which `logo` has!):
```yaml
name: main

# This is not used by the engine
# It is just a convenience so we don't have to type long names all the time
aliases:
  - Types:
    - &Resource Crystal.Engine.Resource

  - Components:
    - &Position Crystal.ECS.Components.Position
    - &Sprite Crystal.ECS.Components.Graphical.Sprite

  - Renderers:
    - &CameraSpriteRenderer Crystal.ECS.Systems.Graphical.CameraSpriteRenderer

resources:
  MonoGameLogo: "Sprites/mg"

renderers:
  - *CameraSpriteRenderer

entities:
  - logo:
    - *Position
    - *Sprite :
      - *Resource :
        - "MonoGameLogo"
```

Wait, we are still getting nothing drawn to the screen!

That is because we are lacking a camera: a entity that has both a `Camera` and a `Position` component. Let's add it to the scene:
```yaml
name: main

# This is not used by the engine
# It is just a convenience so we don't have to type long names all the time
aliases:
  - Types:
    - &Resource Crystal.Engine.Resource

  - Components:
    - &Position Crystal.ECS.Components.Position
    - &Sprite Crystal.ECS.Components.Graphical.Sprite
    - &Camera Crystal.ECS.Components.Graphical.Camera
  
  - Renderers:
    - &CameraSpriteRenderer Crystal.ECS.Systems.Graphical.CameraSpriteRenderer

resources:
  MonoGameLogo: "Sprites/mg"

renderers:
  - *CameraSpriteRenderer

entities:
  - logo:
    - *Position
    - *Sprite :
      - *Resource :
        - "MonoGameLogo"

  # Camera to render scene. We also don't need
  # to name our entities, although it doesn't hurt to.
  -
    - *Position
    - *Camera
```

Aha! now we are getting something:

![](https://i.imgur.com/VoiEOkB.png)

It's almost what we wanted, right? The problem is the sprite origin defaults to the center, but we actually want it to be on the top left for this particular case. So we add a parameter to the sprite object:
```yaml
name: main

# This is not used by the engine
# It is just a convenience so we don't have to type long names all the time
aliases:
  - Types:
    - &Resource Crystal.Engine.Resource
    - &Vector2 Microsoft.Xna.Framework.Vector2

  - Components:
    - &Position Crystal.ECS.Components.Position
    - &Sprite Crystal.ECS.Components.Graphical.Sprite
    - &Camera Crystal.ECS.Components.Graphical.Camera
  
  - Renderers:
    - &CameraSpriteRenderer Crystal.ECS.Systems.Graphical.CameraSpriteRenderer

resources:
  MonoGameLogo: "Sprites/mg"

renderers:
  - *CameraSpriteRenderer

entities:
  - logo:
    - *Position
    - *Sprite :
      - *Resource :
        - "MonoGameLogo"
      - *Vector2 :
        - 0
        - 0

  # Camera to render scene. We also don't need
  # to name our entities, although it doesn't hurt to.
  -
    - *Position
    - *Camera
```

And _Bam_! There we go! Now, it is not a impressive thing to look at, but it shows the kind of power YAML can give us. Now, as some kind of homework, you could implement a system to move the logo (or the camera) arround (tip: we didn't cover it here, but you should probably use the `systems` attribute).