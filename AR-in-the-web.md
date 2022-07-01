# AR in the web
For a side project I got asked to have a look at AR in a website. I thought that this was pretty hard to do. Actually it isn’t. It’s very simple. In this article I will show you and tell a bit more about AR in the web.

## What is AR?
AR stands for Augmented Reality. And this stands for a technology that superimposes a computer generated image on a user’s view of the real world, thus providing a composite view. AR is mostly used on a phone, you can also use it on your tablet. As the explanation said it will take a generated image and show you it in the real world. AR does this by using your camera, via the camera of your phone or tablet it will place an image or animation of a object in the view of your camera. This will make it seem as if that object is actually really there. 

**Learn even more about AR in this article:** https://www.interaction-design.org/literature/topics/augmented-reality


## How to use AR in your website?
Well, how can we use this technology in our projects? Well our friends from Apple helped us with this. Apple created a specific file source called USDZ. This file source is for AR files. They also created a tool called “reality converter”, with this tool you can transform 3D objects (OBJ, GLTF, FBX) to an UDSZ object. Very cool how Apple focuses on this subject and also offers so much information. If you done all of this you can very simply implement your USDZ file in your HTML code. Let me show you.

If you know use this code in your HTML and click the link on your phone or tablet, a new screen will appear. There you can play around with the object in AR. As you can see this code is just a simple anchor tag, with a img tag as fallback. You only need to add the rel=“ar” to your anchor tag. To be honest, this of course the basics, but a good start to do something cool on your website.

```
<a href="https://developer.apple.com/augmented-reality/quick-look/models/drummertoy/toy_drummer.usdz" rel="ar" target="_blank"><img     src="https://developer.apple.com/augmented-reality/quick-look/models/drummertoy/drummertoy.jpg" srcset="https://developer.apple.com/augmented-reality/quick-look/models/drummertoy/drummertoy_2x.jpg" alt="" /></a>
```
<img src="https://github.com/DaanKetelaars/weekly-nerd-2122/blob/master/ezgif.com-gif-maker.gif" alt="live code example"/>

Have a look at Apple’s developer page about AR, here you find way more information: https://developer.apple.com/augmented-reality/
Apple is really working hard on AR, VR and 3D in the web. 

Here are 2 videos from the WWDC 2021, where they explain some features about 3D.
<br/>
https://developer.apple.com/videos/play/wwdc2021/10077/<br/>
https://developer.apple.com/videos/play/wwdc2021/10076
<br/>
Also some best practices when creating experiences in AR for Apple devices.
<br/>
https://developer.apple.com/videos/play/wwdc2022/10131/
