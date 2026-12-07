# Binari

캐릭터 전투, 대사와 컷신을 담은 Unreal Engine 팀 게임 프로젝트입니다.

[팀 원본 저장소](https://github.com/Project-Binari/Binari) · [작업 커밋](https://github.com/Project-Binari/Binari/commits/main/?author=daun792)

## 프로젝트 소개

| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.3 |
| 프로젝트 구성 | C++ 모듈과 Blueprint 콘텐츠 |
| 주요 작업 | 캐릭터 스킬, 컷신·대사 UI, 게임 진행 오류 수정 |
| 프로젝트 파일 | [Binari.uproject](Binari.uproject) |

팀이 함께 만든 게임이며, 이 포크는 원본 코드와 콘텐츠를 보관하고 개인 작업을 설명하기 위한 것입니다. Unreal 에셋과 Blueprint는 바이너리 파일이므로 텍스트 diff만으로 내부 동작을 모두 확인할 수 없습니다.

## 작업 내용

### 컷신과 대사 화면

컷신 이미지 에셋을 추가하고 스크립트 UI와 게임 UI를 변경했습니다. 인트로 영상과 설명창, 스크립트 건너뛰기 기능도 별도 커밋으로 추가했습니다.

[컷신 구현 커밋](https://github.com/Project-Binari/Binari/commit/70dca08aa45923011bc2ef145099e4109b8c7b8a) · [인트로 및 설명창](https://github.com/Project-Binari/Binari/commit/0fa9c5b3b5916cb3043847d9704a34cb7b3bc0fd) · [스크립트 건너뛰기](https://github.com/Project-Binari/Binari/commit/1e22ce74f6b91c370944ad07254b97624f0272f5)

### 캐릭터와 전투

비형랑의 불몽둥이 스킬을 작업했고, 스크립트 출력 중 캐릭터가 공격·이동할 수 있었던 문제와 스킬 발동 관련 문제를 수정했습니다. 사망 후 공격을 제한하는 수정도 기록되어 있습니다.

[불몽둥이 스킬 작업](https://github.com/Project-Binari/Binari/commit/c8927ae06ec856566110718f6b224a402b7b9208) · [대사 출력 중 입력 수정](https://github.com/Project-Binari/Binari/commit/5cd9da88833e7ddfbfaeae5e924269d6a6e5e782) · [사망 후 공격 수정](https://github.com/Project-Binari/Binari/commit/2a7d4b801bff98977a1ba00816b6c7cd1eec0878)

### 게임 진행과 화면 보완

사망 후 버튼, 다리 충돌, 배경 음악 반복 및 말풍선 표시 등 실제 게임 흐름에 걸친 기능과 버그를 수정했습니다.

[사망 후 버튼](https://github.com/Project-Binari/Binari/commit/374fe12585a1537f1905e5965b990496a15ee279) · [투명 다리 수정](https://github.com/Project-Binari/Binari/commit/b85548acfecdca06a0a24c65ff7c0d4defb6c38f) · [말풍선 수정](https://github.com/Project-Binari/Binari/commit/d25a58480017671896740a7b252e76f9b236a4e3)

## 프로젝트 열기

Unreal Engine 5.3에서 `Binari.uproject`를 엽니다. 프로젝트 설정에는 PaperZD와 Blockout Tools 플러그인이 포함되어 있어 환경에 따라 설치가 필요할 수 있습니다. 에셋과 플러그인 준비 및 실제 실행은 이 README 작업에서 검증하지 않았습니다.

- `Content/`: Blueprint와 게임 콘텐츠
- `Source/`: Unreal C++ 모듈
- `Config/`: 프로젝트 설정
