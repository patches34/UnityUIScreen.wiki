# How to make the Canvas smart
## The base Canvas
When you make a new UI in a scene Unity will create a Canavs object which will have 4 components on it (Rect Transform, Canvas, Canvas Scaler, Graphic Raycaster). To get the Canvas to resize we are only interested in the Canvas and Canvas Scaler components. Before we do anything let's look at the problem of using the default Canvas Unity gave us. Make a new scene, add an Image(UI/Image), give it any image as its Source Image and resize it so it takes up the whole screen. Now open the Game window and set the aspect to "Free Aspect", pull the window out into its own window and resize the window to a bunch of random sizes. Notice that the image does nothing when we change the window, because by defult the Canvas does not resize anything inside it. If you've made a game and played it fullscreen and your UI does crazy things happy this is why.
## Unity Docs
* [Canvas](https://docs.unity3d.com/Manual/class-Canvas.html)
  * Render mode
* [Canvas scaler](https://docs.unity3d.com/Manual/script-CanvasScaler.html)
  * Reference resolution