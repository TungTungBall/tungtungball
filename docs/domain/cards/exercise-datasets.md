# 운동 데이터 근거 카드

2026-12-08 구현 기록을 대조한 카드다. 원본 영상·사용자 얼굴·비밀값은 첨부하지 않는다.

| 자료 | 확인된 내용 | 적용·한계 |
| --- | --- | --- |
| [Liverpool UL-RED](https://datacat.liverpool.ac.uk/2729/) | CC BY 4.0, 코어·어깨·가슴 관련 5명·30개 모션 캡처·80회 복귀 | 좌표 판정 검사. 4명 조정·1명 holdout. MediaPipe 영상 검출률 아님 |
| [Pexels 정면 목 운동](https://www.pexels.com/video/a-woman-sitting-on-the-floor-doing-head-and-neck-exercises-4053224/) 등 3개 | 실제 RGB에서 Lite 모델 좌표 추출, 양성 2회·비지원 동작 0회 | 양성 한 명, 모두 조정에 사용. 독립 양성 holdout 없음 |
| [MM-Fit](https://mmfit.github.io/) | 11/30 조사에서 라벨 21개 CSV 집계 | 데이터 후보 조사이며 제품 판정 통과를 뜻하지 않음 |

[사실] 데이터의 반복 동작을 검사했다. [가정] 실제 사용자 정면 카메라에도 같은 기준이 충분할지는 추가 확인이 필요하다. 정면 공개 데이터가 존재하면 실서비스 정확도를 보장한다는 가정은 채택하지 않는다.

출처·가공·좌표 형식·라이선스·재생성 명령은 [실행 저장소 데이터 README](https://github.com/TungTungBall/tungtungball-dev/blob/main/healthmith-frontend/datasets/pose/README.md), 구현 결과는 [부위별 운동 기록](https://github.com/TungTungBall/tungtungball-dev/blob/main/docs/body-part-exercises.md)을 따른다.
