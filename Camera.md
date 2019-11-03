**Camera class**

the camera class is has a location in the world and by moving the camera all objects on the screen will move.

``` java

Camera camera=new Camera(1920, 1080);

while(win.shouldClose()) {
      win.drawInit(new Vector4f(0.5f,0.5f,0.5f,1));

      win.clean();
}

```