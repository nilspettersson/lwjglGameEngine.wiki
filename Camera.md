**Camera class**

the camera class is has a location in the world and by moving the camera all objects on the screen will move.

**camera.setPosition()** will set the position of the camera. **camera.getPosition** will get the position. 
### Example of how it should look.
``` java

Camera camera=new Camera(1920, 1080);

while(win.shouldClose()) {
      win.drawInit(new Vector4f(0.5f,0.5f,0.5f,1));

      camera.setPosition(new Vector3f(0,0,0));

      win.clean();
}

```