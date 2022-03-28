EmuELEC는 USB 메모리나 외장 HDD에 ROM을 마운트할 수 있습니다.

NTFS/exFAT 형식으로 포맷하는 것을 권장하지만 FAT32 및 EXT4도 잘 동작합니다.

USB 미디어의 root에 "roms"라는 폴더를 만들고 roms 폴더 안에 "emuelecroms"(확장자 없음!)라는 **파일**(폴더 아님)을 만듭니다.

사용하고자 하는 ROM을 각 시스템에 맞는 폴더에 복사하세요. 각 시스템의 정확한 디렉토리 이름을 찾으려면 다음 링크에서 확인하세요.  
[지원되는 플랫폼과 롬 경로](%EC%A7%80%EC%9B%90%EB%90%98%EB%8A%94-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-%EB%A1%AC-%EA%B2%BD%EB%A1%9C)

예시:

```
USB/  
   /roms
    /roms/nes
            (nes 게임을 여기에 둡니다)
    /roms/snes
            (snes 게임을 여기에 둡니다)
    /roms/genesis
            (genesis 게임을 여기에 둡니다)
    ...(나머지 시스템, etc)
    /roms/emuelecroms 
```
사용하지 않는 모든 폴더를 만들 필요는 없습니다.

USB를 연결하고 종료 메뉴에서 에뮬레이션스테이션 재시작을 실행하세요.

외장 메모리가 마운트 되면 내장 메모리의 ROM은 표시되지 않습니다.

모든 작업을 올바르게 수행했지만 외장 메모리가 마운트되지 않은 경우 다음을 시도할 수 있습니다.

`/emuelec/configs/emuelec.conf`에서 `#ee_load.delay=0`을 `ee_load.delay=x`로 변경합니다. 여기서 `x`는 드라이브가 마운트될 때까지 대기하는 시간(초)입니다. 그래도 마운트되지 않으면 장치가 드라이브에 충분한 전원을 공급하지 못할 수 있으므로 USB 포트를 변경하거나 외부 전원을 추가해 보세요.
