# 프로그래밍 언어 구조론
---
## 람다 내부의 static 변수의 수명과 위치, 그리고 소유권 [#2](https://github.com/nays850/scaling-octo-tribble/issues/2)
	int main() {
		auto a = []() {
			static int svar = 0;
			return svar++;
		};
		cout << a() << '\n';        //0
		cout << a() << '\n';        //1
		auto new_a = a;
		cout << new_a() << '\n';    //2
		cout << a() << '\n';        //3
		auto newnew_a = a;
		cout << newnew_a() << '\n'; //4
		cout << a() << '\n';        //5
		return 0;
	}

람다 내부 static 변수는 서로 공유한다. a와 new_a, newnew_a 모두 동일한 static 변수를 가르킨다.