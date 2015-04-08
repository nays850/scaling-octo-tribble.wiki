# 프로그래밍 언어 구조론
---
## 람다 내부의 static 변수의 수명과 위치, 그리고 소유권 [#2](https://github.com/nays850/scaling-octo-tribble/issues/2)
    int main() {
	auto a = []() {
		static int svar = 0;
		return svar++;
	};
	cout << a() << '\n';
	cout << a() << '\n';
	auto new_a = a;
	cout << new_a() << '\n';
	cout << a() << '\n';
	auto newnew_a = a;
	cout << newnew_a() << '\n';
	cout << a() << '\n';
	return 0;
    }