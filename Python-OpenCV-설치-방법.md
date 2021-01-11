# Pycharm에 OpenCV 설치하기
[참고 링크](https://hello-bryan.tistory.com/124)

![1](https://user-images.githubusercontent.com/60957961/104195673-47a00980-5466-11eb-94a4-f7b3c65820ec.PNG)

[파이참 공식 홈페이지](https://www.jetbrains.com/pycharm/)에서 파이참을 설치한다.
Develop tools > Pycharm > Download


![2](https://user-images.githubusercontent.com/60957961/104195776-62727e00-5466-11eb-8ebb-2ab83443d1de.PNG)

파이참 터미널 창에서

`python -m pip install opencv-python`

입력을 하면 쉽고 빠르게 opencv를 파이썬으로 다운받아 사용할 수 있다.

### 이미지 테스트 코드
![3](https://user-images.githubusercontent.com/60957961/104197674-a9617300-5468-11eb-9d1b-80c736168b67.png)

```
import numpy as np
import cv2

 def showImage():
   imgfile = '본인이 만든 파일명/사진명.확장자'
   img = cv2.imread(imgfile, cv2.IMREAD_COLOR)

   cv2.imshow('사진명', img)
   cv2.waitkey(0)
   cv2.destroyALLWindows()

 showImage()
```

