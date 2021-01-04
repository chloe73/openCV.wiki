## openCV_히스토그램 실습     
```python
import cv2
from matplotlib import pyplot as plt

imgFile = "resource/img.jpg" # 파일 위치 저장
img = cv2.imread(imgFile,0)

plt.hist(img.ravel(), 256, [0,256]);
plt.show()
```

[참고자료1](http://www.gisdeveloper.co.kr/?p=6634)