# Windows에 vcpkg custom registry를 통해 배포하기

Windows 환경에서 C/C++ 프로젝트를 진행할 때, 라이브러리 관리는 종종 개발자들에게 골치 아픈 문제가 되곤 합니다. 이러한 문제를 해결하기 위해 Microsoft에서 개발한 vcpkg는 Windows, Linux, macOS에서 C/C++ 라이브러리를 쉽게 획득, 빌드 및 설치할 수 있게 해주는 강력한 패키지 관리자로 자리잡았습니다.

vcpkg의 기본 기능만으로도 많은 개발자들의 고민을 해결해주었지만, 때로는 공식 포트에 포함되지 않은 사용자 정의 라이브러리나 특정 버전의 패키지를 관리해야 할 필요가 있습니다. 이럴 때 사용할 수 있는 것이 바로 vcpkg custom registry입니다.

이번 글에서는 이전에 소개했던 ALN(Amazing Lucky Numbers) 라이브러리를 예제로 사용하여, vcpkg custom registry를 통해 패키지를 만들고 배포하는 전체 과정을 단계별로 설명하겠습니다.

## vcpkg

vcpkg는 마이크로소프트에서 개발한 C++ 라이브러리 패키지 매니저로, 다양한 오픈소스 라이브러리들을 간편하게 설치하고 관리할 수 있도록 도와줍니다. vcpkg는 CMake와 긴밀하게 통합되어 있어, CMake를 사용하는 프로젝트에서 특히 유용합니다.

vcpkg를 이용하면 아래와 같은 명령어로 패키지를 설치하고 관리할 수 있습니다.

```sh
vcpkg install <package-name>        : 패키지 설치
vcpkg remove <package-name>         : 패키지 제거
vcpkg list                          : 설치된 전체 패키지 목록 확인
vcpkg search <package-name>         : 패키지 검색
vcpkg update                        : 패키지 데이터베이스 업데이트
vcpkg upgrade                       : 설치된 패키지 업그레이드
vcpkg integrate install             : vcpkg를 현재 사용자 환경에 통합
vcpkg integrate remove              : vcpkg 통합 제거
vcpkg export <package-name>         : 패키지를 다른 환경으로 내보내기
```

vcpkg를 사용하기 위해서는 Windows에 Git과 Visual Studio BuildTools가 필요합니다. 아래 명령어로 이를 설치할 수 있습니다

```sh
winget install -e --id Git.Git
winget install -e --id=Microsoft.VisualStudio.2022.BuildTools
```

이후 Visual Studio Installer를 통해 컴파일러와 같은 도구를 추가로 설치해야 합니다. Installer 실행 후 시스템 환경에 맞게 MSVC C++ 빌드 도구를 설치합니다.

준비가 끝났으면, 이제 Git을 통해 vcpkg를 다운로드 받습니다.

```sh
git clone https://github.com/microsoft/vcpkg.git
```

기본 설정 과정인 `bootstrap-vcpkg.sh` 스크립트를 실행해야 `vcpkg.exe` 실행 파일이 생성됩니다.

```sh
cd vcpkg
bootstrap-vcpkg.sh
```

이제 `vcpkg` 명령을 이용할 수 있습니다.

### 디렉토리 구조

`vcpkg`는 Homebrew와 유사하게 Git 저장소 기반으로 되어 있고, `vcpkg`를 통해 설치되는 패키지들은 모두 하위 디렉토리에 저장됩니다. 세부 디렉토리 구성은 아래와 같습니다.

```sh
vcpkg/
├── downloads/       : 패키지 소스 코드 및 관련 파일 다운로드 저장소
├── installed/       : 설치된 패키지 저장소
│   └── x64-windows/ : Windows 64비트용 설치 파일
│       ├── bin/     : DLL 파일
│       ├── include/ : 헤더 파일
│       ├── lib/     : 라이브러리 파일
│       ├── debug/   : 디버그 버전으로 빌드된 DLL 및 라이브러리 파일
│       └── tools/   : 실행 파일 및 관련 도구
├── packages/        : 빌드된 패키지의 임시 저장소
├── buildtrees/      : 패키지 빌드 중간 파일 및 로그 저장소
├── scripts/         : vcpkg 동작에 필요한 스크립트 파일
└── ports/           : 각 패키지의 포트 파일 (빌드 및 설치 방법 정의)
```

glib 라이브러리 기준으로 어떻게 구성되는지 확인해 보겠습니다.

일단 패키지를 설치합니다:

```sh
vcpkg install glib
```

의존성으로 같이 설치되는 다른 패키지들은 제외하고 디렉토리 구성을 확인해 보겠습니다.

```sh
vcpkg
├── buildtrees
│   └── glib
│       ├── src               : 다운로드된 소스 파일의 압축 해제된 디렉토리
│       ├── x64-windows-dbg   : Debug용 빌드 디렉토리
│       ├── x64-windows-rel   : Release용 빌드 디렉토리
│       └── *.log             : 빌드 로그 파일
├── downloads
│   └── glib-2.78.4.tar.xz    : 소스 압축 파일
├── installed
│   └── x64-windows
│       ├── bin               : *.dll, *.pdb
│       ├── debug
│       │   ├── bin           : Debug용으로 빌드된 *.dll, *.pdb
│       │   └── lib           : Debug용으로 빌드된 *.lib
│       │       └── pkgconfig : *.pc
│       ├── include           : *.h
│       ├── lib               : *.lib
│       │   └── pkgconfig     : *.pc
│       ├── share
│       │   └── glib          : copyright 등
│       └── tools
│           └── glib          : 각종 툴(gdbus.exe, ...) 및 *.dll
└── packages
    └── glib_x64-windows
        └── {bin, debug, ...}   : installed에 설치할 파일들
```

glib 포트 파일에 정의된 내용에 따라 소스 압축파일을 다운로드 받아 `downloads` 디렉토리에 저장하고, `buildtrees/glib/src` 디렉토리에 압축을 풉니다. 이후 `buildtrees/glib/x64-windows-dbg` 디렉토리에서 Debug용으로 빌드를 진행하고, `buildtrees/glib/x64-windows-rel` 디렉토리에서 Release용으로 빌드를 진행합니다.

빌드가 끝나면 `packages/glib_x64-windows` 디렉토리에 임시로 설치를 하게 되고, 최종적으로 통합 디렉토리인 `installed/x64-windows` 디렉토리에 복사됩니다.

### vcpkg 특징

## 패키지 만들기

### vcpkg.json

### portfile

## custom registry
