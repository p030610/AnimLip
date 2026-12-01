# 머리 움직임과 눈 깜빡임을 포함한 예시

README의 새 갤러리는 영어 5편과 한국어 5편이다. 공식 Ditto 사전학습 MotionDiT와 렌더러로 새로 추론하면서, 머리 회전·이동과 눈 깜빡임 제어를 적용했다. 화면의 AnimLip은 데모 이름이며, 이 갤러리는 직접 학습한 E350의 성능 결과가 아니다. GitHub 첨부 영상을 사용하므로 README 안에서 재생하며, 기본 음소거 상태에서 사용자가 소리를 켤 수 있다.

## 생성 조건

- 공식 Ditto v0.4 HuBERT MotionDiT 가중치. [가중치 식별값과 영상 목록](../assets/demos/animated-gallery/manifest.json).
- 각 TA2.0 클립의 첫 프레임을 참조하고 원래 발화 음성을 사용했다. 249프레임, 25 fps, 9.96초다. 반복 구간이나 슬로모션으로 길이를 늘리지 않았다.
- Released-native 모션 추론을 사용한다. E350의 입력·출력 scale 보정과 neutral 0.70 wrapper는 사용하지 않는다. Seed는 1701, DDIM 50 steps, guidance 2, overlap 10, smoothing 3, emotion condition 4다.
- 머리 자세를 잠그지 않고 참조 프레임에 대한 상대 pitch·yaw·roll·이동을 적용했다. Scale은 참조 얼굴을 유지한다.
- 눈 깜빡임은 Ditto의 15프레임 eye template으로 제어했다. Open interval은 55·86프레임이며, 두 깜빡임의 템플릿 최댓값은 62·163프레임 부근이다. **음성에서 깜빡임 시점을 예측한 결과가 아니다.**
- 768×768 렌더링 결과의 좌우 여백을 잘라 512×768로 표시했다. 얼굴에 보정 필터를 적용하지 않았고, 발표용 crop을 만들 때 음성 스트림을 그대로 복사했다.

## 클립

| 언어 | TA2 클립 | 참조 ID | 스타일 | 저장본 |
| --- | --- | --- | --- | --- |
| 영어 | 09890 | ref_06805 | 부드러운 채색 | [MP4](../assets/demos/animated-gallery/AnimLip_en_09890.mp4) |
| 영어 | 02659 | ref_06563 | 굵은 선과 음영 | [MP4](../assets/demos/animated-gallery/AnimLip_en_02659.mp4) |
| 영어 | 07923 | ref_06231 | 애니메이션풍 클로즈업 | [MP4](../assets/demos/animated-gallery/AnimLip_en_07923.mp4) |
| 영어 | 09323 | ref_06026 | 수채화풍 | [MP4](../assets/demos/animated-gallery/AnimLip_en_09323.mp4) |
| 영어 | 09516 | ref_04369 | 3D풍 | [MP4](../assets/demos/animated-gallery/AnimLip_en_09516.mp4) |
| 한국어 | 02063 | ref_04642 | 반실사 일러스트 | [MP4](../assets/demos/animated-gallery/AnimLip_ko_02063.mp4) |
| 한국어 | 05640 | ref_00629 | 흑백 만화 | [MP4](../assets/demos/animated-gallery/AnimLip_ko_05640.mp4) |
| 한국어 | 06852 | ref_07081 | 애니메이션풍 초상 | [MP4](../assets/demos/animated-gallery/AnimLip_ko_06852.mp4) |
| 한국어 | 01613 | ref_02799 | 흑백 일러스트 | [MP4](../assets/demos/animated-gallery/AnimLip_ko_01613.mp4) |
| 한국어 | 00962 | ref_02105 | 큰 눈의 3D풍 캐릭터 | [MP4](../assets/demos/animated-gallery/AnimLip_ko_00962.mp4) |

출처는 [TA2.0 Animation Dataset](https://huggingface.co/datasets/neosapience/TA2.0_animation_dataset)이다. [데이터·음성 제공자와 라이선스](demos.md#provenance-and-attribution)를 함께 참고한다.

## 선별과 해석 범위

캐릭터 외형, 입의 열림·닫힘 변화와 눈 깜빡임을 검토해 다양한 그림체를 골랐다. 눈 깜빡임은 렌더러 제어 시연이며, 일부 큰 눈 캐릭터는 부분적인 닫힘에 그칠 수 있다.

모든 발음의 입 모양이 정확하다는 판정이나 동기화 성능 개선 주장은 아니다. [이전 E350 머리 고정 결과의 입 개구량 진단](sample-selection.md)은 이 갤러리의 평가 수치로 재사용하지 않는다. 예시들은 사람형 캐릭터이며 비인간형·추상 도형에 대한 일반화를 검증하지 않았다.

이번 교체 이전에 만든 E350 머리·눈 제어 영상도 [별도 보관](../assets/demos/natural-head/manifest.json)했다. README의 별도 E350 제어 시연 및 모델 비교 영상은 해당 캡션에 표시한 실제 가중치 출처를 따른다.
