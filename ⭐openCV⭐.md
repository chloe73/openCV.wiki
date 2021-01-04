## 2020-12-29 회의내용✔️
1. 깃 사용법 & 깃 세팅 
2.openCV 라이브러리 언어(C++) => 추가적으로 파이썬 언어 선택

## 2020-12-30 회의내용✔️
1. 깃 실습 완료(add, commit, push,pull, 새로운 브랜치 생성, checkout)
2. openCV 다운로드 & c++로 이미지 띄우기 완료
3. main branch에 push 완료

## 2020-12-31 회의내용✔️
1. 이미지 전처리와 관련된 알고리즘 레퍼런스 자료 찾아보기
2. 이미지 전처리 알고리즘 사용해서 간단한 실습해보기
3. 앞으로 화/목 저녁 7시에 정규 회의 진행 예정(부족하면 추가적으로 더 진행할 예정)

### [실습현황]
* 이미지 불러오기
```python
imgFile = "resource/img.jpg" # 파일 위치 저장

img = cv2.imread(imgFile, cv2.IMREAD_GRAYSCALE) #필요한 파일을 읽어옵니다.
```
* 이미지 사이즈 조절
* 흑백 이미지 로드
* 이미지 블러 처리
![pyyyy](https://user-images.githubusercontent.com/50287759/103459401-86d9a680-4d52-11eb-94a8-80b7006fbb3b.png)