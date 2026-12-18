<div align="center">

# 안녕하세요, 김승연입니다 👋

**사용자가 주문하고, 결제하고, 리뷰를 남기기까지의 흐름을 만드는 백엔드 개발자를 준비하고 있습니다.**

Java · Spring Boot로 "잘못된 주문이 생기지 않는 쇼핑몰"을 고민하며 만들었습니다.

[![Email](https://img.shields.io/badge/Email-tmddus053@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:tmddus053@naver.com)
[![SafePet](https://img.shields.io/badge/Project-SafePet-2ea44f?style=flat-square&logo=github)](https://github.com/kim-seung-yeon-0/SafePet)

</div>

---

## 🐾 Featured Project · SafePet

> 반려동물 용품 쇼핑몰 · 4인 팀 프로젝트 · **주문 · 결제 · 리뷰 담당**

Java Spring Boot 기반의 펫 쇼핑몰입니다. 저는 상품을 고른 뒤 **주문 → 결제 → 배송 상태 → 리뷰**로 이어지는 흐름을 맡았습니다.

### 🙋 제가 구현한 기능

| 영역 | 구현 내용 |
| --- | --- |
| 🛒 **주문** | 주문서 작성, 주문 생성, 주문 내역·상세 조회, 주문 취소(사유 입력) |
| 💳 **결제** | 카드·네이버페이·토스페이 모의 결제, **카카오페이 테스트 결제 연동**(결제 준비 → 승인 → 취소/환불) |
| 🚚 **배송 상태** | 주문 접수 → 상품 준비 중 → 배송 중 → 배송 완료 단계 관리 |
| ⭐ **리뷰** | 사진 리뷰 작성·수정·삭제, 별점 평균, 별점 분포, 정렬(최신·별점순·사진 리뷰) + 페이징 |
| 🛠 **관리자** | 주문 목록·상태별 조회·주문번호 검색, 배송 상태 변경, 관리자 취소, 리뷰 관리, 대시보드(오늘 주문·총 매출·배송 대기) |

### 💡 개발하면서 고민한 부분

**1. 마지막 재고를 두 명이 동시에 주문하면?**
- 문제: 재고가 1개 남은 상품을 동시에 주문하면 둘 다 성공해서 재고가 -1이 될 수 있었습니다.
- 해결: 주문할 때 상품 데이터에 **잠금(비관적 락)** 을 걸어, 한 사람의 주문이 끝날 때까지 다른 주문이 기다리게 했습니다.
- 결과: 마지막 재고는 한 명만 주문에 성공하고, 나머지는 "재고 부족" 안내를 받습니다.

**2. 배송 중인 주문이 취소되면 안 되니까**
- 주문 상태가 정해진 순서(접수 → 준비 → 배송 → 완료)로만 바뀌도록 막았습니다.
- 회원은 "주문 접수" 상태에서만, 관리자는 배송 시작 전까지만 취소할 수 있습니다.
- 취소하면 줄어든 **재고를 다시 돌려놓도록** 처리했습니다.

**3. 리뷰는 진짜 산 사람만**
- 본인이 주문했고 **배송 완료된 상품**에만 리뷰를 쓸 수 있게 했습니다.
- 같은 상품에 리뷰를 두 번 쓰지 못하게 막았습니다.
- 리뷰 사진은 5MB 이하만 받고, 파일 이름을 무작위 이름(UUID)으로 바꿔 저장했습니다.

👉 [SafePet 저장소에서 코드 보기](https://github.com/kim-seung-yeon-0/SafePet)

---

## 🧰 Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-59666C?style=flat-square&logo=spring&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 📫 Contact

- Email: [tmddus053@naver.com](mailto:tmddus053@naver.com)
- GitHub: [kim-seung-yeon-0](https://github.com/kim-seung-yeon-0)
