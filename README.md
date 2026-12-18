# 블랙박스 기반 AI 도로환경 이상 탐지

블랙박스 MP4에서 균열과 포트홀로 의심되는 구간을 찾아 **대표 장면을 누르면 원본 영상의 해당 시점으로 이동**할 수 있는 개인 프로젝트입니다. 운전자가 도로 파손을 발견한 순간에 직접 사진을 찍기 어렵다는 점에서 출발했습니다.

[입력 해상도 비교](docs/experiments/part5_dashcam_resolution_evaluation.md) · [실제 영상 검증](docs/experiments/part6_final_service_validation.md) · [API 명세](docs/api_contract.md) · [백엔드 실행](#fastapi-로컬-백엔드) · [React 실행](frontend/README.md)

## 영상 한 편을 어떻게 검토하나요?

1. React 화면에서 MP4를 올리면 FastAPI가 작업을 등록하고 분석 상태를 반환합니다.
2. 워커가 OpenCV로 0.5초마다 프레임을 추출하고 YOLO11n으로 노면 파손 후보를 찾습니다.
3. 같은 유형의 탐지가 1.5초 이내 간격으로 이어지면 웹에서는 최대 5초씩 묶습니다. 각 구간의 대표 이미지와 원본 시각을 저장합니다.
4. 검토자는 원본 전후 장면을 재생하고 판정을 저장합니다. 이력에서 다시 열거나 CSV·Excel로 내려받고, 브라우저에서 PDF로 인쇄할 수 있습니다.

**실제 후방 영상 1편을 올렸을 때** 36초 분량의 영상에서 72장을 분석했고, 21개 프레임에 걸친 탐지 박스 49개를 대표 장면 13개로 묶었습니다. 13은 사람이 확인할 구간 수입니다. 같은 파손이 여러 구간에 걸치거나 서로 다른 파손이 한 구간에 묶일 수 있습니다.

[분석 실행 코드](scripts/analyze_video.py) · [FastAPI 라우트](src/road_anomaly/api/main.py) · [결과 화면](frontend/src/pages/ResultsPage.tsx) · [검토 저장 검증](docs/experiments/part6_review_persistence.md)

## 놓친 균열을 다시 찾기 위해 비교한 조건

체코·일본 혼합 모델은 국가별 검증 데이터에서 지표가 개선됐지만, 실제 주행 영상에서는 [포트홀로 새로 탐지한 5건 모두 운전대에 박스가 그려졌습니다](docs/experiments/part5_multicountry_model_training.md). 그래서 설정을 고를 때 놓친 균열과 배경 오탐을 함께 확인했습니다. RDD2022 체코·일본 데이터를 섞어 학습한 YOLO11n에 **같은 프레임 11장**을 입력하고 해상도를 바꿨습니다. 이 중 그물망 균열(D20) 정답은 5개입니다.

| 입력 크기 | D20 정탐 | 배경 오탐 | 추가 검토가 필요한 예측 |
| --- | ---: | ---: | ---: |
| 640 × 640 | 2/5 | 4 | 28 |
| 960 × 960 | 5/5 | 5 | 33 |
| 1280 × 1280 | 5/5 | 4 | 26 |

신뢰도 임계값 0.05, 전체 프레임, 배치 1, RTX 3060 Ti 8 GB에서 비교했습니다. 정답과 같은 클래스이며 IoU가 0.5 이상이면 일대일로 매칭했습니다. 1280은 960과 같은 5개를 찾으면서 배경 오탐과 추가 검토 건수가 더 적어 웹 MVP에 적용했습니다.

이 표본은 설정을 고를 때 반복해서 사용했고 연속 프레임도 포함합니다. 포트홀(D40)은 확정 정답이 없어 재현율을 계산할 수 없었습니다. 별도 주행 영상 3편을 평가 후보로 선정했으며 독립 평가 결과는 아직 없습니다.

[모델 학습](docs/experiments/part5_multicountry_model_training.md) · [비교 조건과 개별 판정](docs/experiments/part5_dashcam_resolution_evaluation.md) · [독립 평가 후보 선정](docs/experiments/part7_1_independent_evaluation.md)

## 실행 전 확인 사항

- **로컬 단일 사용자용**입니다. 업로드가 끝난 영상을 분석하며, 인증과 자동 파일 삭제 기능은 없습니다. 원본 영상과 파생 파일은 로컬에 남습니다.
- Windows x64 환경에서 CUDA 추론과 웹 연동을 검증했습니다. [개발환경과 설치 버전](docs/ENVIRONMENT.md)을 먼저 확인하세요.
- 원본 영상과 학습 가중치는 저장소에 포함하지 않습니다. 실제 분석에는 아래 [백엔드 실행 절차](#fastapi-로컬-백엔드)에 명시한 가중치가 필요합니다. 업로드 화면의 예시는 API 없이 볼 수 있습니다.
- [전·후방 영상 분석](docs/experiments/part5_mvp_video_pipeline.md)과 [웹 통합 검증](docs/experiments/part6_service_integration_validation.md)은 별도 실험입니다. 최종 로컬 검증에서는 후방 영상으로 분석, 검토 저장, 이력 재접속과 [리포트 출력](docs/experiments/part6_report_export.md)을 확인했습니다.

[초기 데이터 후보와 개발 계획 보기](https://github.com/jongyeol-lee/dashcam-road-anomaly/blob/1704651b4104f13c97a99c7b67a4cef2d0f55f86/README.md)

## 저장소 구조

| 경로 | 용도 |
| --- | --- |
| `src/road_anomaly/` | 분석 패키지 코드 |
| `scripts/` | 데이터 검사·변환 및 실행 스크립트 |
| `tests/` | 테스트 코드 |
| `data/raw/` | 원본 영상·이미지와 라벨 |
| `data/processed/` | 전처리 산출물 |
| `data/yolo/` | YOLO 학습용 이미지와 라벨 |
| `outputs/` | 학습·추론·평가 산출물 |

데이터와 실험 산출물은 로컬에 보관합니다. 데이터 출처와 폴더 사용법은 `docs/` 또는 해당 경로 최상위 `README.md`에 기록할 수 있습니다.

## RDD2022 Czech 데이터 준비

프로젝트 루트에서 `--zip-path`에 원본 `Czech.zip` 경로를 지정합니다. 이미 풀린 데이터는 `train`과 `test`가 들어 있는 Czech 폴더를 `--czech-dir`로 지정할 수 있습니다. PowerShell에서 공백이나 `&`가 있는 경로는 작은따옴표로 감쌉니다.

```powershell
.\.venv\Scripts\python.exe -B -X utf8 scripts\prepare_rdd2022_czech.py --zip-path 'C:\path\to\Czech.zip'
.\.venv\Scripts\python.exe -B -m unittest discover -s tests -v
```

라벨이 있는 원본 Train 이미지를 seed 42와 80/10/10 목표 비율로 분할합니다. 분할마다 클래스별 객체와 등장 이미지, 빈 라벨 이미지가 고르게 들어가도록 배정합니다. JPG의 SHA-256 또는 128비트 dHash 해밍 거리 8 이하로 연결된 이미지 후보는 한 그룹에 배정합니다. 공식 Test의 이미지는 유사도 비교에 포함되고, mAP 평가용 Test는 라벨이 있는 Train에서 구성합니다. 주행 구간과 영상 ID 없이 시각적 유사도만 비교하므로 놓친 유사 장면으로 데이터 누수 가능성이 남습니다. [RDD2022 데이터 설명](https://crddc2022.sekilab.global/data/)

`data/processed/rdd2022_czech/`에 검사 결과와 `split_manifest.csv`, 변환한 라벨을 JPG에 표시한 미리보기가 저장됩니다. 파일 검사에 실패하면 `inspection_summary.json`에서 파일별 오류 유형과 원인을 확인할 수 있습니다. `data/yolo/rdd2022_czech/data.yaml`은 YAML 파일이 있는 폴더를 기준으로 Train·Val·Test 이미지 경로와 `D00`, `D10`, `D20`, `D40` 순서의 클래스를 정의합니다. 기존 출력 경로가 있다면 재실행 시 `--processed-dir`과 `--yolo-dir`로 새 경로를 지정합니다. [Ultralytics 탐지 데이터셋 형식](https://docs.ultralytics.com/datasets/detect)

## MP4 프레임 추출

프로젝트 루트에서 합성 MP4를 생성하고 1초 간격으로 프레임을 추출합니다.

```powershell
.\.venv\Scripts\python.exe -B scripts\make_test_video.py
.\.venv\Scripts\python.exe -B scripts\extract_frames.py data\raw\test_3sec.mp4 --interval 1
.\.venv\Scripts\python.exe -B -m unittest discover -s tests -v
```

합성 영상은 `data/raw/test_3sec.mp4`에 저장됩니다. 생성 경로를 바꾸려면 `--output`을 사용합니다. 추출 결과는 기본으로 `data/processed/frames/<영상파일명에서 확장자를 뺀 이름>/`에 저장되며, `--output-dir`로 바꿀 수 있습니다. 재실행할 때는 새로운 영상 저장 경로나 비어 있는 추출 폴더를 지정합니다.

추출은 0초부터 시작하며, 각 간격의 기준 시각에 도달한 첫 프레임을 저장합니다. `frames.csv`에는 원본 프레임 번호 `frame_index`(0부터 시작), `frame_index / FPS`로 계산한 `estimated_time_sec`, 프레임을 읽은 직후 OpenCV가 반환한 `decoder_time_ms`, JPG 파일명 `image_file`이 기록됩니다. 가변 FPS 영상에서는 추출 시점과 추정 시간이 실제 표시 시각과 다를 수 있습니다. 디코더 시간은 영상과 OpenCV 백엔드가 제공하는 값입니다.

## MP4 도로환경 이상 분석

프로젝트 루트의 PowerShell에서 실행합니다. 첫 명령은 기존 Baseline을 사용하고, 둘째 명령은 MVP v1 프로필을 선택합니다. 아래 합성 영상 예시는 기존 기본값을 사용합니다.

```powershell
.\.venv\Scripts\python.exe -B -X utf8 scripts\analyze_video.py 'C:\path\to\dashcam.mp4' --run-name dashcam_01
.\.venv\Scripts\python.exe -B -X utf8 scripts\analyze_video.py 'data\raw\dashcam_validation\Dashcam-Front.mp4' --profile mvp --run-name front_mvp_01

.\.venv\Scripts\python.exe -B -X utf8 scripts\make_test_video.py --output 'data\raw\part5_synthetic.mp4'
.\.venv\Scripts\python.exe -B -X utf8 scripts\analyze_video.py 'data\raw\part5_synthetic.mp4' --run-name part5_smoke
```

| 설정 | Baseline (프로필 생략 또는 `--profile baseline`) | MVP v1 (`--profile mvp`) |
| --- | --- | --- |
| YOLO11n 가중치 | `outputs/yolo_baseline/20261119_yolo11n_640_b4_s42/weights/best.pt` | `outputs/yolo_multicountry/czech_japan_pilot_v1_yolo11n_640_b4_s42_e30/weights/best.pt` |
| 입력 해상도 / 샘플링 간격 | 640 / 1초 | 1280 / 0.5초 |
| 장치 | `auto` (CUDA 0 우선, CPU 대체) | `cuda:0` |
| Confidence / NMS IoU / 최대 통합 간격 | 0.05 / 0.7 / 1.5초 | 0.05 / 0.7 / 1.5초 |

MVP는 전체 JPG를 정사각 입력으로 변환하고 배치 1, FP32, 클래스별 NMS, `rect=False`, `max_det=300`을 사용합니다. ROI·Crop·타일링·추가 증강은 꺼져 있습니다. 지정된 혼합 가중치의 SHA-256과 클래스 순서 D00·D10·D20·D40을 검사합니다. `--model`, `--imgsz`, `--interval`, `--confidence`, `--max-gap`, `--device`를 직접 지정하면 해당 값이 프로필보다 우선합니다. 예를 들어 `--profile mvp --imgsz 960`은 혼합 모델 입력 크기를 960으로 바꿉니다.

`--run-name`을 생략하면 UTC 시각으로 실행 이름을 만듭니다. 두 출력 위치 중 한 곳에 같은 이름이 있으면 실행을 중단합니다. 재실행에는 새 이름을 사용하며, 합성 영상을 다시 생성할 때는 새 MP4 경로를 지정합니다.

| 결과 경로 | 내용 |
| --- | --- |
| `data/processed/frames/<run_name>/` | 추출 원본 JPG와 `frames.csv` |
| `outputs/video_analysis/<run_name>/detections.csv` | 박스별 원본 프레임 번호, 추정 시간, 클래스, confidence, 원본 픽셀 좌표와 프레임 JPG 절대 경로 |
| `outputs/video_analysis/<run_name>/events.json` | 구간 ID와 클래스, 시작·마지막 탐지 시각, 박스·프레임 수, 최고 confidence, 대표 프레임 번호·시각·원본 픽셀 좌표 `representative_xyxy`, 대표 JPG 상대 경로 |
| `outputs/video_analysis/<run_name>/scenes/event_0001.jpg` | 구간에서 가장 높은 confidence를 기록한 박스, 클래스, confidence, 추정 시간을 표시한 대표 장면 |
| `outputs/video_analysis/<run_name>/summary.json` | 프로필, 모델 경로·해시, 적용 설정과 MVP 실측 텐서, 추출·추론·탐지 프레임 수, 클래스별 박스·구간 수, 감소 비율, 단계별 시간과 영상 길이 대비 분석 시간 |

탐지가 0건이면 `detections.csv`에는 헤더만, `events.json`에는 빈 배열을 기록하고 `scenes/`는 빈 폴더로 생성합니다. 결과 저장이 끝나면 `summary.json`을 기록합니다. 분석 중 오류가 발생하면 이번 실행 폴더를 정리합니다.

같은 클래스의 이웃 탐지 시각 차이가 1.5초 이하면 연속해서 한 구간에 들어갑니다. 검토자는 대표 시각을 기준으로 원본 전후 장면도 확인할 수 있습니다. 실제 전방 영상에서는 34초 동안 이어진 D00 박스 195개가 한 구간에 포함됐습니다. 구간 수는 사용자가 검토할 장면 수이며, 개별 파손 수와 일반화 성능은 확인되지 않았습니다. 샘플링·통합 간격은 잠정값이며 가변 FPS 영상의 `frame_index / FPS`는 실제 재생 시각과 다를 수 있습니다. [검토 이미지와 측정 결과](docs/experiments/part5_mvp_video_pipeline.md)

Python 분석 함수는 `road_anomaly.video_analysis.analyze_video(Path(mp4_path), profile="mvp", run_name=job_id)` 형태로 호출하고 결과 저장 후 `summary.json`과 같은 딕셔너리를 반환합니다. 웹 워커는 여기에 `max_event_duration=5`와 전용 `frames_root`, `analysis_root`를 명시합니다. `output_dir`의 `events.json`과 `representative_image`로 대표 장면을 찾을 수 있습니다. [기존 반환값과 오류 처리](docs/experiments/part5_mvp_video_pipeline.md#part-61-호출-규약)

## FastAPI 로컬 백엔드

기존 AI 의존성을 설치한 프로젝트 `.venv`에서 웹 의존성만 추가합니다. 프로젝트 루트의 PowerShell에서 실행하며 서버는 localhost, 프로세스 1개로 운영합니다.

```powershell
.\.venv\Scripts\python.exe -B -X utf8 -m pip install -r requirements-web.txt
.\.venv\Scripts\python.exe -B -X utf8 -m pip check
.\.venv\Scripts\python.exe -B -X utf8 -m src.road_anomaly.api
```

Swagger UI: <http://127.0.0.1:8000/docs> · OpenAPI: <http://127.0.0.1:8000/openapi.json>. [API 규약과 응답 예시](docs/api_contract.md) · [설치 버전](docs/ENVIRONMENT.md#part-61-웹-의존성-추가)

프로젝트 실행 명령은 Windows에서 Selector 이벤트 루프와 3초 HTTP 종료 대기를 적용합니다. 종료가 시작되면 새 작업 등록과 대기 작업의 실행을 막고 새 연결 수신을 중단합니다. 전송 중인 HTTP 응답이 3초 안에 끝나지 않으면 해당 요청을 취소합니다. 실행 중인 GPU 작업은 끝까지 기다리고, 대기 작업은 `failed/interrupted`로 처리합니다. Windows 이외에서는 Uvicorn 기본 루프와 종료 설정을 사용합니다. 기존 ASGI import 경로도 사용할 수 있으며, 직접 Uvicorn을 실행할 때는 그 명령에 전달한 옵션으로 동작합니다. [Windows 종료 검증](docs/experiments/part6_server_shutdown_stability.md)

MVP 가중치는 Git에 포함하지 않습니다. 학습 결과의 `outputs/yolo_multicountry/czech_japan_pilot_v1_yolo11n_640_b4_s42_e30/weights/best.pt`를 준비하고 아래 해시를 확인합니다. 다른 모델을 사용할 때에는 별도 검증과 프로필 변경이 필요하며 API 요청으로 모델을 바꿀 수 없습니다. [학습 과정](docs/experiments/part5_multicountry_model_training.md)

```powershell
Get-FileHash -Algorithm SHA256 'outputs/yolo_multicountry/czech_japan_pilot_v1_yolo11n_640_b4_s42_e30/weights/best.pt'
# 3d770f1515ef2baf2fbe25d4c9ba241d289254b2002894d7cc02ff56009b2afb
```

새 PowerShell에서 요청합니다. `curl.exe`를 명시하면 Windows PowerShell의 `curl` 별칭과 충돌하지 않습니다. 성공한 업로드 응답은 HTTP 202와 `status: queued`이며 전체 모델 분석은 별도 워커에서 실행됩니다.

```powershell
$api = 'http://127.0.0.1:8000'
Invoke-RestMethod "$api/api/health"
Invoke-RestMethod "$api/api/jobs?status=completed&limit=5&offset=0"
$job = curl.exe --silent --show-error --fail -F 'file=@data/raw/dashcam_validation/Dashcam-Front.mp4' "$api/api/jobs" | ConvertFrom-Json
$jobId = $job.job_id
Invoke-RestMethod "$api/api/jobs/$jobId"

# status가 completed가 된 뒤 결과 조회
$result = Invoke-RestMethod "$api/api/jobs/$jobId/results"
$result | Select-Object job_id, status, extracted_frame_count, detection_count, event_count, analysis_seconds
$result.events | Select-Object event_id, class_name, representative_time_sec, image_url
curl.exe --silent --head "$api/api/jobs/$jobId/video"
curl.exe --silent --range 0-1023 --dump-header - --output NUL "$api/api/jobs/$jobId/video"
```

실제 전방 영상 전체 흐름을 자동으로 검증하려면 서버 실행 후 아래 명령을 사용합니다. 새 작업을 만들어 GPU 추론을 실제 수행하므로 기존 검증 JSON과 다른 출력 이름을 사용합니다.

```powershell
.\.venv\Scripts\python.exe -B -X utf8 scripts/verify_fastapi_backend.py --output outputs/fastapi_validation/manual_01/integration.json
.\.venv\Scripts\python.exe -B -X utf8 -m unittest discover -s tests
```

| 작업별 저장 경로 | 내용 |
| --- | --- |
| `data/raw/uploads/<job_id>/input.mp4` | 업로드한 영상 사본 |
| `outputs/jobs/<job_id>/job.json`, `results.json` | 원자적으로 저장하는 상태·신규 업로드의 파일명과 크기, 프론트엔드용 결과 |
| `outputs/jobs/<job_id>/reviews.json` | 완료 작업에서 장면별로 저장한 사용자 검토와 마지막 수정 시각 |
| `data/processed/frames/jobs/<job_id>/` | 샘플링 프레임과 CSV |
| `outputs/video_analysis/jobs/<job_id>/` | 기존 형식의 summary·detections·events·scenes |

웹 작업은 같은 클래스의 인접 간격 1.5초 조건에 최대 구간 길이 5초를 추가합니다. CLI 기본값에는 길이 제한이 없습니다. Python 함수의 선택 인자 `max_event_duration`, `frames_root`, `analysis_root`로 웹 작업의 제한과 전용 출력 위치를 전달합니다. 대표 장면은 구간 내 최고 confidence 박스가 있는 프레임이며 confidence는 모델 점수입니다. 구간 수는 실제 파손 수가 아닙니다.

업로드 기본 제한은 200MiB입니다. `api/jobs.py`의 `ApiSettings`와 `create_app(settings)`로 크기·청크·구간 길이를 설정할 수 있고 환경 파일은 사용하지 않습니다. 전체 디코딩 검증은 202 반환 전에 수행하므로 업로드 응답에는 검증 시간이 포함됩니다. 표준 `ftyp` 헤더가 선두에 있는 MP4를 받고, OpenCV가 보고한 프레임 수와 전체 디코딩 수가 다르면 거절합니다. 재인코딩은 제공하지 않아 OpenCV 지원과 브라우저 코덱 지원은 별개입니다.

단일 큐의 동기 분석을 별도 스레드 1개가 수행하며 같은 저장소의 중복 API 프로세스는 잠금으로 차단합니다. 상태는 `queued → running → completed/failed`이고 가짜 진행률을 제공하지 않습니다. 재시작 시 완료 결과는 유지하고 남아 있던 queued/running은 failed(`interrupted`)로 바꿉니다. 정상 종료는 현재 추론을 기다리며 대기 작업은 중단 처리합니다. 자동 재실행·취소·파일 보존 기간·삭제 API는 이번 범위에 없습니다.

`GET /api/jobs`는 저장된 작업을 최신순으로 조회하며 상태 필터, 파일명 부분 검색, 정렬, 페이지네이션을 지원합니다. 완료 작업의 의심 장면 수와 사용자 검토 요약을 함께 반환합니다. 이전 작업의 원본 파일명은 확인할 수 없으면 null입니다. [이력 API 계약](docs/api_contract.md#분석-이력) · [실제 전·후방 작업 검증](docs/experiments/part6_job_history_api.md)

메인 화면의 **최근 분석 이력**에는 최신 작업 5건까지 표시됩니다. **분석 이력**(`/history`)에서는 파일명과 상태로 작업을 찾고, 결과 또는 분석 상태를 다시 열 수 있습니다. 목록에 돌아오면 URL에 저장된 조회 조건을 복원하고 최신 검토 집계를 불러옵니다. [이력 화면 구현과 검증](docs/experiments/part6_job_history_ui.md)

완료 작업의 결과 화면에서 전체 장면을 CSV·Excel로 다운로드하거나 PDF 리포트를 열 수 있습니다. CSV는 원본 수치와 UTC 시각을 분석할 때 사용합니다. Excel은 헤더 고정, 자동 필터, 주요 열 너비와 KST 시각을 적용한 검토용 표입니다. 세 형식 모두 화면 필터와 관계없이 전체 장면의 분석과 저장된 검토를 포함합니다. **PDF로 저장 / 인쇄**를 누르면 브라우저 인쇄 창이 열립니다. 사용자 검토를 학습 정답으로 쓰려면 별도 검증이 필요합니다. [리포트 API와 열 정의](docs/api_contract.md#분석-리포트-내보내기) · [실제 출력 검증](docs/experiments/part6_report_export.md)

CORS는 `http://localhost:5173`, `http://127.0.0.1:5173`만 허용합니다. 인증이 없는 로컬 단일 사용자 MVP이며 외부 인터넷에 공개하지 않습니다. 임시 Ultralytics·Matplotlib 설정과 오프라인·자동 설치 금지를 유지합니다. [React 실행과 테스트](frontend/README.md)
