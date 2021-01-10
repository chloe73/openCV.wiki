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
