# [프로그래머스] 120803. 두 수의 차 구하기

- **난이도**: `Lv.0`
- **유형**: 코딩테스트 입문
- **풀이 언어**: `C#`
- **풀이 일자**: 2026-12-29
- **원본 문제 링크**: [프로그래머스에서 문제 보기](https://school.programmers.co.kr/learn/courses/30/lessons/120803?language=csharp)

---

## 제한사항 (요약)

- -50000 ≤ num1 ≤ 50000
- -50000 ≤ num2 ≤ 50000

---

## 내 풀이 (`Solution.cs`)

```csharp
using System;

public class Solution {
    public int solution(int num1, int num2) {
        int answer = 0;
        
        answer = num1 - num2;
        
        return answer;
    }
    

}
```

---

> 저작권 보호를 위해 문제 원문 지문 전체 복제 대신 핵심 정보와 원본 링크, 직접 작성한 C# 풀이 코드 중심으로 기록합니다.
