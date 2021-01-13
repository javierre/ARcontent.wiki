The code has some auto-diagnosis alerts, in case of error you must verify:

# 0. Correct camera/video:

Remember that internal camera is referenced as 0 and external camera as 1 (must be plugged):
> `cap = cv2.VideoCapture(0)`


# 1. Libraries are installed:

After executing the code it says that a library is missing.

In your terminal execute:

> `pip install numpy opencv-python moviepy`

![](https://github.com/javierre/ARcontent/blob/master/images/Screenshot%202021-01-04%20at%2012.49.58.png)


# 2. Background images are wrong:

The selected background images have wrong resolution. The code will tell us the resolution of our camera/video and the background images must have the same resolution or bigger.

![](https://github.com/javierre/ARcontent/blob/master/images/Screenshot%202021-01-02%20at%2014.22.06.png)



# 3. Background images not found:

The selected background images are not found. Please check the code and the path.

![](https://github.com/javierre/ARcontent/blob/master/images/Screenshot%202021-01-02%20at%2014.17.22.png)