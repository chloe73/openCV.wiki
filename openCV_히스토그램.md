## openCV_히스토그램 실습     
```python
import cv2
from matplotlib import pyplot as plt

imgFile = "resource/img.jpg" # 파일 위치 저장
img = cv2.imread(imgFile,0)

plt.hist(img.ravel(), 256, [0,256]);
plt.show()
```
[결과]   
<img src="https://user-images.githubusercontent.com/50287759/103622356-f5e51400-4f79-11eb-8f25-7e6effff5795.png" width="450px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>

[참고자료1](http://www.gisdeveloper.co.kr/?p=6634)