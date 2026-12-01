# AnimLip · 음성 동기화를 위한 아바타 안면 애니메이션 생성

캐릭터의 참조 얼굴과 더빙 음성으로 말하는 얼굴을 생성하고, 같은 대사에서도 애니메이터가 입을 얼마나 벌릴지, 머리를 어느 쪽으로 돌릴지 조절하는 연구입니다. 셀 애니메이션과 선화에서 입을 다시 그릴 때 원래의 선과 단색 채색이 얼마나 보존되는지도 살펴봤습니다.

**박성재 · 지도교수 유리**　|　아주대학교 2026-2 AJOU SOFTCON 자기주도연구

## 말하고, 고개를 움직이고, 눈을 깜빡이는 캐릭터

**영어 5편 · 한국어 5편.** 채색 일러스트, 흑백 선화, 수채화풍, 3D풍 캐릭터를 담았습니다. 아래 재생 버튼을 누르면 **이 페이지 안에서** 각 9.96초 영상을 볼 수 있습니다. **기본은 음소거**이며, 플레이어의 스피커 버튼으로 원래 발화 음성을 들을 수 있습니다.

<table>
  <tr><th width="50%">English</th><th width="50%">한국어</th></tr>
  <tr>
    <td><b>부드러운 채색 · 어린 캐릭터</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/68046837-08a3-409b-b8db-64ae27453d08"></video></td>
    <td><b>반실사 일러스트 · 흰 머리 초상</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/7941fd0e-2065-4cf5-8b45-1d3f76f2b752"></video></td>
  </tr>
  <tr>
    <td><b>굵은 선과 음영 · 남성 캐릭터</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/6e57eda6-bad9-4bde-a683-5feeab43dfcf"></video></td>
    <td><b>흑백 만화 · 선화 캐릭터</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/05b2c42e-372d-426a-8c3d-f293b5394059"></video></td>
  </tr>
  <tr>
    <td><b>애니메이션풍 · 사선 클로즈업</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/bcd45809-055f-4c84-97de-b0923a29129b"></video></td>
    <td><b>애니메이션풍 · 푸른 머리 초상</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/b8ea8419-a08a-4b65-bd9b-86a2fa2388c9"></video></td>
  </tr>
  <tr>
    <td><b>수채화풍 · 파스텔 캐릭터</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/309eed08-16e7-43ac-b47b-cfc47aa467c2"></video></td>
    <td><b>흑백 일러스트 · 명암과 질감</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/64dd77b3-aa5e-40f2-a340-60732725b23c"></video></td>
  </tr>
  <tr>
    <td><b>3D풍 · 푸른 조명</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/baa0b82c-3c0a-4e41-93c9-1c05b82dce22"></video></td>
    <td><b>3D풍 · 큰 눈과 둥근 얼굴</b><br><video controls muted playsinline src="https://github.com/user-attachments/assets/7058e5d4-c075-4f38-af1c-595c9ca42de0"></video></td>
  </tr>
</table>

모두 직접 학습한 MotionDiT의 **350 epoch 체크포인트(E350)**로 새로 생성한 결과입니다. 머리 자세를 참조 프레임에 고정하지 않고 예측한 회전·이동을 사용했습니다. **눈 깜빡임은 음성 예측과 별도로 렌더러의 깜빡임 템플릿을 적용한 제어**입니다. 큰 눈을 가진 일부 캐릭터에서는 눈꺼풀이 부분적으로만 닫힙니다. [생성 설정·출처와 검토 범위](docs/natural-motion-demos.md)

## 같은 대사에서 머리와 입을 따로 움직이기

<video controls muted playsinline src="https://github.com/user-attachments/assets/496d6387-1785-4b15-8d6e-b54b828598c5"></video>

**영어 제어 시연 · 9.96초.** 위쪽은 입 모션을 고정하고 머리의 좌우 각도를 −10°, 0°, +10°로 바꿉니다. 아래쪽은 머리를 고정하고 입 움직임만 0.65배, 1.00배, 1.45배로 바꿉니다. 세 열은 한 번 예측한 모션과 같은 음성을 공유합니다. 이 영상도 E350으로 생성했습니다.


## 음성에서 얼굴 영상까지

![HuBERT 음성과 참조 얼굴 조건을 받는 MotionDiT, Teeth Score Regressor, 얼굴 특징 워핑과 SPADE 디코더를 잇는 구조](assets/previews/softcon-pipeline.webp)

1. **음성에서 모션을 예측합니다.** HuBERT 음성 특징을 영상의 25 fps에 맞춥니다. MotionDiT는 음성과 참조 얼굴 조건으로 노이즈를 제거해 프레임별 표정 변위, 머리 회전, 이동, 스케일을 예측합니다. 학습 시 여섯 모션 그룹별로 위치·속도·가속도 오차와 구간 경계의 연속성을 함께 봅니다.
2. **치아 노출을 별도로 표현합니다.** *Teeth Score*는 치아가 적게 보이는 상태에서 많이 보이는 상태까지를 나타내는 스칼라입니다. 같은 크기로 입을 벌려도 치아가 보이는 정도는 다를 수 있습니다. 위 영상이 보여주는 제어는 머리 각도와 입 모션 배율입니다. [치아 노출 회귀 실험](experiments/teeth-visibility.md)
3. **참조 얼굴을 새 자세로 렌더링합니다.** 기준 프레임에서 외형 특징을 한 번 추출하고, 예측한 3D 키포인트에 맞춰 특징을 워핑합니다. SPADE 디코더가 이를 RGB 프레임으로 복원합니다. 렌더러 학습 설계에는 전체 얼굴 영상·얼굴·입술 영역의 Perceptual/GAN 손실과 참조 인물을 보존하는 Face-ID 손실을 사용합니다.

연구에 사용한 데이터는 실사 발화 영상 HDTF 15.8시간, VoxCeleb2 9.38시간, 다국어 애니메이션 TA2.0 30.3시간으로 총 약 55.5시간입니다.

## 스타일화된 얼굴에서 무엇이 달라지는가

<video controls muted playsinline src="https://github.com/user-attachments/assets/701e9acb-815a-424b-9a3c-d894a1d7d506"></video>

**한국어 모델 비교 · 9.96초.**　위쪽은 얼굴 전체, 아래쪽은 같은 시점의 입 확대입니다. 입을 닫을 때 입술 선이 이어지는지, 입 주변의 단색 피부에 흐린 그라데이션이 생기는지 비교할 수 있습니다. 이 영상의 화면 표기에서 **AnimLip**은 기존 시연에 사용한 공식 Ditto 가중치 결과이고, **E350**은 직접 학습한 체크포인트 결과입니다. 이어지는 세 열은 VideoReTalking, LatentSync 1.5, MuseTalk 1.5입니다. [클립 출처와 전처리](docs/demos.md#softcon-showcase)

### TA2.0 평가

원래 음성을 사용한 80개 클립과, 같은 80개 영상에 다른 음성을 짝지은 조건을 평가했습니다. 80개 클립 중 추론에 성공한 수는 AnimLip 80, LatentSync 43, MuseTalk 18, VideoReTalking 15입니다. 아래 품질 지표는 각 모델이 추론에 성공한 영상에서 산출했습니다.

| 모델 | 입 주변 PSNR ↑ (dB) | 입 주변 VGG-LPIPS ↓ | FID ↓ | FVD-16 ↓ |
| --- | ---: | ---: | ---: | ---: |
| AnimLip | 10.29 | 0.504 | 37.04 | 158.40 |
| MuseTalk 1.5 | 12.09 | 0.503 | **28.02** | 123.19 |
| VideoReTalking | **12.67** | **0.469** | 30.25 | **101.64** |

AnimLip의 강점으로 보고한 결과는 다양한 스타일에서 영상을 생성하고 모션을 제어할 수 있었다는 점입니다. 품질 지표에서는 위 표처럼 다른 모델이 앞선 항목이 있습니다. 모델별 성공 표본이 달라 수치만으로 전체 80개 클립의 품질 순위를 정하기 어렵습니다.

## 한계와 후속 실험

선화에서 치아와 입 안쪽을 안정적으로 구분하는 일, 한국어 더빙에서 음성과 입의 타이밍을 정밀하게 맞추는 일이 남아 있습니다. 특히 TA2.0의 치아 자동 라벨은 검증 정밀도 82.6%로 학습 채택 기준 85%에 미달했습니다. 한국어 동기화 감독과 치아 노출도 회귀는 각각 별도 실험으로 기록했습니다.

[전체 실험 이력](experiments/index.md) · [LNet과 SyncNet](experiments/lnet-syncnet.md) · [한국어 KoNet](experiments/konet.md) · [MotionDiT와 E350](experiments/ditto-motiondit.md) · [추가 영상](docs/demos.md) · [재현 범위](reproducibility/README.md) · [데이터와 라이선스](docs/data-and-licenses.md)
