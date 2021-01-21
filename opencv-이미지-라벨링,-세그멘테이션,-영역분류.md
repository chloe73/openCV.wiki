# 👍이미지 라벨링 - 키보드

```
import numpy as np
import cv2 


src = cv2.imread("C:/Users/ParkSangHoon/Desktop/OpenCV_ img_files/keybord.jpg")

dst = cv2.cvtColor(src,cv2.COLOR_BGR2GRAY)
dst = cv2.GaussianBlur(dst, (9, 9), 0)

#이진화
_, th = cv2.threshold(dst, 0, 255, cv2.THRESH_OTSU + cv2.THRESH_BINARY_INV)

dst = cv2.cvtColor(th,cv2.COLOR_GRAY2BGR)

#stats가 번호가 지정된 객체이다
cnt, labels, stats, centroids = cv2.connectedComponentsWithStats(th)

count = 0
# 배경까지 포함햇기에 1부터 시작해서 배경을 제외한다.
for i in range(1,cnt): 
    (x,y,w,h,area) = stats[i]

    #면적이 200보다 작은 것은 넘긴다.
    if area< 200:
        continue

    count += 1
    cv2.rectangle(src, (x, y, w, h), (0, 255, 0))
    string = str(count)
    cv2.putText(src,string,(x-10,y),cv2.FONT_HERSHEY_PLAIN,1,(0,255,255),1)
    

    

cv2.imshow('src', src)
cv2.imshow('th', th)
cv2.imshow('dst', dst)
cv2.waitKey()
cv2.destroyAllWindows()
```

## 출력 결과

![KakaoTalk_20210121_153604519](https://user-images.githubusercontent.com/60957961/105301527-6ccb0f80-5bfe-11eb-9407-c30b0cefb046.png)
