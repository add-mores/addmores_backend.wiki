# 🏥 병원 위치 시각화 (Hospital Map)

사용자의 위치 또는 입력한 주소를 기반으로, 인근 병원 위치를 지도에 시각화하고 관련 정보를 제공합니다.

---

## 📌 목차

- [🧭 사용자 GPS 기반 탐색](#gps-based-search)
- [🏠 주소 기반 탐색](#address-based-search)
- [🔁 공통 기능](#common-features)
- [🛠 사용 기술](#tech-stack)

---

## 🧭 사용자 GPS 기반 탐색
<a name="gps-based-search"></a>
- **설명**: 사용자의 브라우저 위치 정보를 받아, 일정 반경(기본 ±100m) 내 병원을 지도에 마커로 표시합니다.
- **입력**: 브라우저 기반 위도 / 경도
- **출력**: 사용자의 위치 중심 반경 내 병원 리스트 + 지도 마커

### 예시 화면
<img src="https://github.com/user-attachments/assets/602988dc-579f-4583-8800-68935807ff61" width="700"/>

---

## 🏠 주소 기반 탐색
<a name="address-based-search"></a>
- **설명**: 사용자가 직접 입력한 주소를 기준으로 해당 위치 중심의 병원을 탐색합니다.
- **주소 처리 방식**: 카카오 주소 → 위도/경도 변환 API 사용
- **입력**: 도로명 주소 (예: 서울시 강남구 테헤란로 123)
- **출력**: 주소 중심 반경 내 병원 리스트 + 지도 마커

### 예시 화면
<img src="https://github.com/user-attachments/assets/93722461-81a4-4e8a-a417-8c5c2e237b0f" width="700"/>

## 🔁 공통 기능
<a name="common-features"></a>
- 반경 내 병원 필터링 (0.1km ~ 5km)
- 병원 마커 클릭 시 상세 정보 출력
- 버튼 클릭시 각각의 지도 APP 위/경도로 검색
- 병원 정렬 기준: 거리순

### 예시 화면
<img src="https://github.com/user-attachments/assets/c99d089a-c84e-4c01-86c3-8a643d3e97cf" width="700"/>

## 🛠 사용 기술
<a name="tech-stack"></a>
| 항목        | 기술                           |
|-------------|--------------------------------|
| 프레임워크   | Streamlit                      |
| 지도 API    | Kakao Maps REST API            |
| 좌표 변환   | Kakao Local API (주소 → 좌표) |
| 데이터       | 병원 위치 데이터 (CSV, lat/lon 포함) |
| 기타 라이브러리 | geopy, pandas, folium, streamlit-folium |

## 📎 관련 기능

- [🔍 증상 기반 질병 예측](https://github.com/add-mores/backend/wiki/Symptom-Predictor)
- [💊 의약품 추천](https://github.com/add-mores/backend/wiki/Medicine-Recommender)