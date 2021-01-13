When running your chroma code, you can choose several modes:
1. Live camera execution (no audio recorded)
2. Offline video processing
3. Static image processing

To select the mode you must modify the line:
> `#select mode: image video or camera`
> `mode="camera"`

# 1. Live camera execution (no audio recorded)
> `mode="camera"`

![](https://github.com/javierre/ARcontent/blob/master/images/esashow_.jpeg)

With both options: internal or usb-camera:
> `cap = cv2.VideoCapture(0) #0 for internal camera, 1 for external`

In this option a new window will appear with live camera.



# 2. Offline video processing
> `mode="video"`

With the corresponding file:
> `myvideo="esa/example.mp4"`

And output:
> `videonuevo="nuevovideo.mp4"`

The processed video will appear and saved in your disk 



# 3. Static image processing
> `mode="image"`

![](https://github.com/javierre/ARcontent/blob/master/images/chroma_test.png)

With the corresponding file:
> `frame = cv2.imread('esa/chroma_original.png')`

