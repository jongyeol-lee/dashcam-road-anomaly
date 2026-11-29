# Part 7.1 — 독립 평가 후보 데이터 확보 및 품질 검증

검증일 **2026-11-28 (KST)** · `main` · 기준 커밋 `ba1656a`

## 1. 결과

독립 평가 후보로 **원주, 애너폴리스, 웨스트버지니아 US 33의 전방 주행 영상 3편**을 선정했습니다. 총 8개 공개 원본을 내려받아 촬영 품질을 비교했습니다. 다운로드 용량은 **687,637,237바이트(655.78 MiB)**이며 세 후보의 합계는 445.42 MiB입니다. 세 후보는 모두 720p 이상 WebM입니다. 원본 기준으로 세 파일 모두 현행 MP4 업로드 형식 조건을 충족하지 않고, 원주 영상은 200 MiB 제한도 초과합니다. 라벨 상태는 **수동 정답 검증 전**입니다. 학습 사용은 0편이고 분할은 미지정입니다. [영상 매니페스트](../../data/processed/independent_evaluation/video_manifest.csv) · [검사 요약](../../data/processed/independent_evaluation/inspection_summary.json)

세 후보는 정상 노면, 그림자, 포장 이음과 균열의 구별을 확인하기에 적합합니다. 포트홀로 보이는 파손은 쿠마시 영상에서 확인했지만 도로변 촬영이어서 참고용입니다. 세 전방 주행 후보에서 실제 포트홀이나 정상 맨홀은 확인하지 못했습니다. 모델 비교에 필요한 전방 파손 양성 표본은 추가 확보가 필요합니다.

## 2. 원본 확보와 이용 조건

작업 시작 시 `git status --short --branch`는 `## main...origin/main` 한 줄이었고 HEAD는 `ba1656a`였습니다. 기존 Part 5 실제 영상·훈련 자료, Part 6.5 검증, Part 7 계획을 기준으로 신규 자료와 기존 진단 자료를 구분했습니다. [기존 MP4 검사](part5_real_video_validation.md) · [전·후방 영상 출처](part5_dashcam_ground_truth_preparation.md) · [Part 6.5 검증](part6_final_service_validation.md)

원본의 크기를 HTTP HEAD 또는 공식 파일 설명에서 먼저 확인했습니다. 첫 CAMBER 다운로드 전 C 드라이브 여유 공간은 278,215,811,072바이트였으며, 추가 Wikimedia 파일 확인 전에는 277,848,178,688바이트였습니다. 표에 적힌 8편을 그대로 저장했고, 각 영상 파일 크기는 확인한 값과 일치했습니다. CAMBER는 메타데이터 TXT 4건의 MD5를 Zenodo 게시값과 대조했고, Wikimedia는 게시 SHA-1이 있는 원주·애너폴리스·쿠마시 3편의 체크섬을 대조했습니다. 신규 영상 전체의 SHA-256은 매니페스트에 기록합니다. 원본은 `C:\Projects\dashcam-road-anomaly 데이터&가이드라인\independent_evaluation\`의 `CAMBER/videos/`와 `Wikimedia_Commons/videos/`에 있습니다. CAMBER 출처 TXT는 `CAMBER/metadata/`에 보관합니다. [출처와 다운로드 기록](../../outputs/evidence/part7_1_independent_evaluation/source_audit.csv)

| 출처와 원본 ID | 결과 및 선정 근거 | 게시 이용 조건 |
| --- | --- | --- |
| CAMBER #69 · Route 76 [DOI](https://doi.org/10.5281/zenodo.22908671) | 비식별화 표시 MP4 확보. 낮은 조도와 큰 전경 가림으로 보류 | CC BY 4.0 |
| CAMBER #62 · Route 69 [DOI](https://doi.org/10.5281/zenodo.22774384) | 비식별화 표시 MP4 확보. 차도보다 보도 중심이라 보류 | CC BY 4.0 |
| CAMBER #63 · Route 70 [DOI](https://doi.org/10.5281/zenodo.22903421) | 비식별화 표시 MP4 확보. 야간 보행 통로 중심이라 보류 | CC BY 4.0 |
| CAMBER #60 · Route 66 [DOI](https://doi.org/10.5281/zenodo.21355000) | MP4 확보. 보도 중심이고 초반 화면이 뒤집혀 보여 보류 | CC BY 4.0 |
| CAMBER #50 · Route 51 [DOI](https://doi.org/10.5281/zenodo.21361827) | 공식 Related works의 MP4 링크가 HTTP 404를 반환해 미확보 | 레코드에 CC BY 4.0 표시 |
| WM-WONJU [원주 원본](https://commons.wikimedia.org/wiki/File:2020-04-16_%EC%9B%90%EC%A3%BC%EC%8B%9C_%EB%8F%84%EB%A1%9C%EC%A3%BC%ED%96%89.webm) | 국내 1080p 주행 원본. 첫 GET 429 후, 공식 파일 페이지 경유 재시도에서 확보 | CC0 1.0 또는 Free Art License 중 CC0 선택 |
| WM-ANNAPOLIS [애너폴리스 원본](https://commons.wikimedia.org/wiki/File:Driving_from_Broad_Creek_to_Jennifer_Road_in_Annapolis,_Maryland_(1_June_2026).webm) | 시가지 720p 차량 전방 영상 확보 | CC BY-SA 4.0 |
| WM-US33 [웨스트버지니아 원본](https://commons.wikimedia.org/wiki/File:US_33_in_West_Virginia_1-ftOd1hgDi5c.webm) | 교외 1440p 차량 전방 영상 확보 | CC BY 3.0 |
| WM-KUMASI [쿠마시 원본](https://commons.wikimedia.org/wiki/File:Cars_Moving_into_pothole.webm) | HTTP HEAD 429 이후 게시 용량을 상한으로 GET 성공. 파손을 가까이 볼 수 있으나 도로변 촬영이라 참고용 | CC BY-SA 4.0 |

CAMBER는 Zenodo가 동일 자료로 연결한 공개 MP4를 사용했습니다. `privacy_blurred`가 붙은 3편을 우선 검토했습니다. 표시가 없는 #60과 Wikimedia 원본은 외부 공유 전 개인정보를 확인합니다. 공개 자료를 재사용할 때 CC BY의 저작자·출처·라이선스 및 수정 여부를 기록하고, CC BY-SA 파생 자료를 공유할 때 동일하거나 호환되는 라이선스를 적용합니다. 캠페인의 탐지 CSV와 별도 GPX는 받지 않았습니다. [CAMBER 개인정보 처리 지침](https://camber-project.eu/wp-content/uploads/2026/04/CAMBER_D1.6_Ethics-Management-Plan.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) · [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)

- AI-Hub의 수도권 179와 수도권 외 178은 설명과 이용 정책을 확인했습니다. 원본 다운로드에 본인 확인과 사용 신청이 필요해 보류했습니다. [수도권](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=179) · [수도권 외](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=178) · [AI-Hub 이용정책](https://aihub.or.kr/intrcn/guid/usagepolicy.do)
- CAMBER #34는 제한 공개 상태입니다. #61은 #62와 다른 원본 ID이지만 게시 기록 시각이 8초 차이여서 추가 확보를 보류했습니다. NATIX Edge Case는 원본 파일 접근에 로그인과 조건 동의가 필요했습니다. 별도의 Mendeley 포트홀 영상은 상부 근접 촬영이라 비교 후보에서 제외했습니다. [CAMBER #34](https://zenodo.org/records/23478555) · [CAMBER #61](https://zenodo.org/records/22773781) · [NATIX Edge Case](https://huggingface.co/datasets/natix-network-org/natix-edge-case-driving-dataset) · [Mendeley Pothole Videos](https://data.mendeley.com/datasets/5bwfg4v4cd/3)

## 3. 디코딩과 업로드 조건

기존 Python 3.14.5, OpenCV 5.0.0의 FFmpeg 백엔드와 프로젝트의 `open_video_capture`, `iter_decoded_frames`를 사용해 원본을 끝까지 순차 디코딩했습니다. 8편 모두 디코딩 전후 SHA-256이 같았습니다. 현재 웹의 200 MiB(209,715,200바이트) 한도와 MP4 조건을 파일별로 확인했습니다. [시각 증빙 및 검증 명령](../../outputs/evidence/part7_1_independent_evaluation/evidence_notes.md) · [백엔드 MP4 판정 로그](../../outputs/evidence/part7_1_independent_evaluation/upload_validation_verified.log)

| 영상 | 해상도 | 형식·코덱 | FPS | 길이(초) | 디코딩 / 대조 프레임 | 200 MiB 이내 | 현행 웹 입력 형식 |
| --- | --- | --- | ---: | ---: | ---: | --- | --- |
| WM-WONJU | 1920×1080 | WebM·VP9 | 24.00 | 182.400 | 4,378 / 4,378 | 초과 | WebM |
| WM-ANNAPOLIS | 1280×720 | WebM·AV1 | 명목 30.00 · 실측 평균 13.62 | 300.533 | 4,092 / 4,092 | 충족 | WebM |
| WM-US33 | 2560×1440 | WebM·VP9 | 30.00 | 60.028 | 1,800 / 1,800 | 충족 | WebM |
| WM-KUMASI | 1920×1080 | WebM·VP9 | 29.97 | 20.728 | 621 / 621 | 충족 | WebM |
| CAMBER-69 | 720×480 | MP4·H.264 | 29.89 | 689.394 | 20,606 / 20,606 | 충족 | MP4 |
| CAMBER-62 | 720×480 | MP4·H.264 | 58.795 | 128.378 | 7,548 / 7,548 | 충족 | MP4 |
| CAMBER-63 | 640×480 | MP4·H.264 | 24.748 | 581.986 | 14,403 / 14,403 | 충족 | MP4 |
| CAMBER-60 | 640×480 | MP4·H.264 | 30.00 | 75.167 | 2,255 / 2,255 | 충족 | MP4 |

MP4는 OpenCV가 보고한 프레임 수와 대조했고 길이는 디코더 마지막 시각과 프레임 간격으로 계산했습니다. WebM은 EBML 컨테이너의 영상 블록과 재생 길이를 읽었습니다. OpenCV가 애너폴리스에 9,016프레임, US 33에 1,801프레임을 보고했지만 실제 영상 블록 수는 각각 4,092개와 1,800개였고 디코딩 수와 일치했습니다. 애너폴리스의 영상 블록 간격 중앙값은 67ms, 최댓값은 1,400ms였습니다. 이 영상에서 30 FPS로 나눈 프레임 번호는 실제 시각과 차이가 커 `decoder_time_sec`를 기준으로 검토합니다. MP4 표식 검색과 WebM 태그 이름 검사에서는 위치 메타데이터를 확인하지 못했습니다. 화면에 삽입된 표시는 별도로 검토해야 합니다. 원주 WebM에서 문자열 `©xyz`가 우연히 검색됐지만, WebM 태그 구조에서 위치 필드는 발견되지 않았습니다. [WebM 컨테이너 검사](../../outputs/evidence/part7_1_independent_evaluation/webm_container_check.json) · [Matroska 규격](https://www.rfc-editor.org/rfc/rfc9559.html)

## 4. 기존 데이터와 독립성 확인 범위

- `data/raw/`의 MP4 16개를 SHA-256으로 대조했습니다. 복제 업로드를 제외하면 원본 7종으로, `road_sample_01~04`, Mendeley 전·후방 MP4, 합성 검증 영상입니다. 신규 8개에서 같은 파일 해시는 없었습니다. 기존 원본의 대표 프레임 77장과 신규 285장을 픽셀 SHA-256 및 128비트 dHash 해밍 거리 8 이하로 비교했고, 일치와 임계값 이내 항목은 없었습니다.
- 로컬에 변환된 Czech Baseline·v2, Czech + Japan Pilot, Japan Holdout의 Train·Val·Test JPEG를 포함했습니다. 파일 해시로 중복을 제거한 6,830장을 검사했습니다. 신규 대표 프레임과 동일 픽셀은 없었고 dHash 최솟값은 19였습니다. 신규 영상 8편의 28개 조합에서도 같은 파일·픽셀 해시나 dHash 후보를 찾지 못했습니다. [중복 검사 전체 결과](../../outputs/evidence/part7_1_independent_evaluation/duplicate_check.json)
- 세 채택 후보의 원본 출처·기록일·주행 지역은 각기 다릅니다. 국내 원주, 메릴랜드 애너폴리스, 웨스트버지니아 US 33을 각각 별도 그룹으로 등록했습니다. CAMBER #63과 #69는 같은 날 비슷한 시간에 기록돼, 경로 중첩을 확인할 때까지 보류 그룹 하나로 묶었습니다. JPEG로 변환하지 않은 원천 데이터와 전체 영상의 모든 프레임, 다른 각도·시간에 촬영한 같은 장소까지 대조하는 작업은 남아 있습니다. 출처와 샘플 대조가 최종 Test의 완전한 독립성을 입증하지는 않습니다.

## 5. 대표 프레임과 검토 후보

대표 프레임 285장과 시간·프레임 번호가 표시된 Contact Sheet 23장을 로컬에 저장했습니다. 영상별 첫 시트에서 시작하고 각 폴더의 `frames.csv`에서 전체 대표 이미지와 정확한 원본 시각을 확인할 수 있습니다. 육안으로 선별한 아래 항목은 정답 라벨 검증 전 상태입니다. [18개 시각 검토 항목](../../outputs/evidence/part7_1_independent_evaluation/scene_candidates.csv)

| 영상 | 대표 시각(초)와 관찰 | 판정 |
| --- | --- | --- |
| WM-WONJU | 32.007 정상 노면 후보, 128.007 횡방향 선, 136.007 경계, 144.007 규칙적인 홈 [첫 시트](../../outputs/evidence/part7_1_independent_evaluation/inspection_wikimedia_wonju_20261128/WM-WONJU/contact_sheet_01.jpg) · [노면 상세](../../outputs/evidence/part7_1_independent_evaluation/inspection_wikimedia_wonju_20261128/WM-WONJU/road_detail_selected.jpg) | 국내 전방 후보. D10과 이음·보수 흔적 구별 필요 |
| WM-ANNAPOLIS | 16.467 차로 방향 가는 선, 45.900 정상 노면 후보, 171.500 밝은 노면의 교차 흔적 [첫 시트](../../outputs/evidence/part7_1_independent_evaluation/inspection_wikimedia_annapolis_20261128/WM-ANNAPOLIS/contact_sheet_01.jpg) | 전방 후보. D00·D20 및 파손 여부 확인 필요 |
| WM-US33 | 8.000 일반 포장, 14.000·18.000 나무 그림자 [첫 시트](../../outputs/evidence/part7_1_independent_evaluation/inspection_wikimedia_routes_20261128/WM-US33/contact_sheet_01.jpg) | 전방 후보. 정상 노면 라벨은 검증 필요 |
| WM-KUMASI | 14.028 차량 사이에서 움푹하고 거친 포장 [첫 시트](../../outputs/evidence/part7_1_independent_evaluation/inspection_wikimedia_routes_20261128/WM-KUMASI/contact_sheet_01.jpg) | D40 참고. 도로변 시점으로 전방 평가에서 제외 |
| CAMBER-62 | 12.008 보도 사각 덮개, 119.993 보도 타일의 교차 흔적 [첫 시트](../../outputs/evidence/part7_1_independent_evaluation/inspection_20261128/CAMBER-62/contact_sheet_01.jpg) | 보류. 정상 맨홀 및 차도 균열 미확인 |
| CAMBER-63 | 402.982 야간 보도와 유도 블록 [첫 시트](../../outputs/evidence/part7_1_independent_evaluation/inspection_20261128/CAMBER-63/contact_sheet_01.jpg) | 보류. 차량 전방 차도 가시성 부족 |
| CAMBER-69 | 59.987·569.990 화면 하단 가림 [첫 시트](../../outputs/evidence/part7_1_independent_evaluation/inspection_20261128/CAMBER-69/contact_sheet_01.jpg) | 보류. 저조도·가림으로 노면 종류와 흔들림 판정 어려움 |
| CAMBER-60 | 16.000 방향 뒤집힘, 28.000 보도 그림자 [첫 시트](../../outputs/evidence/part7_1_independent_evaluation/inspection_20261128/CAMBER-60/contact_sheet_01.jpg) | 보류. 전방 차도 품질 기준 미충족 |

## 6. 제출 이후 검토와 실험

Part 7.2에서 사용자는 원주 128.007·136.007초와 애너폴리스 16.467·171.500초 전후를 원본 배율로 확인합니다. 일반 포장 이음, 보수 흔적, 실제 균열을 구별하고 정상 표본에도 대상 클래스가 있는지 검토합니다. 웹 업로드용 파생본이 필요하면 원본을 보존하고 변환 명령, 원본 타임스탬프 대응, 결과 해상도·크기를 기록합니다. 비식별화가 완료되지 않은 영상과 증빙은 공유 전에 판독합니다.

개선 실험용 수집분과 최종 독립 Test는 원본 영상·주행 구간·같은 장소 단위로 분리합니다. 정답 검증과 양성 추가 확보 후에 그룹을 배정합니다. Part 7.2에서 Czech + Japan 기준 모델을 동일 입력·샘플링·장비로 평가하고, Part 7.3에서 Hard Negative를 넣어 정상 맨홀, 그림자, 보수 흔적, 운전대에 대한 오탐과 실제 파손 미탐을 비교합니다. 기존 후방 `event_0013`의 맨홀 후보와 Part 5 운전대 오탐은 재현용으로 관리합니다. [맨홀과 기준 프로필](part6_final_service_validation.md) · [운전대 오탐](part5_road_roi_diagnostic.md)

Part 7.4는 클래스별 Precision·Recall·mAP, D40의 TP·FP·FN, 영상당 오탐 의심 구간 수와 처리 시간을 같은 기준으로 비교합니다. 검증 세트에서 설정과 허용 가능한 Recall 변화를 먼저 정하고 최종 Test는 모델·설정 선택이 끝난 뒤 사용합니다. 적용을 결정하면 서비스 재검증을 진행합니다. Part 7.5는 문서·포트폴리오 정리이며, CPU/GPU 추론 비교와 배포 검증은 별도 작업입니다. [Part 7 세부 계획](part7_false_positive_improvement_plan.md)
