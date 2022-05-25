## Debugging

This wiki article will describe steps on debugging MediaMod.

### Using a Custom API host

To use a custom API host (instead of `api.mediamod.dev`), set the `mediamod.overrideApiUrl` system property. 

**JVM arguments:**
```
-Dmediamod.overrideApiUrl=http://your-api.url/
```