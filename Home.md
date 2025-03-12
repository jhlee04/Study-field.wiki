
다음은 PRISMS-PF (University of Michigan)를 사용하여 HfO₂ 박막의 질소 도핑(N doping) 및 플라즈마 처리에 따른 결정화(crystallization) 시뮬레이션 결과를 얻기 위한 단계별 실질적인 가이드입니다.

⸻

PRISMS-PF를 이용한 얇은 막 결정화 시뮬레이션 가이드

🔷 1단계: PRISMS-PF 환경 구축
	•	필요 사항
	•	Ubuntu/Linux OS (권장)
	•	C++ 컴파일러 (gcc 또는 g++)
	•	MPI (병렬 계산을 위한 OpenMPI)
	•	Git, CMake, ParaView (시각화)
	•	설치 방법

# 필수 패키지 설치
sudo apt update
sudo apt install build-essential cmake libeigen3-dev libfftw3-dev git paraview openmpi-bin libopenmpi-dev

# PRISMS-PF 소스코드 다운로드
git clone https://github.com/prisms-center/phaseField.git PRISMS-PF
cd PRISMS-PF
mkdir build && cd build

# PRISMS-PF 컴파일
cmake ..
make -j4



⸻

🔷 2단계: 시뮬레이션 모델 설정
	•	PRISMS-PF 예제 폴더 내의 기본 구조를 참고하여, 얇은 막 결정화 모델을 설정


PRISMS-PF/
  ├── applications/
  │   └── nucleationGrowth/
  │        ├── parameters.json (여기서 시뮬레이션 파라미터 설정)
  │        ├── input.json      (초기 조건, 격자 설정)
  │        └── main.cc         (코드 수정 가능)
  └── build/
      └── applications/
            └── nucleationGrowth (실행파일)

🔷 2단계: 시뮬레이션 모델 설정 (parameters.json)
	•	PRISMS-PF에서는 JSON 파일로 파라미터를 설정합니다.
	•	주요 설정값:
	•	온도, 상변태 온도, 확산계수, 핵 생성률 등
	•	자유에너지(free energy) 파라미터
	•	결정화 영역의 두께와 격자 크기



{
    "MaterialProperties": {
        "mobility": 1e-10,
        "interfaceWidth": 1e-9,
        "freeEnergyParameters": {
            "bulkEnergyCoefficient": 1.0,
            "gradientEnergyCoefficient": 1.0
        }
    },
    "Nucleation": {
        "enableNucleation": true,
        "nucleationRate": 1e15,
        "criticalRadius": 2.0
    },
    "SimulationParameters": {
        "temperature": 800,
        "totalTime": 1000,
        "timeStep": 1e-3
    }
  
---

### 🔷 **2단계: Phase Field 자유 에너지 모델 구축 (중요!)**

- **자유에너지(free energy)** 를 설정하는 부분이 가장 중요합니다.
- **MD 또는 DFT 계산으로 얻은 결과**(격자 에너지, 결함 형성 에너지)를 바탕으로 파라미터를 설정하세요.
- 예를 들어, 질소 도핑이 있을 때의 자유에너지 항을 추가로 설정하거나 기존 파라미터를 조정합니다.

```json
"FreeEnergy": {
    "functionType": "doubleWellPotential",
    "coefficients": {
        "W": 2.0,   // bulk 에너지 조정
        "kappa": 1.5 // gradient energy coefficient (MD 기반 추출 가능)
    }
}


⸻

🔷 3단계: 초기 조건 및 격자 설정
	•	얇은 막을 모사하기 위해, **박막(thin film)**의 초기 상태를 설정해야 합니다.
	•	input.json 파일 예시:


{
  "Grid": {
    "gridSize": [200, 200, 50],
    "gridSpacing": 0.5e-9
  },
  "InitialConditions": {
    "filmThickness": 5.0,
    "initialPhase": "amorphous",
    "initialNuclei": [
        {"position": [50, 50, 2], "radius": 1.0, "phase": "crystalline"}
    ]
}


•	박막의 두께를 수 나노미터에서 수십 나노미터 수준으로 설정.

⸻

🔷 4단계: 시뮬레이션 

# 빌드된 프로그램 실행 (병렬 수행 추천)
mpirun -np 4 ./main parameters.json input.json


	•	시뮬레이션 시간이 길 수 있으므로, 고성능 컴퓨팅(HPC) 환경을 이용하면 좋습니다.

⸻

🔷 4단계: 결과 시각화 (Visualization)
	•	PRISMS-PF의 기본 출력은 VTK 파일로 제공됩니다.
	•	Paraview를 이용하면 쉽게 시각화할 수 있습니다.
	•	결정 성장 과정을 3차원 시각화하거나 동영상으로 제작 가능
	•	분석 가능한 주요 데이터:
	•	결정립 성장 형태
	•	계면의 동적 이동
	•	농도, 결함, phase-field 분포

⸻

🔷 5단계: 결과 해석 및 실험과의 연계
	•	시뮬레이션 결과로 다음과 같은 데이터를 얻을 수 있습니다:
	•	계면 이동 속도 (interface velocity)
	•	결정립 크기(grain size) 분포 및 시간적 변화
	•	결함(질소 농축, 산소 공공 등)의 분포
	•	실제로 실험 조건과 연계하여, 결정화가 잘 되는 공정 조건을 도출할 수 있습니다.
	•	실험 그룹과 협력하여 모델의 신뢰성을 높입니다.

⸻

✅ PRISMS-PF 프로젝트 가이드 요약 (Flow Chart)

[MD/DFT 계산 또는 문헌 데이터]
      │
      ▼
[파라미터 설정 (parameters.json)]
      │
      ▼
[초기 조건 및 격자 설정 (input.json)]
      │
      ▼
[PRISMS-PF 시뮬레이션 수행]
      │
      ▼
[Paraview로 시각화]
      │
      ▼
[계면 성장 및 결정화 분석]
      │
      ▼
[실험 결과와 비교 검증]







