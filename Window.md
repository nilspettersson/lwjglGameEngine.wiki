**Window Class**

when creating a window you need to set the width and height. if you want to use fullscreen you need to put in the width and height of your monitor.

a while loop is needed to keep the window open. it is necessary to use **window.shouldClose();**, **window.drawInit();** and **window.swapBuffers();**.
### Example of how it should look.

``` java
public class main2 {

	public static void main(String[] args) {
		Window win=new Window(1920/2, 1080/2, false);
		Camera camera=new Camera(1920, 1080);
		
		Entity rect=new Rect(new Vector3f(0, 0, 0), 100, 100, new Vector4f(1,1,1,1));
		Lights light=new Lights(win);
		light.addLight(0, 0, 2f);
		light.setZ(1f);
		
		while(win.shouldClose()) {
			win.drawInit(new Vector4f(0.5f,0.5f,0.5f,1));
			light.getShadows().shadowFromGeometry(rect);
			
			light.render(camera);
			
			rect.render(camera);
			
			if(win.getInput().isDown(GLFW_KEY_A)) {
				rect.move(-0.1f, 0);
			}
			if(win.getInput().isDown(GLFW_KEY_D)) {
				rect.move(0.1f, 0);
			}
			if(win.getInput().isDown(GLFW_KEY_W)) {
				rect.move(0, 0.1f);
			}
			if(win.getInput().isDown(GLFW_KEY_S)) {
				rect.move(0, -0.1f);
			}
			
			light.getShadows().clearShadows();
			win.swapBuffers();
		}
		
	}

}
```


