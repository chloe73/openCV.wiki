## 히스토그램(Histogram)
`히스토그램`이란 **도수 분포표** 중 하나로 데이터의 분포를 몇 개의 구간으로 나누고 **각 구간에 속하는 데이터를 시각적으로 표현한 막대그래프**입니다.

이미지에서 사용하는 히스토그램은 `X 축을 픽셀의 값`으로 사용하고 `Y 축을 해당 픽셀의 개수`로 표현합니다.

이미지의 픽셀값을 히스토그램으로 표현하면 이미지의 특성을 쉽게 확인할 수 있습니다.

히스토그램은 다음과 같은 세 가지의 중요한 요소를 갖고 있습니다.

1. `빈도 수(BINS)`: 히스토그램 그래프의 X 축 간격
2. `차원 수(DIMS)`: 히스토그램을 분석할 이미지의 차원
3. `범위(RANGE)`: 히스토그램 그래프의 X 축 범위

`빈도 수`는 **히스토그램의 X 축 간격**입니다. 픽셀값의 범위는 0~255로 총 256개의 범위를 갖고 있으며, 빈도 수의 값이 8이라면 0 ~ 7, 8 ~ 15, …, 248 ~ 255의 범위로 총 32개의 막대가 생성됩니다.

`차원 수`는 이미지에서 분석하고자 하는 색상 차원을 의미합니다. 그레이스케일은 **단일 채널**이므로 `하나의 차원`에 대해 분석할 수 있고 색상 이미지는 **다중 채널**이므로 `세 개 이상`의 차원에 대해 분석할 수 있습니다.

`범위`는 이미지에서 측정하려는 **픽셀값의 범위**로서, 특정 픽셀값 영역에 대해서만 분석하게 하는 데 사용됩니다.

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
     
<img src="https://user-images.githubusercontent.com/50287759/103622356-f5e51400-4f79-11eb-8f25-7e6effff5795.png" width="450px" height="300px" title="결과" alt="RubberDuck"></img><br/>

## 히스토그램 평탄화 
```python
# ========== 히스토그램 균일화(평활화) : Histogram Equalization ===========
import cv2
import numpy as np
from matplotlib import pyplot as plt

imgFile = "resource/111.jpg" # 파일 위치 저장
img = cv2.imread(imgFile, 0)

hist, bins = np.histogram(img.ravel(), 256,[0,256]) # 히스토그램 구하기
cdf = hist.cumsum()  # numpy 배열을 1차원으로 하고 더한 값을 누적하여 배열 생성

cdf_m = np.ma.masked_equal(cdf, 0)  # cdf에서 값이 0인 부분을 mask하여 제외 처리

cdf_m = (cdf_m - cdf_m.min()) * 255 / (cdf_m.max() - cdf_m.min())  # 여기가 균일화 방정식

cdf = np.ma.filled(cdf_m, 0).astype('uint8')  # mask로 제외했던 0값을 복원

img2 = cdf[img]

cv2.imshow('Equalization', img2)

cv2.waitKey(0)

cv2.destroyAllWindows()
```

[참고자료1](http://www.gisdeveloper.co.kr/?p=6634)