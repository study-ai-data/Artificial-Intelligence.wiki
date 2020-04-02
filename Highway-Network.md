# Highway Network
### Highway Network
* 2015년에 처음 소개된 기법
* DNN(Deep neural network)을 보다 잘 학습시키기 위해 제안됨
* Gating function을 이용해서 input신호를 변환(transform)시키거나, 통과시키거나(bypass)해서<br>네트워크가 더욱 깊어질 수 있도록 하는 기법
* LSTM에 영감을 받았다고 함
<br>

### Highway Network Architecture
구조를 설명하기 앞서 plain network 구조로 간단히 용어를 짚어넘어가보자.
#### 1. Plain Network
* L번째 레이어인 L개의 레이어로 구성된 plain network가 있다고 가정하자.
* ```y = H(x, WH)```<br>x는 input이고, WH는 weight일 때 H는 transform function 후 activation function을 거쳐 y라는 output을 도출한다.<br>
  이때 i번째 unit은 ```yi = Hi(x)```라고 표기한다.
<br>

#### 2. Highway Network 
![image](https://user-images.githubusercontent.com/38516906/78223442-d2300180-7501-11ea-9a1f-3a27c21668ff.png)

* T: Transform Gate
* C: Carry Gate (C = 1-T)
* 그래서 위에 적은 것처럼 y = Wx + b라는 기본값으로 식을 정리하면 다음과 같은 결과가 나온다:<br>
![image](https://user-images.githubusercontent.com/38516906/78225684-939c4600-7505-11ea-8c9a-7c8be3e6e7ea.png)
  * **T가 0일 때, input이 output으로 바로 전송된다.(x와 y값이 같다는 의미)**(Highway Network라고 불리는 이유)
  * T가 1일 때, non-linear activated transformed input을 output으로 사용할 수 있다.



### Reference
* [Review: Highway Networks - Gating Function To HIghway(Image Classification)](https://towardsdatascience.com/review-highway-networks-gating-function-to-highway-image-classification-5a33833797b5)