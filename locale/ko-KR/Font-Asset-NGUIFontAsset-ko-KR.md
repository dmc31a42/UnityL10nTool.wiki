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
* UnityL10nTool v0.1.12 이상
* 유니티 엔진 2018.2 버전
* 'Unity AssetBundle Extractor [2.2beta4](https://github.com/DerPopo/UABE/releases/tag/2.2beta4)' 및 버그 픽스 [2.2beta4_hotfix1](https://github.com/DerPopo/UABE/issues/223)
    * 2.2beta4를 다운받고 압축을 푼 후 '버그 픽스' 링크에서 찾을 수 있는 압축 파일을 풀면 나오는 실행 파일(exe)을 32bit/64bit에 맞게 덮어씌우면 됩니다.
    * 2.2stable 부터 UABE exported json 형식이 달라져서 호환이 되지 않습니다. 조만간 변경할 예정입니다.
* 추가하고자 하는 폰트의 *.otf(지원여부 불확실) 또는 *.ttf (예제에서는 NanumBarunGothic.ttf 사용); 폰트
* 추가하고자 하는 모든 글자를 UTF-8로 저장한 텍스트 파일; 글자 셋
    * [KS1001](files/FontAsset/TMPFontAsset/Add-New-Font-by-Manual/KS1001.txt) (오른쪽 클릭하여 다른 이름으로 저장)

이 필요합니다.
### 1. BMFont에서 Bitmap 폰트 생성하기
1. 폰트에 추가할 글자들이 담긴 UTF-8 텍스트 파일을 하나 준비합니다. 보통 KS1001에 담긴 한글 2350자를 포함하고, 추가로 필요한 글자를 하나의 파일에 담아 준비합니다.

![Prepare charactors to use in UTF-8 text file](images/FontAsset/NGUIFontAsset/Add-New-Font-by-Manual/1.1-Prepare-charactors-to-Use.png)

2. BMFont를 실행하고 

### 2. 유니티 엔진 2018.2으로 Next-Gen UI 폰트 에셋이 포함된 게임 빌드
1. 새 프로젝트를 하나 만듭니다.

