<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8822B8,100:C774E8&height=200&section=header&text=%ED%9A%A8%EB%8B%B4%20(%E5%AD%9D%EB%8B%B4)&fontSize=48&fontColor=ffffff&desc=%ED%95%A8%EA%BB%98%ED%95%98%EB%8A%94%20%EA%B1%B4%EA%B0%95%ED%95%9C%20%EC%82%B6%20%C2%B7%20%EB%B6%80%EB%AA%A8%EC%99%80%20%EC%9E%90%EB%85%80%EC%9D%98%20%EA%B1%B4%EA%B0%95%20%EC%9D%BC%EC%A0%95%20%EA%B3%B5%EC%9C%A0&descSize=17&descAlignY=72" width="100%"/>

**멋쟁이사자처럼 12기 중앙해커톤 · 4팀 SCare(에스케어)의 서비스 효담**

<br/>

<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white"/>
<img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white"/>

</div>

<br/>

## 📌 프로젝트 개요

| 항목 | 내용 |
| :-- | :-- |
| **기간** | 2024.07.18 ~ 2024.08.06 |
| **소속** | 멋쟁이사자처럼 대학 12기 (덕성여대) · 중앙해커톤 4팀 **SCare** |
| **팀 구성** | 6명 (기획·디자인 1, 프론트엔드 3, 백엔드 2) |
| **내 역할** | **프론트엔드** · 기록, 알림, 체크리스트 화면(Django 템플릿·CSS) |
| **원본 레포** | 통합 [2024-HACKATHON-SCARE/FE_BE](https://github.com/2024-HACKATHON-SCARE/FE_BE) (이 레포는 포크) · 초기 프론트 [SCare_FE](https://github.com/2024-HACKATHON-SCARE/SCare_FE) · 초기 백엔드 [SCare_BE](https://github.com/2024-HACKATHON-SCARE/SCare_BE) |

<br/>

## 💡 서비스 소개

> 사랑하는 부모님과 더 오랜 시간 함께하고 싶다는 바람에서 시작했어요.

멀리 떨어져 살아도 부모님이 약은 드셨는지, 병원 예약은 잘 되었는지 함께 챙길 수 있도록 만든 서비스예요. **부모와 자녀 계정을 연동**해서 진료·입원·처방 같은 건강 일정을 함께 관리해요. 바쁜 자녀도, 새로운 루틴이 낯선 부모님도 쉽게 쓸 수 있게 하는 것이 목표였어요.

<br/>

## ✨ 주요 기능

| 기능 | 설명 |
| :-- | :-- |
| 👨‍👩‍👧 **가족 계정 연동** | 부모·자녀 역할로 가입하고, 연동 요청을 수락·거절해 서로의 일정을 공유 |
| 📅 **건강 캘린더** | 월·일별 진료·입원·처방 일정 추가·수정·삭제, 관련 단어 검색 |
| ✅ **체크리스트** | 할 일(복약 등) 만들기, 완료 체크, 알람 설정 |
| 🔔 **알림** | 체크리스트 알림 목록, 가족 목소리 알람(기획) |
| 📝 **기록** | 제목·내용·사진으로 건강 기록을 남기고 목록·상세·수정 |
| 👤 **마이페이지** | 내 정보 수정, 연동한 가족 확인 |

<br/>

## 🙋‍♀️ 내가 맡은 부분

> 팀 레포 커밋: 통합 레포 15개(2024.08.04 ~ 08.06), 초기 프론트 레포 2개(2024.08.01)

**1. 기록 (`record`)**
- 기록 목록·작성·상세·수정 화면 템플릿과 스타일 (`document_*.css`)

**2. 알림 (`checklist/notifications`)**
- 체크리스트 알림 목록 화면과 스타일 (`notification.css`)

**3. 체크리스트 (`checklist`)**
- 체크리스트 생성·상세·수정 화면 (`mk_checklist.css`, `checklist_update.css`)

**4. 화면 통합 마무리**
- 최종 제출 직전 기록·체크리스트 화면의 레이아웃·스크롤(overflow)·CSS 충돌 정리

<br/>

## 🖥️ 화면 구성

| 구분 | 화면 |
| :-- | :-- |
| 시작 | 첫 화면 · 로그인 · 회원가입(부모/자녀 선택) |
| 홈 | 월간 캘린더 · 일별 일정 · 일정 추가·수정 · 관련 단어 검색 |
| 체크리스트 | 목록 · 생성 · 상세 · 수정 · **알림** |
| 기록 | **목록 · 작성 · 상세 · 수정** |
| 마이페이지 | 내 정보 · 정보 수정 · 가족 연동 · 알람 설정 |

<!-- 실제 화면 캡처는 docs/screenshots/ 폴더에 추가 예정 -->

<br/>

## 🛠️ 기술 스택

| 분야 | 사용 기술 |
| :-- | :-- |
| **Frontend** | HTML, CSS, JavaScript (Django 템플릿) |
| **Backend** | Python, Django 4.2, SQLite |
| **기획·디자인** | Figma |

<br/>

## 👥 팀원

| 이진 | 정서영 | **박민주** | 박서현 | 김나영 | 이가은 |
| :--: | :--: | :--: | :--: | :--: | :--: |
| 기획·디자인 | Frontend | **Frontend** | Frontend | Backend | Backend |
| | [@mzxxzysy](https://github.com/mzxxzysy) | [@mingging27](https://github.com/mingging27) | [@urapp13ofmyeye](https://github.com/urapp13ofmyeye) | [@bea816](https://github.com/bea816) | [@egaeuni](https://github.com/egaeuni) |

<br/>

## ▶️ 실행 방법

```bash
cd scare_prj
python -m venv myvenv
source myvenv/bin/activate        # Windows: myvenv\Scripts\activate
pip install django pillow
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```
