# 태양광발전현황 사이니지 프로토타입

태양광 발전 현황을 보여 주는 디지털 사이니지 화면 4개(1920×1080)의 최종 시안 웹 프로토타입입니다.
메인 화면에서 화면 1~4 버튼을 누르면 각 화면이 창 크기에 맞춰 열립니다.

## 최종 화면 (개발 전달 대상)

| 화면 | 코드 위치 | Figma 프레임 |
|---|---|---|
| 화면 1 · 발전 현황 + 센서 (밝은 버전) | `#theme-1` | [Thema-01 · 밝은 버전](https://www.figma.com/design/NU91BiOUy8IZJBDmbId9px/?node-id=107-387) |
| 화면 2 · 학교 소개 + 발전 현황 (밝은 버전) | `#theme-2` | [Thema-02 · 밝은 버전](https://www.figma.com/design/NU91BiOUy8IZJBDmbId9px/?node-id=107-415) |
| 화면 1 (6개) · 설비용량 제목 표기 + 지표 6개 | `#theme-1-6` | [시안 6개](https://www.figma.com/design/NU91BiOUy8IZJBDmbId9px/?node-id=139-398) |
| 화면 1 (4개) · 설비용량 제목 표기 + 지표 4개 | `#theme-1-4` | [시안 4개](https://www.figma.com/design/NU91BiOUy8IZJBDmbId9px/?node-id=138-1041) |
| 화면 2 (6개) · 설비용량 제목 표기 + 지표 6개 | `#theme-2-6` | [시안 6개](https://www.figma.com/design/NU91BiOUy8IZJBDmbId9px/?node-id=139-449) |
| 화면 2 (4개) · 설비용량 제목 표기 + 지표 4개 | `#theme-2-4` | [시안 4개](https://www.figma.com/design/NU91BiOUy8IZJBDmbId9px/?node-id=138-1070) |
| 화면 3 · 발전 원리 + 나무 심는 효과 | `#theme-3` | [Thema-03](https://www.figma.com/design/NU91BiOUy8IZJBDmbId9px/?node-id=47-240) |
| 화면 4 · 3D 클레이 대시보드 (초등) | `#theme-4` | [제안안 D](https://www.figma.com/design/NU91BiOUy8IZJBDmbId9px/?node-id=71-562) |

Figma 파일에서는 **「최종 시안 · 개발 전달」** 페이지의 `00 최종 시안 · 개발 전달` 섹션에 네 화면이 모여 있습니다.
같은 페이지의 `02 UI 컴포넌트`, `03 아이콘`, `04 이미지`, `05 화면 4 전용 이미지 · 컴포넌트`가 개발에 쓰는 리소스입니다.
채택되지 않은 시안(어두운 버전 원본, 제안안 E·F, 참고 이미지)은 **「이전 시안 · 보관 (개발 미사용)」** 페이지에 있으니 개발에는 쓰지 않습니다.

## 구성
- `index.html` — 메인 화면 + 화면 1~4 + 화면 1·2의 지표 6개/4개 (HTML/CSS/JS 한 파일)
- `img/` — 배경, 캐릭터, 일러스트 이미지 (모두 화면 1~4에서 사용)
- `img/icon/` — 아이콘 SVG

## 화면 1 · 2 지표 6개 / 4개
설치 용량은 바뀌지 않는 값이라 지표에서 빼고 제목 옆에 `(설비용량 00.0kW)`로 표시합니다.
학교 설정에 따라 지표를 6개 또는 4개로 골라 표시합니다.

- 6개: 현재발전량 · 금일발전량 · 월간발전량 · 누적발전량 · CO₂ 저감량 · 나무심는 효과
- 4개: 현재발전량 · 금일발전량 · 월간발전량 · 누적발전량
- 나무심는 효과는 최대 5자리(99,999 그루)까지 표시합니다.

`index.html`에서는 지표 영역의 `data-keys` 속성으로 어떤 지표를 어떤 순서로 보여 줄지 정합니다.

## 데이터
화면의 값(학교명, 발전량, 센서 값, 문의 번호 등)은 `index.html` 아래쪽 `data` 객체에서 채웁니다.
실제 연동 시 이 값만 API 응답으로 바꾸면 됩니다.

## 바로가기
- `#theme-1` ~ `#theme-4`, `#theme-1-6`, `#theme-1-4`, `#theme-2-6`, `#theme-2-4` 를 주소 끝에 붙이면 해당 화면이 바로 열립니다.
