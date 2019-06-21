When running the code in your terminal or in a Python IDLE by typing: `python chroma_esa.py`, the script will start streaming the selected camera (0 for internal camera, 1 for usb-camera). You can connect any usb-camera, in my case I use a Logitech c270: 

<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/images/logitech.jpg" alt="Logitech c270" width="80%" ></p>


For the chroma effect, I use a 10€ piece of green fabric, [like this from Amazon](https://www.amazon.es/Andoer%C2%AE-Pantalla-Estudio-Fotograf%C3%ADa-soporte/dp/B00VLW1VE0/ref=sr_1_9?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=chroma&qid=1560967682&refinements=p_85%3A831314031&rnid=831276031&rps=1&s=gateway&sr=8-9), but in fact you can use any green piece of fabric, t-shirt, umbrella...

The script is supposed to remove the green color from the image. When running, you can press +/- buttons to modify the green threshold to remove. Be careful, because even a yellow color may be removed with certain threshold...

<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/images/chroma_screenshot_19.06.2019.png" alt="Chroma" width="80%" ></p>


<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/images/chroma_screenshot_19.06.2019b.png" alt="Chroma" width="80%" ></p>


<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/images/chroma_screenshot_19.06.2019c.png" alt="Chroma" width="80%" ></p>

<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/images/chroma_screenshot_19.06.2019d.png" alt="Chroma" width="80%" ></p>

<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/images/chroma_screenshot_19.06.2019e.png" alt="Chroma" width="80%" ></p>

<br><br>
**A too high threshold will remove all colors from original image:**

<br><br>
<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/images/chroma_screenshot_19.06.2019f.png" alt="Chroma" width="80%" ></p>


<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/images/chroma_screenshot_19.06.2019g.png" alt="Chroma" width="80%" ></p>


In this modified code, you can select different background images by pressing numbers from 0 to 9, but you can also use letters or move around the images in the folder by easily modifying the code.

You can also edit the code and use `cap = cv2.VideoCapture('video.mp4')` to offline process a video and modify the background.

For the moment the code needs background images at least with the same size as the camera (in this case 1280x960 or bigger).

The code and some background images are available [in this link.](../../ARcontent/tree/master/chroma)

<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent/master/chroma/esa/chroma_original.png" alt="Chroma Original" width="80%" ></p>


<p align="center"><img align="center" src="https://raw.githubusercontent.com/javierre/ARcontent//master/chroma/esa/chroma_mars.png" alt="Chroma Mars" width="80%" ></p>