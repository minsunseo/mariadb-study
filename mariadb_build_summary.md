# MariaDB 빌드 오류 분석 및 해결 요약

## 오류가 난 원인 정리

빌드 과정에서 발생한 주요 오류들을 분석하면 다음과 같습니다. 각 오류는 macOS 환경에서 MariaDB 13.0.1을 CMake로 빌드하는 과정에서 발생했으며, 주로 외부 라이브러리(특히 OpenSSL과 PCRE2)와의 호환성 문제였습니다.

1. **OpenSSL 3 엄격한 캐스트 경고 오류 (초기 실패)**
   - **원인**: 시스템에 설치된 OpenSSL 3.6.2가 `-Wcast-function-type-strict` 컴파일러 플래그를 엄격하게 적용하여, 함수 포인터 캐스트를 오류로 처리함. 이는 `mysys_ssl/my_md5.cc`와 `vio` 관련 소스에서 발생.
   - **영향**: `mysys_ssl` 라이브러리 컴파일 실패로 빌드 중단.
   - **해결**: CMakeLists.txt 파일에 `-Wno-cast-function-type-strict` 플래그를 추가하여 경고를 억제.

2. **PCRE2 헤더 파일 누락 오류 (후반 실패)**
   - **원인**: PCRE2 라이브러리의 헤더 파일(`pcre2.h`)이 시스템에 설치되지 않아 `sql/item_cmpfunc.cc` 컴파일 시 "file not found" 오류 발생. macOS 기본 설치에는 PCRE2가 포함되지 않음.
   - **영향**: SQL 컴포넌트 컴파일 실패로 빌드 중단.
   - **해결**: Homebrew를 통해 PCRE2 설치 후 CMake 재구성.

3. **기타 잠재적 문제**
   - CMake 캐시 문제: PCRE2 재구성 시 캐시된 값이 업데이트되지 않아 재구성이 필요했음.
   - 빌드 중단: 긴 컴파일 시간으로 인해 타임아웃이나 수동 중단이 발생할 수 있었음.

이 오류들은 주로 macOS/homebrew 환경의 라이브러리 버전 차이와 엄격한 컴파일러 설정에서 비롯되었으며, CMake 구성과 외부 의존성 관리를 통해 해결되었습니다.

## 성공한 명령어 단계별 요약

최종적으로 `mariadbd` 실행 파일을 성공적으로 빌드하기까지의 명령어들을 단계별로 요약합니다. 모든 명령어는 `/Users/sms/work/git_work/server/BUILD` 디렉토리에서 실행되었습니다.

1. **초기 CMake 구성**
   ```
   cmake .. -DWITH_PCRE=system -DPCRE_INCLUDEDIR=/opt/homebrew/include -DPCRE_LIBRARY_DIRS=/opt/homebrew/lib
   ```
   - MariaDB 소스를 CMake로 구성. PCRE2를 시스템 라이브러리로 지정.

2. **OpenSSL 경고 수정 (mysys_ssl용)**
   ```
   SET_SOURCE_FILES_PROPERTIES(${MYSYS_SSL_SOURCES} PROPERTIES COMPILE_FLAGS "-Wno-cast-function-type-strict")
   ```
   - `mysys_ssl/CMakeLists.txt`에 추가: OpenSSL 3의 엄격한 캐스트 경고 억제.

3. **OpenSSL 경고 수정 (vio용)**
   ```
   SET_SOURCE_FILES_PROPERTIES(${VIO_SOURCES} PROPERTIES COMPILE_FLAGS "-Wno-cast-function-type-strict")
   ```
   - `vio/CMakeLists.txt`에 추가: 동일한 경고 억제.

4. **PCRE2 설치**
   ```
   brew install pcre2
   ```
   - Homebrew를 통해 PCRE2 라이브러리와 헤더 설치.

5. **CMake 재구성 (PCRE2 캐시 클리어)**
   ```
   cmake .. -U 'PCRE_*' -U 'pkgcfg_lib_PCRE_*' -DWITH_PCRE=system -DPCRE_INCLUDEDIR=/opt/homebrew/include -DPCRE_LIBRARY_DIRS=/opt/homebrew/lib
   ```
   - PCRE 관련 캐시 제거 후 재구성하여 Homebrew PCRE2 경로 반영.

6. **최종 빌드 실행**
   ```
   cmake --build . --target mariadbd -- -j1
   ```
   - `mariadbd` 타겟을 단일 스레드로 빌드. 모든 컴포넌트(SSL, SQL 등)가 성공적으로 컴파일 및 링크됨.

**결과**: `/Users/sms/work/git_work/server/BUILD/sql/mariadbd`에 50MB 크기의 실행 파일 생성 (MariaDB 13.0.1-debug 버전).