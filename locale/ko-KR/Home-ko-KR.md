# '유니티 우리말화 도구' 위키에 오신 것을 환영합니다.
유니티 우리말화 도구(Unity Localization Tool; 줄여서 UnityL10nTool, ULT)는 유니티 엔진으로 만든 게임의 폰트와 언어 파일을 분석하고 수정하고 즉시 사용할 수 있는 패처를 만들어주는 무료, 오픈소스 프로그램입니다.

유니티 우리말화 도구는 프로그래밍을 모르지만 유니티 엔진으로 만들어진 게임을 개인적으로 번역하여 패처를 배포하고자 하는 번역가를 위해 만들어졌습니다.

또한, Unity Assets Bundle Extractor(줄여서 UABE; https://github.com/DerPopo/UABE)로 자신만의 패치를 만드려는 프로그래머에게도 도움이 될 것입니다.

# 빠른 시작
1. https://github.com/dmc31a42/UnityL10nTool/releases 에서 압축 파일을 받아 압축을 풉니다.
2. 'UnityL10nTool.exe'을 실행합니다.
3. 'Windows Defender SmartScreen' 창이 뜬다면 ** 본인의 선택하에** '추가 정보'와 '실행'을 클릭합니다.
실행 파일에 서명이 되어있지 않고, 사용자가 적어 분석이 되지 않았기 때문에 우선 차단을 하는 것입니다.
4. 프로젝트 선택 창 오른쪽 상단의 'New' 버튼을 클릭하고 유니티 엔진으로 만든 게임의 폴더를 선택합니다.
예시로, 'Runner Duck'사의 'Bomber Crew'라는 게임의 실행파일 BomberCrew.exe이 있는 폴더는 "C:\Program Files (x86)\Steam\steamapps\common\BomberCrew" 이고, 'BomberCrew_Data' 폴더의 경로는 "C:\Program Files (x86)\Steam\steamapps\common\BomberCrew\BomberCrew_Data" 일 때 어떠한 폴더를 선택해도 됩니다.
아래의 예시 중 어느 경우라도 됩니다.
  1. 'common' 폴더 안에서 'BomberCrew' 폴더를 선택한 후 'Select folder'을 클릭.
  2. 'BomberCrew' 폴더 안에서 어떠한 폴더를 선택하지 않았을 때 선택된 폴더에 'BomberCrew'라고 되어있거나 비어있을 때 'Select folder'을 클릭.
  3. 'BomberCrew'폴더 안에서 'BomberCrew_Data' 폴더를 선택한 후 'Select folder'을 클릭.
  4. 'BomberCrew_Data' 폴더 안에서 어떠한 폴더를 선택하지 않았을 때 선택된 폴더에 'BomberCrew_Data'라고 되어있거나 비어있을 때 'Select folder'을 클릭.
이 조건은 패처에서 패치할 폴더를 수동으로 선택할 때에도 적용됩니다.
5. 게임에 있는 에셋들을 불러온 후 주 화면이 나타납니다.
6. 'Save' 버튼을 클릭하면 프로젝트 목록 화면에서 이 프로젝트가 나타납니다.
7. Click 'Build', then empty patcher will be built in '.\Projects\(Game Name)\Build\' folder which does not patch anything.
8. See details about each 'Font Asset', 'Text Asset', 'Online Resources', 'Updater', 'Project Setting' descrived below.

# Contents
- Project page
  : Interface description.
- Font Asset
  : Plugins which change fonts(unity default font, third-party font asset) if included font does not support translated language. 
  - TMPFontAsset
- Text Asset
  : Plugins which extract texts from the game as specified form and export these into files as form user want for translate works, and import translated file into specified form and apply to the game. Sub-contents descrive how to use each plugins.
  - Json
  - Parser
  - GetText(.po)
- Online Resources
  : Download resources from web. it is almost used for downloading lastest translated texts.
- Updater
  : If the game updated, and font engine or direction of font and text asset is changed, so patcher should be updated, then make it easy for user to download lastest patcher from web.
- Project Setting
  : Almost build setting is descrived.
- Patcher
  : Description about how patcher work, how interface show.