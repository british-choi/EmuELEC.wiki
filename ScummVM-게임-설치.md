# ScummVM 게임 설치
1. `/storage/roms/scummvm/` 디렉토리에 게임 디렉토리를 생성하고 게임 파일을 copy 합니다.
2. `Setup scripts - ScummVM 게임 스캔` 메뉴를 실행합니다.
3. ScummVM 게임 스캔 완료되면 EmulationStation을 재시작합니다.
4. ScummVM에 게임 리스트가 등록된 것을 확인할 수 있습니다. (`/storage/roms/scummvm/` 디렉토리에 scummvm 확장자를 가진 파일이 생성되어 있습니다. 이렇게 생셩된 파일의 이름을 변경하지 마십시오)
5. gamelist.xml 파일을 만듭니다. 게임의 이름은 한글로 표시되도록 작성하시고, ScummVM 게임 스캔에서 생성된 파일의 이름은 변경하지 않습니다.(필요에 따라 image나 video 등을 추가하셔도 좋습니다)
6. 일부 원하지 않는 scummvm 파일이 생성된 경우 삭제하는 것 보다는 gamelist.xml에서 hidden tag로 설정하는 것을 추천합니다.
7. 게임의 config는 SD Card에 저장되지 않고, `/storage/.config/scummvm/scummvm.ini` 파일에 저장됩니다. 고급 사용자의 경우 이 파일을 직접 편집하셔도 좋습니다. 초보자의 경우 가급적 파일을 직접 편집하는 것을 추천하지 않습니다.
8. 각 게임의 설정값이 저장되어 있으므로 특정 게임의 실행에 문제가 생기면 해당 게임의 config값을 삭제하고, ScummVM 게임 스캔을 다시 실행하십시요.
9. 한글 패치 게임의 경우 v1_korean_only, v1_korean_mode 등의 config를 사용하는 한글 패치는 지원하지 않습니다. (v1_korean_mode로 패치된 게임은 korean.trs로 변환된 한글 패치만 사용할 수 있습니다)
10. korean.trs 파일과 한글 font 파일(korean.fnt, korean00.fnt etc)은 게임 디릭토리(최상위 디렉토리)에 copy해 놓고 ScummVM 게임 스캔을 실행합니다.
11. V2 mode로 패치된 한글 게임은 정상적으로 ScummVM 게임 스캔 실행시 한글 게임으로 정상 인식합니다.

[ScummVM 한글화 패치](https://github.com/british-choi/ScummVM-Kor-Trs)
