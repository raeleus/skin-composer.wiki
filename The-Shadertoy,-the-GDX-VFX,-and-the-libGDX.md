480x480 demo
```java
public class DesktopLauncher {
    public static void main(String[] arg) {
        Lwjgl3ApplicationConfiguration config = new Lwjgl3ApplicationConfiguration();
        config.setWindowedMode(480, 480);
        config.setBackBufferConfig(8, 8, 8, 8, 16, 0, 5);
        new Lwjgl3Application(new Core(), config);
    }
}
```

Magnificent black screen
```java
package com.ray3k.demonstration;

import com.badlogic.gdx.ApplicationAdapter;
import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.graphics.GL20;

public class Core extends ApplicationAdapter {
    @Override
    public void create () {
        
    }
    
    @Override
    public void render () {
        Gdx.gl.glClearColor(0, 0, 0, 1);
        Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);
    }
    
    @Override
    public void resize(int width, int height) {
    
    }
    
    @Override
    public void dispose () {
        
    }
}
```
![image](https://user-images.githubusercontent.com/12948924/105901532-5cd27780-5fd2-11eb-94fa-de9781afbb79.png)

Jungle scene  
![jungle](https://user-images.githubusercontent.com/12948924/105901973-dff3cd80-5fd2-11eb-8826-009d8bf04bc5.png)
```java
...
Texture jungleTexture;
SpriteBatch batch;

@Override
public void create () {
    jungleTexture = new Texture("jungle.png");
    batch = new SpriteBatch();
}

@Override
public void render () {
    Gdx.gl.glClearColor(0, 0, 0, 1);
    Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);
    
    batch.begin();
    batch.draw(jungleTexture, 0, 0);
    batch.end();
}
...
```
![image](https://user-images.githubusercontent.com/12948924/105902741-e767a680-5fd3-11eb-8acf-a1a0f1ffd7cb.png)

character
```java
```

shadertoy
```java
```

convert to GDX shader
```java
```

GDX-VFX
```java
```