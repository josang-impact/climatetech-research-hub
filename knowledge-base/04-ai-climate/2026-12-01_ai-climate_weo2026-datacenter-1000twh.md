# IEA WEO 2026: 데이터센터 전력 2030년 1,000TWh — "이전으로 돌아갈 신뢰할 만한 경로는 없다"

_리서치 기준일: 2026-12-01 · AI × Climate_

## 핵심 요약
- **IEA World Energy Outlook 2026(11월 19일 발간)의 중심 숫자는 1,000TWh입니다.** 현행정책 시나리오(STEPS)에서 데이터센터 전력 소비가 2030년까지 두 배로 늘어 1,000TWh에 도달합니다.
- **2025년 데이터센터 전력 수요는 17% 증가**했습니다. 같은 해 전 세계 전력 수요 증가율은 3%였습니다.
- **100개 미만의 대형 AI 프로젝트가 합산 50GW를 요구**합니다. 영국 전체 최대 전력수요와 맞먹는 규모입니다. 일부 주요 시장에서는 계획된 데이터센터가 모두 지어질 경우 현재 최대 전력수요를 초과합니다.
- 계통 측 요구가 더 큽니다. **향후 10년간 신규 송전선 최소 2,500만 km, 기존 선로 1,500만 km 교체·보강**이 필요합니다.
- 2030년까지 데이터센터에 **$4조**가 투입됩니다(2025년 투자액 $5,650억). 동시에 **데이터센터 탄소배출은 2030년까지 70% 증가**합니다. 가스·석탄 발전이 단기 공백을 메우기 때문입니다.
- 구리·변압기·케이블 공급이 이미 빡빡합니다. IEA는 데이터센터 수요가 일부 시장의 전기설비 공급망 압박을 심화시키고 있다고 지적했습니다.

## AI 기상·기후 모델 동향 (9~11월)
| 모델 | 주체 | 내용 |
|---|---|---|
| **WeatherNext 3** | Google DeepMind × Google Research (2026.09.03) | 시간 단위·5km 해상도 전지구 예측, 매시간 초기화. 강수 정확도 최대 50% 개선, 지상 기온은 WeatherNext 2 대비 30% 개선. 24시간 이내 예보에서 ECMWF ENS 대비 기온 정확도 최대 40% 우위. Brightband 제3자 검증. Google 검색·지도, BigQuery·Earth Engine에 탑재 |
| **UniCast** | 중산대학교 × 선전기상혁신연구원 (2026.11.27) | 오픈 파운데이션 모델. 시간 단위 강수 경보와 수일 단위 상층 예보를 **하나의 아키텍처로 통합**한 반자기회귀(semi-autoregressive) 구조 |
| **Forecast-in-a-Box** | ECMWF × 노르웨이기상청 × 말라위 기후변화기상청 (2026.11.19) | 데스크톱급 장비에서 AI 기상예측을 돌리는 휴대형 시스템 파일럿. **예측 역량의 지리적 분산** |
| 태풍 강도 예측 | 국제 연구팀 (2026.11.26) | 딥러닝 + 물리 기반 환경 예측변수 결합으로 북서태평양 태풍 강도 예보 개선 |

## 구조적 읽기
1. **IEA의 표현이 바뀌었습니다.** "이전 상태로 돌아갈 신뢰할 만한 경로는 없다(No credible pathway to return to the way it was before)". 데이터센터 전력 수요를 일시적 붐이 아니라 구조적 체제 변화로 규정한 것입니다.
2. **병목이 발전에서 계통·설비로 완전히 이동했습니다.** 2,500만 km 신규 송전선, 구리·변압기 공급난. 9월 리포트에서 짚은 "병목은 기술이 아니라 제도와 공급망"이 IEA 공식 전망으로 확인됐습니다.
3. **배출 증가가 명시됐습니다.** 데이터센터 탄소배출 +70%(2030년). "AI가 기후 해법"이라는 서사가 적어도 2030년까지는 산술적으로 성립하지 않습니다. 청정 베이스로드 조달 속도가 AI 증설 속도를 따라가지 못합니다.
4. **AI 기상 모델은 이미 운영 단계입니다.** WeatherNext 3가 Google 검색·지도에 들어갔다는 사실이 핵심입니다. 연구 벤치마크 경쟁이 아니라 소비자·기업 제품의 기본값이 되었습니다. UniCast와 Forecast-in-a-Box는 **역량이 오픈소스화·경량화되는 방향**을 보여줍니다.

## 한국 관점
- **전력망 혁신방안이 K-GX 패키지에 들어간 이유가 IEA 숫자로 설명됩니다.** 한국도 수도권 데이터센터 집중과 계통 접속 대기 문제를 동일하게 겪고 있습니다. 송전·변전 설비와 변압기 공급망은 국내 중전기 산업(효성중공업·HD현대일렉트릭 등)에는 수요 측 호재입니다.
- **AI 기상 모델의 경량화는 국내 스타트업에 기회입니다.** Forecast-in-a-Box처럼 모델을 돌리는 비용이 떨어지면, 경쟁 지점은 모델 자체가 아니라 **지역 특화 데이터와 다운스트림 응용**(재생에너지 발전량 예측, 재해 대응, 농업)으로 옮겨갑니다. 스카이포라·날리지포레스트 등이 서 있는 자리입니다.
- 기상청·국립기후과학원과 민간 모델의 접점 설계가 향후 1~2년의 정책 과제가 됩니다.

## 출처
- IEA, World Energy Outlook 2026 (2026-11-19) — https://www.iea.org/reports/world-energy-outlook-2026
- Energy Connects, "IEA Sees Data Center Boom Pushing Power Grids to the Limit" (2026-11) — https://www.energyconnects.com/news/utilities/2026/november/iea-sees-data-center-boom-pushing-power-grids-to-the-limit/
- TechRadar, "'No credible pathway to return to the way it was before': IEA warns AI's $32 trillion data center boom could overwhelm power grids" — https://www.techradar.com/pro/power-demands-at-ai-data-centers-set-to-double-by-2030-adding-the-equivalent-of-another-great-britain-to-the-grid-as-an-extra-usd4-trillion-in-spending-kicks-in
- Google, "Introducing WeatherNext 3, our most advanced and accurate global weather AI model" — https://blog.google/innovation-and-ai/models-and-research/google-deepmind/introducing-weathernext-3/
- Google for Developers, WeatherNext 3 model guide — https://developers.google.com/weathernext/guides/models
- npj Climate and Atmospheric Science / CASRAI, "UniCast: Universal Foundation Model for Multi-Lead Time Weather Prediction" (2026-11-27) — https://casrai.org/news/npj-climate-unicast-universal-foundation-model-multi-lead-time-weather-prediction-2026
- ECMWF, "Forecast-in-a-Box: piloting a portable solution for running AI weather forecasts" (2026-11-19) — https://www.ecmwf.int/en/about/media-centre/news/2026/forecast-box-piloting-portable-solution-running-ai-weather-forecasts
