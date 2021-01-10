# 💡Segmentation

## Watershed 알고리즘 (워터쉐드)

### ⭐개념⭐

1. 이미지를 그레이스케일로 변환하면 픽셀의 값(0~255)은 높고 낮음을 구분할수 있다.
2. 이것을 지형의 높낮이로 가정하고 높은 부분을 봉우리 , 낮은 부분을 계곡이라고 표현한다.
3. 그곳에 물을 붓는다고 생각하면 물이 섞이는 부분이 생길것이다.
4. 그 부분에 경계선을 만들어 서로 섞이지 않게 해준다.
5. **그 경계선을 이미지의 구분지점으로 파악하여 이미지 분할을 한다.**

![Untitled](https://user-images.githubusercontent.com/76721795/104118790-e6493f00-536e-11eb-9bdd-bab54b5fa5f0.png)


# 영상 분할(Image Segmentation)

- 디지털 영상을 여러개의 영역으로 분할하는 과정으로 Object classification에 활용된다.

![Untitled](https://user-images.githubusercontent.com/76721795/104118802-01b44a00-536f-11eb-8d4c-f1d994d67d15.png)


## Thresholding

- 영상을 분할하는 방법에는 Thresholding이 있는데 이를 수행하기 위해서는 다음과 같은 두가지 가정을 한다.
1. 분할하고 싶은 물체와 배경의 밝기값은 다르다.
2. 배경 영역 내에서와 물체 영역 내에서의 밝기값의 차이가 별로 없다.

![주석 2021-01-10 181015](https://user-images.githubusercontent.com/76721795/104118831-1f81af00-536f-11eb-9330-122504205ddb.jpg)


# 💡Labeling

- 이진화 한 이미지에서 형체를 알아보기 위해 같은 픽셀 값들끼리 그룹화하여 번호를 매긴 것을 레이블링이라고 한다.
- 레이블링은 크게 4방향과 8방향으로 나누어진다.
- 4방향은 한 픽셀을 중심으로 좌우상하로 인접한 픽셀을 그룹화하고, 8방향은 좌우상하에 대각선4방향과 인접한 픽셀을 그룹화한다.

![Untitled](https://user-images.githubusercontent.com/76721795/104118861-4809a900-536f-11eb-92a8-c81e8cc75694.png)
![Untitled2](https://user-images.githubusercontent.com/76721795/104118865-4a6c0300-536f-11eb-80fd-916974a44019.png)

# C++
# 💡Image Segmentation

### ✅Basic method

1. 임의로 하나의 threshold T를 정한다.

2. T를 이용해 하나의 영상을 두개의 영역으로 분할한다.

3. 각각의 영역에 해당하는 픽셀의 평균 m1, m2를 구한다.

4. m1, m2의 평균으로 새로운 threshold T를 구한다. T = 0.5X(m1+m2)

5. 첫번째와 두번째 threshold T의 값이 유사하다면 종료하고, 그렇지 않으면 2~4단계를 반복한다.

```cpp
#include <opencv2/opencv.hpp> 
#include <opencv2/core.hpp> 
#include <opencv2/videoio.hpp> 
#include <opencv2/highgui.hpp> 
#include <stdio.h> 
#include <iostream> 
using namespace cv; 
using namespace std;

int main() 
{ 
	Mat image, thresh; 
	int thresh_T, low_cnt, high_cnt, low_sum, high_sum, i, j, th; 
	thresh_T = 200; // 초기 threshold 값 
	th = 10; // 초기 threshold와 나중 threshold의 값의 차이의 기준 
	low_cnt = high_cnt = low_sum = high_sum = 0; 
	image = imread("111.jpg", 0); 
	cout << "threshold value:" << thresh_T << endl; 
	while(1) { 
		for(j = 0; j < image.rows ; j++) { 
			for(i = 0; i < image.cols; i ++) { 
				if(image.at<uchar>(j, i) < thresh_T) { 
					low_sum += image.at<uchar>(j, i); 
					low_cnt++; 
				} else {
					high_sum += image.at<uchar>(j, i); 
					high_cnt++; 
				} 
			} 
		} if(abs(thresh_T - (low_sum / low_cnt + high_sum / high_cnt) / 2.0f) < th) 
		{ 
			break; 
		} else { 
			thresh_T = (low_sum / low_cnt + high_sum / high_cnt) / 2.0f; 
			cout << "threshold value:" << thresh_T << endl; 
			low_cnt = high_cnt = low_sum = high_sum = 0; 
		} 
	} 

	threshold(image, thresh, thresh_T , 255, THRESH_BINARY); 
	imshow("Input image", image); 
	imshow("thresholding", thresh); 
	waitKey(0); 

}
```

## 📁[출력결과]
![Untitled1](https://user-images.githubusercontent.com/76721795/104119039-57d5bd00-5370-11eb-809b-18f4b2e5145a.png)
![Untitled2](https://user-images.githubusercontent.com/76721795/104119041-599f8080-5370-11eb-899b-0a9e1e3f2996.png)

## ✅Otsu's method

```cpp
//Otsu's method
#include <opencv2/opencv.hpp> 
#include <opencv2/core.hpp> 
#include <opencv2/videoio.hpp> 
#include <opencv2/highgui.hpp> 
#include <stdio.h> 
#include <iostream> 

using namespace cv; 
using namespace std; 

int main() { 

	Mat image, result; 
	image = imread ("111.jpg", 0); 

	threshold(image, result, 0, 255, THRESH_BINARY | THRESH_OTSU); // 0과 255는 minimum & maximum 

	imshow("Input image", image); 
	imshow("result", result); 

	waitKey(0); 

}
```

## 📁[출력결과]
![Untitled](https://user-images.githubusercontent.com/76721795/104119084-9ec3b280-5370-11eb-9db6-416d00bf1f28.png)

## ✅Local (adaptive) thresholding

```cpp
//Local (adaptive) thresholding
#include <opencv2/opencv.hpp> 
#include <opencv2/core.hpp> 
#include <opencv2/videoio.hpp> 
#include <opencv2/highgui.hpp> 
#include <stdio.h> 
#include <iostream> 

using namespace cv; 
using namespace std; 

int main() { 

	Mat image, binary, adaptive_binary; 
	image = imread("111.jpg", 0); 

	threshold(image, binary, 150, 255, THRESH_BINARY); 
	adaptiveThreshold(image, adaptive_binary, 255, ADAPTIVE_THRESH_MEAN_C, THRESH_BINARY, 85, 15); // 85 : 85X85, 15 : C 

	imshow("Input image", image); 
	imshow("binary", binary); 
	imshow("adaptive binary", adaptive_binary); 

	waitKey(0); 

}
```

## 📁[출력결과]
![Untitled4](https://user-images.githubusercontent.com/76721795/104119117-d6caf580-5370-11eb-9650-d8363d4253d7.png)
💡Labeling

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

    img_gray = imread("111.jpg", IMREAD_GRAYSCALE);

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

## 📁[출력결과]
![Untitled5](https://user-images.githubusercontent.com/76721795/104119119-d7fc2280-5370-11eb-9fd9-adac4b14bce7.png)
