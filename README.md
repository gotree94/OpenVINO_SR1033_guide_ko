# OpenVINO SR1033 이미지 초해상도 실습 가이드

대상: Windows 10/11, Python 3.11/3.12\
모델: single-image-super-resolution-1033\
목적: 건축 도면 등 저해상도 이미지를 AI로 3배 확대하고 Bicubic 보간과
비교한다.

## 1. OpenVINO와 SR1033

OpenVINO는 인텔의 AI 추론 및 최적화 런타임이다. SR1033은 인텔 Open Model
Zoo의 단일 이미지 초해상도(SISR) 모델이다. 사용자가 발견한
OpenVINO_SR1033 응용 프로그램의 제작사와 소스코드는 확인되지 않았으며,
이 문서는 공식 모델을 Python에서 독립적으로 실행하는 방법을 설명한다.

활용 분야:

-   건축 평면도 및 스캔 도면 확대
-   PCB 이미지 및 회로 사진 개선
-   저해상도 사진과 산업용 카메라 이미지 확대
-   AI 영상처리 및 CPU/GPU 성능 비교 실습

주의: AI가 복원한 선, 문자, 숫자는 실제 정보와 다를 수 있다. 도면 치수
판독, PCB 배선 검증 및 설계에는 반드시 원본을 사용한다.

## 2. 공식 자료 조사

  ----------------------------------------------------------------------------------------------------------------------------------------------------------
  자료                                                                                                                   목적
  ---------------------------------------------------------------------------------------------------------------------- -----------------------------------
  [인텔 모델 공식 설명서](https://docs.openvino.ai/2023.3/omz_models_model_single_image_super_resolution_1033.html)      모델 사양

  [Open Model Zoo 모델                                                                                                   모델 정의
  폴더](https://github.com/openvinotoolkit/open_model_zoo/tree/master/models/intel/single-image-super-resolution-1033)   

  [공식 초해상도 노트북](https://docs.openvino.ai/2023.3/notebooks/202-vision-superresolution-image-with-output.html)    전처리 및 추론

  [OpenVINO GitHub](https://github.com/openvinotoolkit/openvino)                                                         런타임

  [관련 논문](https://arxiv.org/abs/1807.06779)                                                                          Attention 기반 초해상도

  [모델 다운로드 도구](https://github.com/openvinotoolkit/open_model_zoo/tree/master/tools/model_tools)                  모델 다운로드
  ----------------------------------------------------------------------------------------------------------------------------------------------------------

## 3. 모델 동작 원리

``` text
원본 저해상도 이미지 (640×360)
         │
         ├──────────────────┐
         │                  ▼
         │          Bicubic 3배 확대
         ▼                  │
입력 0: 1×3×360×640  입력 1: 1×3×1080×1920
         │                  │
         └────────┬─────────┘
                  ▼
           SR1033 신경망
                  │
                  ▼
         출력 1×3×1080×1920
                  │
                  ▼
          고해상도 이미지
```

  항목                값
  ------------------- ---------------
  확대 배율           3배
  입력 0              1×3×360×640
  입력 1              1×3×1080×1920
  출력                1×3×1080×1920
  색상 순서           BGR
  파라미터 수         0.030M
  연산량              16.062 GFLOPs
  공식 PSNR           30.97 dB
  Bicubic 기준 PSNR   28.48 dB
  원본 프레임워크     PyTorch

공식 시험 데이터의 PSNR은 건축 도면에 동일하게 적용된다는 의미가 아니다.

## 4. 프로젝트 구성

``` text
OpenVINO_SR1033/
├── model/
│   ├── single-image-super-resolution-1033.xml
│   └── single-image-super-resolution-1033.bin
├── input/
│   └── drawing.png
├── output/
├── sr1033.py
└── requirements.txt
```

## 5. 설치 전 버전 확인 및 환경 구축

Windows PowerShell에서 다음을 실행한다.

``` powershell
py --version
py -m pip --version
mkdir OpenVINO_SR1033
cd OpenVINO_SR1033
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

Python 3.11이 없으면 설치된 지원 버전을 사용한다. 기존 Python을 삭제하지
말고 가상환경을 사용한다.

PowerShell 스크립트 실행이 차단되면:

``` powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

requirements.txt:

``` text
openvino
opencv-python
numpy
```

설치 및 확인:

``` powershell
python -m pip install -r requirements.txt
python -c "import openvino as ov; print(ov.__version__); print(ov.Core().available_devices)"
```

CPU를 우선 사용한다. GPU는 OpenVINO가 지원하는 Intel GPU가 인식되는
경우에 선택한다. NVIDIA GPU를 기본 OpenVINO GPU 장치로 가정하지 않는다.

## 6. 모델 확보

### 방법 A: 기존 프로그램의 모델 사용

기존 model 폴더에서 XML과 BIN을 동일한 쌍으로 복사한다.

-   XML: 신경망 그래프
-   BIN: 학습 가중치

### 방법 B: 공식 저장소에서 직접 다운로드

공식 노트북의 2023.0 모델 저장소 URL 패턴을 이용한 예시이다.

``` powershell
mkdir model
$base = "https://storage.openvinotoolkit.org/repositories/open_model_zoo/2023.0/models_bin/1/single-image-super-resolution-1033/FP16"
$name = "single-image-super-resolution-1033"
Invoke-WebRequest "$base/$name.xml" -OutFile "model/$name.xml"
Invoke-WebRequest "$base/$name.bin" -OutFile "model/$name.bin"
Get-ChildItem .\model\
```

링크가 변경되면 [공식 모델
도구](https://github.com/openvinotoolkit/open_model_zoo/tree/master/tools/model_tools)를
확인한다. FP16은 가중치 정밀도이며 모든 연산이 FP16이라는 뜻은 아니다.

## 7. 입력 이미지 준비

건축 도면을 input/drawing.png로 저장한다. PNG, BMP, TIFF 등 압축 손실이
적은 이미지를 권장한다. 원본 고해상도 이미지는 별도로 보관한다.

본 실습은 전체 이미지를 모델의 640×360 입력에 맞춘다. 비율이 다른
이미지는 처리 과정에서 비율이 변경되므로, 세부 영역을 잘라 실험하는 것이
좋다. 결과는 원본 가로·세로의 정확한 3배로 다시 조정한다.

## 8. 전체 Python 소스코드

다음 내용을 sr1033.py로 저장한다.

``` python
import argparse
from pathlib import Path
from time import perf_counter
import cv2
import numpy as np
import openvino as ov


def tensor(image, port):
    # BGR HWC -> NCHW. 공식 노트북처럼 0~255 값을 유지한다.
    dtype = port.get_element_type().to_dtype()
    return np.ascontiguousarray(
        image.transpose(2, 0, 1)[None].astype(dtype)
    )


def save_image(path, image):
    path.parent.mkdir(parents=True, exist_ok=True)
    ok, data = cv2.imencode(path.suffix, image)
    if not ok:
        raise RuntimeError(f"인코딩 실패: {path}")
    data.tofile(str(path))


def main():
    p = argparse.ArgumentParser()
    p.add_argument("--model", required=True)
    p.add_argument("--input", required=True)
    p.add_argument("--output", default="output")
    p.add_argument("--device", default="CPU")
    args = p.parse_args()

    xml = Path(args.model)
    bin_path = xml.with_suffix(".bin")
    image_path = Path(args.input)
    for path in (xml, bin_path, image_path):
        if not path.is_file():
            raise FileNotFoundError(path)

    core = ov.Core()
    print("OpenVINO:", ov.__version__)
    print("사용 가능 장치:", core.available_devices)
    model = core.read_model(str(xml))
    compiled = core.compile_model(model, args.device)

    ports = {tuple(port.shape): port for port in compiled.inputs}
    low_port = ports[(1, 3, 360, 640)]
    high_port = ports[(1, 3, 1080, 1920)]
    output_port = compiled.output(0)
    print("입력:", [(p.any_name, list(p.shape)) for p in compiled.inputs])
    print("출력:", list(output_port.shape))

    original = cv2.imdecode(
        np.fromfile(str(image_path), dtype=np.uint8),
        cv2.IMREAD_COLOR
    )
    if original is None:
        raise RuntimeError("이미지를 읽을 수 없습니다.")
    h, w = original.shape[:2]

    low = cv2.resize(original, (640, 360), interpolation=cv2.INTER_AREA)
    bicubic = cv2.resize(low, (1920, 1080), interpolation=cv2.INTER_CUBIC)

    start = perf_counter()
    result = compiled({
        low_port: tensor(low, low_port),
        high_port: tensor(bicubic, high_port),
    })[output_port]
    elapsed = perf_counter() - start

    sr = result[0].transpose(1, 2, 0)
    sr = np.clip(sr * 255.0, 0, 255).round().astype(np.uint8)

    target = (w * 3, h * 3)
    bicubic = cv2.resize(bicubic, target, interpolation=cv2.INTER_CUBIC)
    sr = cv2.resize(sr, target, interpolation=cv2.INTER_CUBIC)

    out = Path(args.output)
    save_image(out / "bicubic_x3.png", bicubic)
    save_image(out / "sr1033_x3.png", sr)
    print(f"원본: {w} x {h}")
    print(f"결과: {w*3} x {h*3}")
    print(f"추론 시간: {elapsed:.3f} 초")
    print("저장:", out.resolve())


if __name__ == "__main__":
    main()
```

핵심 코드:

  코드              기능
  ----------------- ---------------------
  ov.Core()         런타임 생성
  read_model()      모델 로드
  compile_model()   추론 장치 선택
  INTER_CUBIC       보간 입력 생성
  compiled()        두 입력으로 추론
  transpose()       텐서 형태 변환
  clip()            출력 픽셀 범위 제한
  imencode()        PNG 저장

입력 픽셀 값은 공식 노트북 예제와 같이 0\~255를 유지하고, 출력은 255를
곱하여 8비트 이미지로 변환한다. 사용자 모델이 변형된 경우 입출력 사양을
확인해야 한다.

## 9. 최종 실행

``` powershell
python sr1033.py `
  --model .\model\single-image-super-resolution-1033.xml `
  --input .\input\drawing.png `
  --device CPU
```

Intel GPU가 인식된다면:

``` powershell
python sr1033.py `
  --model .\model\single-image-super-resolution-1033.xml `
  --input .\input\drawing.png `
  --device GPU
```

자동 선택:

``` powershell
python sr1033.py `
  --model .\model\single-image-super-resolution-1033.xml `
  --input .\input\drawing.png `
  --device AUTO
```

출력:

``` text
output/
├── bicubic_x3.png
└── sr1033_x3.png
```

예상 출력 형식(실제 실행 결과가 아님):

``` text
입력: [('0', [1, 3, 360, 640]), ('1', [1, 3, 1080, 1920])]
출력: [1, 3, 1080, 1920]
원본: 640 x 360
결과: 1920 x 1080
추론 시간: 환경에 따라 다름
```

## 10. 결과 검증 실험

### 건축 도면

1.  평면도에서 작은 문자와 벽체가 있는 영역을 자른다.
2.  Bicubic과 SR1033으로 처리한다.
3.  100% 또는 200% 확대하여 선명도를 비교한다.
4.  실제 문자와 치수가 원본과 일치하는지 확인한다.

### PSNR 정량 평가

고해상도 원본을 1/3로 축소해 입력을 만들고, 원본과 동일한 크기의 복원
결과를 비교한다.

``` python
import cv2

reference = cv2.imread("reference.png")
bicubic = cv2.imread("output/bicubic_x3.png")
sr = cv2.imread("output/sr1033_x3.png")

assert reference.shape == bicubic.shape == sr.shape
print("Bicubic PSNR:", cv2.PSNR(reference, bicubic))
print("SR1033 PSNR:", cv2.PSNR(reference, sr))
```

PSNR이 높더라도 도면 치수나 문자가 정확하다는 뜻은 아니다.

### CPU와 GPU 비교

같은 이미지와 모델로 각각 실행한다. 모델 로딩과 추론 시간을 구분하고
반복 추론 평균을 비교한다.

## 11. 문제 해결

  증상                   해결
  ---------------------- -------------------------------------
  XML/BIN 파일 없음      모델 경로 및 파일 쌍 확인
  GPU 장치 오류          available_devices 확인, CPU 우선
  openvino 모듈 오류     가상환경 활성화 및 재설치
  결과가 검거나 이상함   포트, BGR, 전처리 및 출력 범위 확인
  문자가 깨짐            원본 확인 및 작은 영역 비교
  이미지가 찌그러짐      입력 종횡비 확인
  실행 시간이 김         장치와 전처리 시간 구분

## 12. 확장 실습

-   대형 도면: 640×360 패치로 나누고 겹치는 경계를 처리하여 합성
-   PCB: 부품 윤곽과 실크스크린의 시각적 개선 비교
-   카메라: 프레임별 초해상도 추론. 깜빡임과 속도 측정 필요
-   FPGA 교육: 픽셀 스트림 처리 → OpenCV 전처리 → OpenVINO 추론 → 품질
    비교

## 13. 최종 체크리스트

-   [ ] Python 버전 확인
-   [ ] 가상환경 생성
-   [ ] OpenVINO 및 OpenCV 설치
-   [ ] XML/BIN 모델 준비
-   [ ] 입력 이미지 준비
-   [ ] CPU 추론 실행
-   [ ] Bicubic 및 AI 결과 비교
-   [ ] 필요 시 Intel GPU 실행
-   [ ] 원본과 결과의 정확성 확인

## 14. 검증 범위

본 문서는 공식 모델 사양과 공식 노트북을 참고한 독립 실습 예제이다.
사용자의 실제 모델 파일, 장치 및 건축 도면은 제공되지 않았으므로 실제
추론 성공과 출력 품질은 확인하지 않았다. 실행 코드는 현장 환경에서
검증이 필요하다.
