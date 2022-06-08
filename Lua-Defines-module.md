# Defines module
Predefined values for use in other functions


## Render Events
Defines for referencing a specific rendering layer/event for hooking with `script.on_render_event(`

You access these with `Defines.RenderEvents.NAME_OF_EVENT_HERE` in your code.
They are only used for the `on_render_event` method.

For example, doing some rendering before & after the background layer:
```lua
script.on_render_event(Defines.RenderEvents.LAYER_BACKGROUND, before_function, after_function)
```

`Defines.RenderEvents` table:
"N/A" indicates this is a planned render event that has not been added yet, if you need it you can ask for it in an issue (enhancement) and it can be worked towards. Other unplanned events can also be asked for.
| Available Since | Name | Description |
| :--- | --- | --- |
| N/A | ~~LANGUAGE_CHOOSER~~ | ~~On rendering the language chooser menu at the start of a fresh install~~ |
| 1.2.0 | MAIN_MENU | On rendering the main menu |
| 1.2.0 | GUI_CONTAINER | On rendering the main game, this is a wrapper around the entire game UI |
| 1.2.0 | LAYER_BACKGROUND | The space background layer |
| 1.2.0 | LAYER_FOREGROUND | The space foreground layer, includes the planet/solar flare/ion storm/nebula but not asteroids |
| 1.2.0 | LAYER_ASTEROIDS | The space asteroids layer, in front of the the space foreground |
| 1.2.0 | LAYER_PLAYER | The player ship, you can render things on top the player ship by using the after method of the callbacks |
| N/A | ~~LAYER_ENEMY~~ | ~~The enemy ship~~ |
| N/A | ~~PROJECTILE~~ | ~~Projectile rendering, not a layer but per each individual projectile~~ |
| N/A | ~~SHIELDS_BASE~~ | ~~Shield base rendering (not sure if player & enemy yet)~~ |
| N/A | ~~SHIP_FLOOR~~ | ~~Ship floor rendering~~ |
| N/A | ~~SHIP_EXPLOSION~~ | ~~Probably affects both player & enemy, I think this is when the ship is destroyed~~ |        
| 1.2.0 | LAYER_FRONT | In front of player ship, where asteroids above the ship are rendered but you can draw whatever you want |
| N/A | ~~PAUSE~~ | ~~Pause menu rendering, might be useful for also stopping some other renders~~ |
| N/A | ~~CHOICE~~ | ~~ConfirmWindow/ChoiceBox, when a choice window is on screen~~ |
| 1.2.0 | MOUSE_CONTROL | Rendering at the highest layer above everything else where the mouse cursor is finally drawn |

## Internal Events