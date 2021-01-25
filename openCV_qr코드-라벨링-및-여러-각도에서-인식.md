## ✅QR코드 인식

### 💡이미지 라벨링을 통한 qr코드 사각형 구분하기

- C++ 코드

    ```cpp
    #include <iostream>  
    #include <opencv2/core/mat.hpp>  
    #include <opencv2/imgcodecs.hpp>  
    #include <opencv2/imgproc.hpp>  
    #include <opencv2/highgui.hpp>  

    using namespace cv;
    using namespace std;

    int main() {
        Mat img_gray, img_color, img_binary;

        img_gray = imread("QRImage.png", IMREAD_GRAYSCALE);

        threshold(img_gray, img_binary, 127, 255, THRESH_BINARY);
        cvtColor(img_gray, img_color, COLOR_GRAY2BGR);

        Mat img_labels, stats, centroids;
        int numOfLables = connectedComponentsWithStats(img_binary, img_labels,
            stats, centroids, 8, CV_32S);

        //라벨링된 이미지중 특정 라벨을 컬러로 표현해주기  
        for (int y = 0; y < img_labels.rows; ++y) {

            int* label = img_labels.ptr<int>(y);
            Vec3b* pixel = img_color.ptr<Vec3b>(y);

            for (int x = 0; x < img_labels.cols; ++x) {

                if (label[x] == 3) {
                    pixel[x][2] = 0;
                    pixel[x][1] = 255;
                    pixel[x][0] = 0;
                }
            }
        }

        //라벨링 된 이미지에 각각 직사각형으로 둘러싸기 
        for (int j = 1; j < numOfLables; j++) {
            int area = stats.at<int>(j, CC_STAT_AREA);
            int left = stats.at<int>(j, CC_STAT_LEFT);
            int top = stats.at<int>(j, CC_STAT_TOP);
            int width = stats.at<int>(j, CC_STAT_WIDTH);
            int height = stats.at<int>(j, CC_STAT_HEIGHT);

            rectangle(img_color, Point(left, top), Point(left + width, top + height),
                Scalar(0, 0, 255), 1);

            putText(img_color, to_string(j), Point(left + 20, top + 20),
                FONT_HERSHEY_SIMPLEX, 1, Scalar(255, 0, 0), 2);
        }

        imshow("result", img_color);
        waitKey(0);
    }
    ```

    ![11](https://user-images.githubusercontent.com/50287759/105661568-0fda9c80-5f11-11eb-963a-e13564105054.png)

---

- python 코드

    ```python
    import sys
    import numpy as np
    import cv2
    import matplotlib.pyplot as plt

    img = "resource/QRImage.png" # 파일 위치 저장

    src = cv2.imread(img, cv2.IMREAD_GRAYSCALE)

    resize_img = cv2.resize(src, (500,500)) # 이미지 크기 조절

    if resize_img is None:
        print('Image load failed!')
        sys.exit()

    _, src_bin = cv2.threshold(resize_img, 0, 255, cv2.THRESH_OTSU)

    cnt, labels, stats, centroids = cv2.connectedComponentsWithStats(src_bin)

    dst = cv2.cvtColor(resize_img, cv2.COLOR_GRAY2BGR)

    for i in range(1, cnt): # 각각의 객체 정보에 들어가기 위해 반복문. 범위를 1부터 시작한 이유는 배경을 제외
        (x, y, w, h, area) = stats[i]

        # 노이즈 제거
        if area < 20:
            continue

        cv2.rectangle(dst, (x, y, w, h), (0, 255, 255))

    cv2.imshow('src', resize_img)
    cv2.imshow('src_bin', src_bin)
    cv2.imshow('dst', dst)
    cv2.waitKey()
    cv2.destroyAllWindows()
    ```

    ![22](https://user-images.githubusercontent.com/50287759/105661591-27b22080-5f11-11eb-8b82-5ccfdbe2930e.png)

---

### 💡QRCodeDetector 사용하여 qr코드 검출

```cpp
#include <opencv2/opencv.hpp> 

using namespace std;
using namespace cv;

void decode_qrcode() {

	Mat src = imread("qrcode.png");

	Mat resized_image;
	resize(src, resized_image, Size(400, 400));

	if (resized_image.empty()) {
		cerr << "IMAGE LOAD FAILED!" << endl;
		return;
	}

	QRCodeDetector detector;
	vector<Point> points;
	String info = detector.detectAndDecode(resized_image, points);

	if (!info.empty()) {
		polylines(resized_image, points, true, Scalar(0, 0, 255), 2);
		putText(resized_image, info, Point(10, 40), FONT_HERSHEY_DUPLEX, 0.5,
			Scalar(0, 0, 255));
	}
	string site = "explorer " + info;
	//system(site.c_str());
	imshow("src", resized_image);
	waitKey(0);
	destroyAllWindows();
}

int main(void) {

	decode_qrcode();

	return 0;

}
```

![33](https://user-images.githubusercontent.com/50287759/105661654-4fa18400-5f11-11eb-865f-1590c386bfd1.png)