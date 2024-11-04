# class

class 클래스 이름:
    def __init__(self, 인수, ...):        # 생성자
        ...
    def 메서드 이름 1(self, 인수, ...):    # 메서드 1
        ...
    def 메서드 이름 2(self, 인수, ...):    # 메서드 2
        ...

파이썬의 class에서는 인수를 따로 정의할 필요 없이 사용할 수 있다.



# numpy

numpy를 불러오기
    import numpy as np

배열 이름 = np.array([1, 2, 3, ...])

배열끼리는 +, -, *, / 등의 연산으로 변경 가능



# 논리 게이트

NAND : AND의 반대, 입력값이 모두 TRUE일 경우에만 FALSE를 출력
XOR : 한쪽이 TRUE일 때만 TRUE를 출력

XOR 게이트 구현 (AND, NAND, OR 게이트)

![image](https://github.com/user-attachments/assets/81b25642-adaa-4c78-b0e2-3ba1b5200dda)

NAND는 1과 1이 입력될 때만 0을 출력하고, OR은 0과 0이 출력될 때만 0을 출력한다.
이를 활용해 AND게이트에 입력하면 XOR게이트와 같은 결과가 출력된다.

