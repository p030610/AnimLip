# E350 머리 움직임·눈 깜빡임 예시

README의 대표 갤러리는 직접 학습한 MotionDiT E350의 영어 2편과 한국어 2편이다. 기존에 생성한 머리·눈 제어 후보를 다시 검토해 네 편으로 추렸다. GitHub 첨부 영상을 README 안에서 재생하며 기본은 음소거다.

## 생성 조건

- MotionDiT epoch 350, update 506450. [체크포인트 식별값과 전체 후보 목록](../assets/demos/natural-head/manifest.json).
- 각 TA2.0 클립의 첫 프레임과 원래 발화 음성을 사용했다. 249프레임, 25 fps, 9.96초다. 반복이나 슬로모션으로 길이를 늘리지 않았다.
- E350 scale adapter는 입력에서 1을 빼고 출력에 1을 더한다. Neutral 0.70, seed 1701, DDIM 50 steps, guidance 2, overlap 10, smoothing 3을 사용했다.
- 머리 자세를 고정하지 않고 참조 프레임에 대한 상대 pitch·yaw·roll·이동을 적용했다. Scale은 참조 얼굴을 유지한다.
- 눈 깜빡임은 렌더러의 15프레임 eye template으로 제어했다. Open interval은 55·86프레임, 템플릿 최댓값은 62·163프레임 부근이다. **음성에서 깜빡임 시점을 예측한 결과가 아니다.**
- 768×768 결과의 좌우 여백을 잘라 512×768로 표시했다. 얼굴 보정 필터는 적용하지 않았고, 표시용 crop을 만들 때 음성 스트림을 그대로 복사했다.

## 대표 예시

| 언어 | TA2 클립 | 참조 ID | 스타일 | 저장본 |
| --- | --- | --- | --- | --- |
| 영어 | 09890 | ref_06805 | 부드러운 채색 | [E350 MP4](../assets/demos/natural-head/AnimLip_en_09890.mp4) |
| 한국어 | 06852 | ref_07081 | 애니메이션풍 초상 | [E350 MP4](../assets/demos/natural-head/AnimLip_ko_06852.mp4) |
| 영어 | 09516 | ref_04369 | 3D풍 | [E350 MP4](../assets/demos/natural-head/AnimLip_en_09516.mp4) |
| 한국어 | 02063 | ref_04642 | 반실사 일러스트 | [E350 MP4](../assets/demos/natural-head/AnimLip_ko_02063.mp4) |

출처는 [TA2.0 Animation Dataset](https://huggingface.co/datasets/neosapience/TA2.0_animation_dataset)이다. [데이터·음성 제공자와 라이선스](demos.md#provenance-and-attribution)를 함께 참고한다.

## 선별과 해석 범위

얼굴 형태의 보존, 입의 열림·닫힘 변화, 머리·눈 제어 결과를 비교해 후보 중 상대적으로 안정적인 예시를 골랐다. 입이 계속 열린 상태에 머무르거나 변화가 작은 후보는 대표 갤러리에서 제외했다. 전체 데이터의 평균 성능을 나타내는 무작위 표본은 아니다.

원본보다 입을 작게 벌리거나 일부 프레임에서 치아가 남는 한계가 있다. 큰 눈의 캐릭터는 깜빡임이 부분적 닫힘에 그칠 수 있다. 모든 발음이 정확하다는 판정이나 동기화 성능 개선 주장은 아니다. [이전 머리 고정 결과의 입 개구량 진단](sample-selection.md)은 현재 영상의 평가 수치로 재사용하지 않는다.

이전에 게시한 [공식 Ditto 가중치 갤러리](../assets/demos/animated-gallery/manifest.json)는 별도 보관한다. 현재 대표 갤러리의 네 영상은 모두 E350이다. README의 기존 모델 비교 영상에는 공식 Ditto와 E350이 각각 포함되며 해당 캡션에서 출처를 구분한다.
