# NGUIFontAsset
NGUI: Next-Gen UI 폰트 엔진에서 사용하는 폰트인 'MonoBehaviour : UIFont'을 변경할 수 있는 플러그인입니다.

NGUI: Next-Gen UI 폰트 엔진은 UIFont 폰트 에셋을 globalgamemanagers assets의 의존성 목록에서 제일 첫번째로 나오는 sharedassets#.assets에 저장하고 있습니다.

## 옵션 설명
### Font Family
선택된 asset의 폰트를 Font Family에서 지정한 폰트로 교체합니다.

이 플러그인에서 지원하는 폰트는 다음과 같습니다.
* 나눔바른고딕: KS1001에 기술된 2350개 글자.

## 폰트 수동으로 추가하기
폰트를 자동으로 생성하는 도구를 추가하기 전에 폰트를 수동으로 추가할 수 있는 임시 방법입니다.
* [공통준비물](https://github.com/dmc31a42/UnityL10nTool/wiki/Font-Asset-ko-KR#%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8-%EB%B3%84-%ED%8F%B0%ED%8A%B8-%EC%83%9D%EC%84%B1%EC%8B%9C-%EA%B3%B5%ED%86%B5-%EC%A4%80%EB%B9%84%EB%AC%BC)
* 유니티 엔진 5.4.6f3 버전

이 필요합니다.

### 영상으로 따라하기
[https://www.twitch.tv/videos/479993737](https://www.twitch.tv/videos/479993737)

## 아래의 내용은 작성중입니다.

### 1. BMFont에서 Bitmap 폰트 생성하기
1. 폰트에 추가할 글자들이 담긴 UTF-8 텍스트 파일을 하나 준비합니다. 보통 KS1001에 담긴 한글 2350자를 포함하고, 추가로 필요한 글자를 하나의 파일에 담아 준비합니다.

![Prepare charactors to use in UTF-8 text file](images/FontAsset/NGUIFontAsset/Add-New-Font-by-Manual/1.1-Prepare-charactors-to-Use.png)

2. BMFont를 실행하고 

### 2. 유니티 엔진 2018.2으로 Next-Gen UI 폰트 에셋이 포함된 게임 빌드
1. 새 프로젝트를 하나 만듭니다.

