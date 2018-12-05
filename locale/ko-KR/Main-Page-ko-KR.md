# Main Page
프로그램에 어떤 화면에 어떤 기능들이 있는지 소개하는 페이지입니다.

# 프로젝트 선택 화면
![Open project](https://raw.githubusercontent.com/wiki/dmc31a42/UnityL10nTool/images/Main-Open-Project.png)

프로그램을 처음 실행하면 어떤 게임을 수정할 것 인지 선택하는 화면이 나옵니다. 게임 내 app.info 또는 globalgamemamagers assets에 있는 게임 이름과 제작사의 이름, 그리고 수정하고자 하는 게임의 경로가 각 게임마다 표시되어 있습니다. 새로운 게임을 수정하고자 한다면 'New' 버튼을 클릭하고 해당하는 게임의 폴더(실행 파일이 있는 폴더, globalgamemanagers가 있는 _Data 폴더 아무 것이나)를 선택하면 다음 창으로 넘어가게 됩니다. 만약 선택한 폴더가 유니티 엔진으로 만든 게임이 아니면 오류 창을 띄우게 됩니다.

# 로딩 화면
![Open project](https://raw.githubusercontent.com/wiki/dmc31a42/UnityL10nTool/images/Main-Loading-Page.png)

프로젝트 선택 화면에서 게임을 선택하거나 'New' 버튼을 통해 새로운 게임 폴더를 선택하면 선택한 게임의 정보를 분석하게 됩니다. 만약 분석 도중 실패하게 된다면 예외 문구와 오류 정보를 깃허브를 통해 알려달라는 메세지창이 뜨고 이후 프로그램이 종료됩니다. 로그는 UnityL10nTool-YYYYMMDD.log 형식의 파일명으로 저장됩니다.

# 게임 이름, 제작사 이름, 현재 작업중인 게임의 _Data 폴더의 경로

app.info에 기술된, 유니티 엔진 5.3 버전 이하에서는 해당 파일이 없으므로 globalgamemanager assets에 기술된 게임 이름과 제작사 이름이 표시됩니다. 그리고 'New' 버튼을 눌렀을 때 선택했던 현재 작업중인 게임의 _Data 폴더의 경로가 표시됩니다.

# Save 버튼

현재 작업중인 사항을 저장합니다.

FontAsset은 Add 한 asset들만, TextAsset은 InteractWithFileText와 Done에 위치한 asset만 저장됩니다.(수정한 에셋이면 모두 저장되게 고칠 예정)

# Build 버튼

현재의 수정사항을 저장하고 이를 토대로 패처를 만듭니다. 패처는 Projects\(게임 이름)\Build 폴더내에 저장되며 Project Setting에 설정한 내용에 따라 패처 결과물이 다를 수 있습니다.

# ~~New 버튼~~
(미구현)

# 각종 설정 탭
게임을 수정하기 위한 설정들이 분류되어 있는 탭입니다. 이 구역에 있는 기능들의 설명은 아래의 각 페이지를 방문하여주시기 바랍니다.
* [Font Asset](https://github.com/dmc31a42/UnityL10nTool/wiki/Font-Asset-ko-KR): 폰트 에셋을 수정
* [Text Asset](https://github.com/dmc31a42/UnityL10nTool/wiki/Text-Asset-ko-KR): 텍스트 에셋(언어 파일)을 수정
* [Online Resources](https://github.com/dmc31a42/UnityL10nTool/wiki/Online-Resources-ko-KR): 인터넷 상으로 필요한 파일을 받아올 때 이를 설정해두는 탭.
* [Copy Resources](https://github.com/dmc31a42/UnityL10nTool/wiki/Copy-Resources-ko-KR): Resource, temp 폴더 등에서 게임 폴더에 파일을 복사해야할 필요가 있을 때 사용하는 탭.
* [Updater](https://github.com/dmc31a42/UnityL10nTool/wiki/Updater-ko-KR): 지정해둔 주소나 GitHub의 release 기능을 사용하여 패치가 변경되면 이를 자동으로 확인하고 스스로 업데이트 할 수 있는 기능을 설정하는 탭.
* [Project Setting](https://github.com/dmc31a42/UnityL10nTool/wiki/Project-Settings-ko-KR): 프로젝트를 빌드할 때 사용되는 설정들을 모아둔 탭.