폰트 에셋 탭에서는 폰트 플러그인에서 인식한 폰트 asset들을 플러그인별로 보고, 수정하고자 하는 폰트 asset을 플러그인 별로 설정할 수 있는 탭입니다.

1. 플러그인 탭

플러그인 탭에는 UnityL10nTool에서 불러온 폰트 플러그인들이 모두 표시되며 각 플러그인에서 인식한 asset의 설정은 개별 탭에서 진행할 수 있습니다. 현재까지 개발된 또는 개발 예정인 폰트 플러그인은 아래와 같고, 각 플러그인의 사용법은 해당 문서를 참고하시면 됩니다.
* [TMPFontAsset](https://github.com/dmc31a42/UnityL10nTool/wiki/Font-Asset-TMPFontAsset-ko-KR)
* [NGUIFontAsset](https://github.com/dmc31a42/UnityL10nTool/wiki/Font-Asset-NGUIFontAsset-ko-KR)
* ~~UnityDefaultFontAsset~~
* ~~TK2dFontAsset~~



2. 인식된 asset 목록

각 플러그인에서 인식한 asset들이 표시됩니다. 만약 아무것도 표시되지 않는다면 보고있는 탭과 관련된 플러그인에서는 지원하는 에셋을 찾을 수 없었다는 이야기입니다. 모든 탭에서 asset들이 표시되지 않는다면 Issue를 통해 특정 게임(또는 특정 폰트 엔진) 지원 요청을 하여주시기 바랍니다.

asset를 구분할 수 있게 Assets 파일의 이름, asset의 이름, Container Path가 표시되며, 만약 Container Path도 없고 asset의 이름도 없는 경우 Id를 통해 구분할 수 있게 됩니다.

표시된 asset을 수정하려면 그 에셋을 Data Grid에서 선택하면 파란색으로 활성화 됩니다. 만약 클릭하여도 파란색으로 활성화되지 않는다면 한 번 더 클릭해보시기 바랍니다.(버그임. 수정예정) 제대로 선택됬다면 아래에 설명할 Asset 속성 화면에서 해당 에셋의 정보와 설정할 수 있는 항목이 표시됩니다.

3. Asset 속성(설정)

4. 저장된 asset 목록