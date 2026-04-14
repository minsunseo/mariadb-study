# 다른 MacBook에서 MariaDB mysqld 빌드 가이드 (오류 방지)

## 사전 준비: Homebrew 패키지 설치

다음 패키지들을 미리 설치하여 빌드 오류를 방지하세요. (Homebrew가 설치되어 있다고 가정)

```bash
# 필수 의존성 설치
brew install pcre2
brew install openssl@3  # 이미 설치되어 있을 수 있음, 확인용

# 선택: PDF 생성용 (필요 시)
brew install pandoc
brew install basictex
```

**참고:**
- `pcre2`: PCRE2 라이브러리 및 헤더 제공 (빌드 시 필수).
- `openssl@3`: OpenSSL 3.x 버전 (macOS 기본 설치와 충돌 방지).
- 설치 후 터미널 재시작 또는 `eval "$(/usr/libexec/path_helper)"` 실행.

## 오류 없는 CMake 구성 및 빌드 단계

모든 명령어는 MariaDB 소스 루트 디렉토리(`/path/to/mariadb-source`)에서 실행하세요. 빌드 디렉토리는 `BUILD`로 가정.

### 1. 빌드 디렉토리 생성 및 초기 CMake 구성
```bash
mkdir BUILD
cd BUILD
cmake .. \
  -DWITH_PCRE=system \
  -DPCRE_INCLUDEDIR=/opt/homebrew/include \
  -DPCRE_LIBRARY_DIRS=/opt/homebrew/lib \
  -DOPENSSL_ROOT_DIR=/opt/homebrew/opt/openssl@3
```

**설명:** PCRE2와 OpenSSL 경로를 명시적으로 지정하여 헤더/라이브러리 찾기 오류 방지.

### 2. CMakeLists.txt 파일 수정 (OpenSSL 경고 억제)
빌드 전에 다음 파일들을 편집하여 OpenSSL 3의 엄격한 캐스트 경고를 억제하세요.

#### `mysys_ssl/CMakeLists.txt` 수정
`${MYSYS_SSL_SOURCES}` 변수 정의 근처에 추가:
```cmake
SET_SOURCE_FILES_PROPERTIES(${MYSYS_SSL_SOURCES} PROPERTIES COMPILE_FLAGS "-Wno-cast-function-type-strict")
```

#### `vio/CMakeLists.txt` 수정
`${VIO_SOURCES}` 변수 정의 근처에 추가:
```cmake
SET_SOURCE_FILES_PROPERTIES(${VIO_SOURCES} PROPERTIES COMPILE_FLAGS "-Wno-cast-function-type-strict")
```

**설명:** OpenSSL 3의 함수 포인터 캐스트 경고를 컴파일러가 무시하도록 설정.

### 3. CMake 재구성 (캐시 클리어 후)
```bash
cmake .. \
  -U 'PCRE_*' \
  -U 'pkgcfg_lib_PCRE_*' \
  -DWITH_PCRE=system \
  -DPCRE_INCLUDEDIR=/opt/homebrew/include \
  -DPCRE_LIBRARY_DIRS=/opt/homebrew/lib \
  -DOPENSSL_ROOT_DIR=/opt/homebrew/opt/openssl@3
```

**설명:** PCRE 관련 캐시를 클리어하고 재구성하여 경로가 올바르게 반영되도록 함.

### 4. mysqld 빌드 실행
```bash
cmake --build . --target mariadbd -- -j$(sysctl -n hw.ncpu)
```

**설명:**
- `mariadbd` 타겟 빌드 (mysqld와 동일).
- `-j$(sysctl -n hw.ncpu)`: CPU 코어 수만큼 병렬 빌드 (속도 향상, 오류 시 `-j1`로 변경).
- 빌드 완료 시 `sql/mariadbd` 실행 파일 생성.

### 5. 빌드 확인
```bash
ls -la sql/mariadbd
file sql/mariadbd
./sql/mariadbd --version
```

**예상 결과:** MariaDB 13.0.1-debug 버전의 50MB 실행 파일.

## 주의사항 및 트러블슈팅
- **macOS 버전 호환성:** Apple Silicon(M1/M2)에서는 arm64 아키텍처 확인.
- **오류 발생 시:** `-j1`로 단일 스레드 빌드 시도.
- **의존성 경로:** Homebrew 경로(`/opt/homebrew`)가 다를 경우 조정.
- **시간:** 빌드에 10-30분 소요될 수 있음.
- **추가 옵션:** 디버그 빌드 외 필요 시 `-DCMAKE_BUILD_TYPE=Release` 추가.

이 가이드를 따르면 이전 오류(OpenSSL 경고, PCRE2 누락)를 방지할 수 있습니다.