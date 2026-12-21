# Game · AI R&D Developer

한양대학교 ERICA 컴퓨터학과 3학년 정광민입니다.
언리얼 엔진 5와 로컬 LLM으로 VR에서 대화하고 상호작용하는 NPC와 3D 에셋 파이프라인을 만듭니다.

- **Email**: trailer@hanyang.ac.kr
- **Blog**: [Tistory](https://jukanmi.tistory.com/)
- **PS**:

[![Solved.ac Profile](http://mazassumnida.wtf/api/v2/generate_badge?boj=trailer)](https://solved.ac/trailer/)

---

## Tech Stack

**Game Engine & VR**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=C%2B%2B&logoColor=white)
![Unreal Engine 5.8](https://img.shields.io/badge/Unreal%20Engine%205.8-0E1128?style=flat-square&logo=unrealengine&logoColor=white)
![OpenXR](https://img.shields.io/badge/OpenXR-2C2C2C?style=flat-square)
![Meta Quest 3S](https://img.shields.io/badge/Meta%20Quest%203S-0467DF?style=flat-square&logo=meta&logoColor=white)

**AI · LLM · 3D**

![libllama](https://img.shields.io/badge/libllama-111827?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Unsloth QLoRA](https://img.shields.io/badge/Unsloth%20QLoRA-FF6F00?style=flat-square)
![GGUF](https://img.shields.io/badge/GGUF-4B5563?style=flat-square)

**Backend & Infra**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic v2](https://img.shields.io/badge/Pydantic%20v2-E92063?style=flat-square&logo=pydantic&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Featured Projects

### 1. UE5 VR LLM NPC (`UE5-MCP-VR-Orchestrator`)
> 2026.01 ~ 진행 중 | 개인 프로젝트 · 미래설계 장학 | [🔗 GitHub](https://github.com/jukanmi/UE5-MCP-VR-Orchestrator)

언리얼 엔진 5.8에서 로컬 AI로 플레이어와 대화하고 상황을 판단해 움직이는 VR NPC를 만들고 있습니다.

- **C++ 로컬 추론 전환**: Python 서버와 클라우드 API 의존을 없애고 `libllama` 기반 C++ 추론 워커로 갈아탔습니다. 판정 취소 후 재응답 지연을 251ms에서 203ms로 약20% 줄였습니다.
- **행동 판단 3단계 분리**: 피격 같은 즉각 반응은 규칙표로 바로 처리하고, 일반 행동은 규칙 후보와 확률 추론으로 골라 실행합니다.
- **스토리와 자유 대화 분리**: 큰 줄기는 작가 데이터로 고정해 AI가 스토리를 망치지 않게 막고, 자유로운 행동 선언은 주사위 판정으로 결과를 냅니다.
- **소형 모델 최적화**: 4bit QLoRA 파인튜닝으로 정답 행동 재현율을 3/8에서 8/8로 끌어올렸습니다. 필드 적과 주민은 LLM을 쓰지 않도록 나눠 VR 90Hz 프레임을 확보했습니다.

**대표 시연 — 말 걸기 ("hi?"에 응답 후 길드 안내 선택)**

https://github.com/user-attachments/assets/500db621-5eaf-4284-965d-f52b5b5c5cc7

---

### 2. VR 손 물리 상호작용 · 사진 기반 3D 에셋 파이프라인
> 2026.09 ~ 2026.12 | 컴퓨터공학연구실심화실습 2 (홍규연 교수님 연구실)

VR에서 물건을 잡을 때 생기는 어색한 물리 반응을 고치고, 사진 한 장으로 움직이는 VR 소품을 만드는 파이프라인을 연구했습니다.

- **자연스러운 VR 손 물리**: 손 드라이브를 하나로 통합해 떨림을 0.026cm에서 0.007cm로 줄였습니다. 재질별 마찰과 회전 토크를 따로 계산해 물체가 벽을 뚫거나 끝에서 축 처지는 문제를 잡았습니다.
- **정교한 파지와 오브젝트 연동**: 아이템별 손가락 자세를 저장해 겹침 없이 쥐고, 방아쇠 같은 부품은 손 이동에 맞춰 움직이게 구현했습니다. 문·궤짝·성문 윈치 상호작용과 3점 전신 자세 추정도 함께 붙였습니다.
- **사진 → VR 가동 에셋 변환**: 사진 한 장에서 배경 제거, 3D 메시 생성, 파트 분할, 조인트 변환을 거쳐 언리얼 VR 소품으로 뽑아내는 반자동 흐름을 만들었습니다.
- **충돌체·분할 정확도 개선**: 언리얼 내장 분해 방식으로 바꿔 방아쇠울 구멍 막힘 13건을 모두 없애고 처리 속도를 178배(평균 0.29초) 높였습니다. 분할기 오류도 고쳐 정확도를 1.8%에서 88.3%로 올렸습니다.

**대표 시연 — 글록을 쥐고 오크와 전투**

https://github.com/user-attachments/assets/5fc64414-352a-43ad-8f61-661b92fd41ef

<details>
<summary><b>추가 VR 상호작용 시연 영상 3편 펼쳐보기</b></summary>

<br>

**상자에서 꺼낸 빵을 NPC에게 손으로 건네기**

https://github.com/user-attachments/assets/127eb406-2ccb-4a08-ae62-1204a9cc366b

**윈치를 돌려 성문 열기**

https://github.com/user-attachments/assets/16e3cf59-86e4-4f91-818b-edc6ed7ed7a8

**문 열기**

https://github.com/user-attachments/assets/100e2700-605d-4803-91a3-8f52869c18ee

</details>

---

### 3. StatLog
> 2026.03 ~ 2026.06 | 6인 팀 (팀장 · AI 엔지니어) · SW창업캡스톤디자인 2 | [🔗 GitHub](https://github.com/jukanmi/Statlog)

공부 기록을 자유롭게 적으면 AI가 분석해 캐릭터 스탯과 퀴즈로 바꿔 주는 게임형 자기개발 앱입니다.

- 팀장으로서 6인 팀 운영과 최종 발표를 맡았습니다.
- Ollama 기반 학습 로그 분석과 퀴즈 생성·해설, 퀴즈를 통과해야 스탯을 얻는 구조를 구현했습니다.
- FastAPI 백엔드 DB 정규화, 비동기 충돌 방지, 카카오 로그인과 GCP 서버 연동을 맡았습니다.

<details>
<summary><b>StatLog 시연 영상 펼쳐보기</b></summary>

<br>

https://github.com/user-attachments/assets/791e91e0-5075-4a73-aaee-96de7f97f401

</details>

---

## Project Summary

| 프로젝트 | 역할 | 핵심 기술 | 링크 | 기간 |
| :-- | :-- | :-- | :-- | :-- |
| **UE5 VR LLM NPC** | 개인 개발 | UE 5.8, C++, libllama, StateTree, EQS, QLoRA | [🔗 GitHub](https://github.com/jukanmi/UE5-MCP-VR-Orchestrator) | 2026.01 ~ |
| **VR 손 물리 · 3D 에셋 파이프라인** | 연구실 실습 | OpenXR, Control Rig, SmartObjects, PartCrafter, GeoSAM2, GAMMA | 영상 포함 | 2026.09 ~ 2026.1
