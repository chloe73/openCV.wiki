### ✅이미지 변환[python]

- **이미지 변환 - Translation (상하, 좌우 이동)**
# Transition

우선 Transition 이라 하면 이미지를 이동시키는 것입니다. 사진의 이동은 상하(y축), 좌우(x축)로 움직이는 것을 고려하지 앞,뒤(z축)은 고려를 하지 않습니다.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d9f3ec94-a375-4fcf-8808-f77b05fd1389/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d9f3ec94-a375-4fcf-8808-f77b05fd1389/Untitled.png)

이것을 행렬(Matrix)로 표현하면 위와 같습니다. x축, y축 이동 값을 행렬로 표현해서 cv2.warpAffine 함수를 호출해야 합니다. 아래와 같이...

```python
image = cv2.imread('images/beach.png')
# X 방향으로 25, Y 방향으로 50 이동할때
M = np.float32([[1, 0, 25], [0, 1, 50]])
shifted = cv2.warpAffine(image, M, (image.shape[1], image.shape[0]))
cv2.imshow("Shifted Down and Right", shifted)
```

그런데 warpAffine 이 무슨 말인지도 모르겠고, 늘 Matrix 를 정의 해야 하기 때문에 복잡합니다. 그래서 OpenCV 대가인 Dr. Adrian Rosebrock 는 imutils 패키지를 추천합니다.  (설치는 pip install imutils）

imutils 패키지를 사용하면 다음과 같이 변경이 됩니다.

```python
# computer vision study : 이미지 변환 - Translation (상하, 좌우 이동)
import cv2
import imutils

image = cv2.imread('resource/111.jpg')
# X 방향으로 25, Y 방향으로 50 이동할때
shifted = imutils.translate(image, 25, 50)   # translate는 이해하기 쉬운 용어

cv2.imshow("Shifted Down and Right", shifted)
cv2.waitKey()
cv2.destroyAllWindows()
```

translate 라는 이해하기 쉬운 함수 이름을 쓰기 때문에 명확해 지는 것 같습니다.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d98ced9a-b8fc-4412-9650-9c0d52591d37/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d98ced9a-b8fc-4412-9650-9c0d52591d37/Untitled.png)
- **이미지 변환 - Rotation**
- **이미지 변환 - Scaling : Linear Interpolation(선형 보간법)**
- **이미지 변환 - Flipping(이미지 뒤집기)**
- **이미지 뒤틀기(어핀 변환, 원근 변환)**