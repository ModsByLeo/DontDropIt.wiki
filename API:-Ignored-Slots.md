### What?
Starting from version 2.0.0, Don't Drop It! has an API to add slots which should be unaffected by the "drop delay" system.
### How?
1. Add Don't Drop It! to your project.
2. Create an implementation class for the API:
```java
public class DontDropItSupport implements DontDropItApi {
    @Override
    public Set<Class<? extends Slot>> getIgnoredDropDelaySlots() {
        return Collections.singleton(YourGhostSlot.class);
    }
}
```
3. Add your implementation class as an `doontdropit` entrypoint in your `fabric.mod.json`:
```json
"entrypoints": {
  "dontdropit": [
    "com.examplemod.compat.DontDropItSupport"
  ]
}
```
### Why?
This is intended for slots which repurpose the dropping action for something else (for example: ghost slots, which can repurpose the drop action for clearing the slot).  
This is also used for Creative slots, so if you have an infinite slot you might want to add it to the set as well.