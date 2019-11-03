**Window Class**

The Window class is used to create a window! in it you can add entities, lights and use mouse and key input.

when creating a window you need to set the width and height. if you want to use fullscreen you need to put in the width and height of your monitor.

a while loop is needed to keep the window open. it is necessary to use **window.shouldClose();**, **window.drawInit();** and **window.clean();**. u will always be able to close the window with **F12**
### Example of how it should look.

``` java
import static org.lwjgl.glfw.GLFW.*; //this will import most of the things the library needs from LWJGL.

public class main {

	public static void main(String[] args) {
		Window window=new Window(1920/2, 1080/2, false);
		
		while(window.shouldClose()) {
			window.drawInit(new Vector4f(0.5f,0.5f,0.5f,1));
			// here you render stuff
			window.clean();
		}

	}

}
```


