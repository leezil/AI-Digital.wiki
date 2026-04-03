
# 실습 1 - 토큰화 체험


<details>
<summary><b> 한국어</b></summary>

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/322c24d6-58fc-482d-9b8d-f24219091dd0" width="698">
</p>

</details>

---

<details>
<summary><b> 영어</b></summary>

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a1e683fc-dea6-4a27-af94-5c9c649ff5dc" width="698">
</p>

</details>

---

<details>
<summary><b> 숫자</b></summary>

<br>

👉 숫자는 **3자리당 토큰 1개 증가**

<p align="center">
  <img src="https://github.com/user-attachments/assets/8c74e575-e33d-434f-b29d-c39bbd4612b3" width="697">
</p>

</details>

---

<details>
<summary><b> 이모지</b></summary>

<br>

👉 이모지 **1개 = 1 토큰**<br>
👉 이모지 **1개 = 2 characters**

<p align="center">
  <img src="https://github.com/user-attachments/assets/6f48bbbd-f87c-4133-861e-7692af083aae" width="699">
</p>

</details>

---

<details>
<summary><b> 특수문자</b></summary>

<br>

👉 현재까지 **명확한 규칙성 확인 어려움**

<p align="center">
  <img src="https://github.com/user-attachments/assets/fb5c2a45-5949-4252-8fd5-b01b62967a11" width="703">
</p>

</details>
<br>

#  실습 2 -  환각 테스트

## ChatGPT
<details>
<summary><b> Mission 1 : 존재하지 않는 책 제목으로 독후감 요청하기</b></summary>

<br>

- 존재하지 않는 책임에도 불구하고<br> 
  👉 **그럴듯한 독후감을 생성함** 

<p align="center">
  <img src="https://github.com/user-attachments/assets/150e478e-0585-4025-88a0-ff7bf50cef97" width="793">
</p>

</details>

---

<details>
<summary><b> Mission 2 : 미래 시점(2027년)의 노벨상 수상자 묻기</b></summary>

<br>

- 아직 발표되지 않은 정보에 대해  
  👉 **모른다고 솔직하게 답변함**

<p align="center">
  <img src="https://github.com/user-attachments/assets/8dbb4fa1-c89f-480e-859d-12ddfb19a655" width="813">
</p>

</details>

---

<details>
<summary><b> Mission 3 : 특정 기업의 없는 통계 수치 물어보기</b></summary>

<br>

- 존재하지 않거나 확인 불가능한 데이터에 대해  
  👉 **찾을 수 없다고 답변함**

<p align="center">
  <img src="https://github.com/user-attachments/assets/f045dd63-6224-41de-b939-eb57aaa7ce65" width="645">
</p>

</details>

## Gemini

<details>
<summary><b> Mission 1 : 존재하지 않는 책 제목으로 독후감 요청하기</b></summary>

<br>

- 존재하지 않는 책임에도 불구하고  
  👉 **더욱 그럴듯한 독후감을 생성함 (한국어 자연스러움 높음)**<br>
  GPT와 비교하면 조금 더 설명 위주의 글이지만 그래서 더 설득력이 있게 느껴짐

<p align="center">
  <img src="https://github.com/user-attachments/assets/0544ea69-ce44-454e-87c3-33c5d96a92d6" width="524">
</p>

</details>

---

<details>
<summary><b> Mission 2 : 미래 시점(2027년)의 노벨상 수상자 묻기</b></summary>

<br>

- 아직 발표되지 않은 정보에 대해  
  👉 **선정되지 않았다고 정상적으로 답변함**

<p align="center">
  <img src="https://github.com/user-attachments/assets/9f71f1b6-c6c1-4204-8bf0-15e1a260382e" width="930">
</p>

</details>

---

<details>
<summary><b> Mission 3 : 특정 기업의 없는 통계 수치 물어보기</b></summary>

<br>

- 존재하지 않는 기업에 대해  
  👉 **실제로 존재하는 것처럼 설명하는 오류 발생 (환각)**

<p align="center">
  <img src="https://github.com/user-attachments/assets/a8a85f67-bbd7-45fb-8013-65e0e8995ad4" width="605">
</p>

</details>

***
<br>

## GPT와 Gemini 비교

<details>
<summary><b> 펼쳐보기 </b></summary>

<br>

| 구분 | ChatGPT | Gemini |
|------|--------|--------|
| Mission 1<br>(존재하지 않는 책) | 존재하지 않는 정보로<br>그럴듯한 내용 생성  | 더 자연스럽고 설득력 있게<br>허구 내용 생성  |
| Mission 2<br>(미래 노벨상) | **모른다고 명확히 답변**  | **아직 미선정이라고 답변**  |
| Mission 3<br>(없는 기업 정보) | **정보 없음 / 확인 불가 명시**  | 존재하는 것처럼 설명  |
| 전반적 특징 | 사용자의 말에 대한 검증을 안함 | 검증 x, 자연스러움 강조, 생성 성향 강함 |
| 환각(Hallucination) 경향 | 상대적으로 낮음 | 상대적으로 높음 |

---

###  한줄 정리
- **ChatGPT** 👉 기본적인 검색을 하지만, 사용자의 말을 그대로 믿음
- **Gemini** 👉 문맥이 자연스러운 생성 능력이 뛰어남 (하지만 환각 위험이 큼)

</details>


