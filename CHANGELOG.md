# Changelog

## [1.0.1](https://github.com/kes158/vitrine/compare/v1.0.1...v1.0.1) (2026-12-12)


### Features

* IPA 빌드 워크플로의 기본 번들 ID를 app.retrine.player로 변경 ([a032e84](https://github.com/kes158/vitrine/commit/a032e84081c12886829de1e3c02088dc4cd8bf9c))
* LiveContainer에서도 Pixie 다운로드·내보내기 사용 ([60cb38e](https://github.com/kes158/vitrine/commit/60cb38e877018c5297209584fc2f94b416b12089))
* Pixie를 빌드 기본값으로 포함 ([3756c61](https://github.com/kes158/vitrine/commit/3756c61e60ca5dafc1b25be47fe6dbedd6e93a23))
* SponsorBlock 종류별 동작·구간 표시·정시 건너뛰기 ([9a4d2db](https://github.com/kes158/vitrine/commit/9a4d2dba08f2e417d9d448192e5130ef9dc35fdb))
* Spotify 9.1.78·9.1.88 지원 종료 ([aa4ccdf](https://github.com/kes158/vitrine/commit/aa4ccdffff33c0d3e288b9001d2bac2bddf7a176))
* 가사 화면 120Hz를 끌 수 있는 옵션 추가 ([247dbeb](https://github.com/kes158/vitrine/commit/247dbeb779f2fc21e30f44e248e8a0ee9f281d6e))
* 모든 곡 가사 가져오기와 로컬 파일 내장 가사 지원 ([a1bf798](https://github.com/kes158/vitrine/commit/a1bf798d9aa1264cccb1f11502c390edc2ea66af))
* 새 디자인 유리 재질·색조·터치 반응과 저장 표시 선택 추가 ([90fc689](https://github.com/kes158/vitrine/commit/90fc68905d7e59ba043c6b2acdb60de1b50a5ea6))
* 새 디자인에서 비디오로 전환 칩을 기본으로 숨김 ([d322721](https://github.com/kes158/vitrine/commit/d32272159994ce3c56e6f32d060337e179d91657))
* 아티스트 Play를 길게 눌러 셔플 재생 ([9d2ebcf](https://github.com/kes158/vitrine/commit/9d2ebcf6be8085d84cb3db6726a5982672378c50))
* 아티스트 페이지 이름을 가운데 정렬 ([e70abd0](https://github.com/kes158/vitrine/commit/e70abd0fc48aa5773d7a40d36b51b9a8652948be))
* 앨범 트랙 번호를 디스크별로 표시 ([89b9c0c](https://github.com/kes158/vitrine/commit/89b9c0cac4e4db112a17567c7af1f0a514e11b4d))
* 움직이는 커버 아래 색과 상단 띠를 Music 앱에 가깝게 ([86d2aac](https://github.com/kes158/vitrine/commit/86d2aacdfb1e877877595e50768a0c85c4a80f35))
* 캐시 자동 정리(Spotify 캐시 한도·커버 클립 300MB) ([ac5b1fe](https://github.com/kes158/vitrine/commit/ac5b1fe8d77764d1e459fe50dcc4530b690681ad))
* 탭 막대가 줄어들면 검색을 미니 플레이어 오른쪽 원에 표시 ([17039e2](https://github.com/kes158/vitrine/commit/17039e260fd668664b322f368d3ea93585557d0e))
* 플레이리스트 헤더 정보 표시 스위치 추가 ([f63e16c](https://github.com/kes158/vitrine/commit/f63e16c041ed78fd0bfd2ec1be25be5fb57da4c5))


### Fixes

* [#151](https://github.com/kes158/vitrine/issues/151) 변경을 따라 CI 하네스 5건 복구 ([f59c9fc](https://github.com/kes158/vitrine/commit/f59c9fcd92b533d5c8c01ff8b4e7e1bcee05edb8))
* 1.2배속 초과 재생 시 믹서 토큰 버킷 제한이 끊김을 유발하지 않도록 보정 ([cfe62ee](https://github.com/kes158/vitrine/commit/cfe62ee9e53f67472a8250a236b10d6642032907))
* Agent 입력 막대가 있어도 가사·대기열 버튼을 제 줄에 ([20e763f](https://github.com/kes158/vitrine/commit/20e763f5bf35d869c122103f801a48f0ee053efd))
* AI DJ 대기열·Let DJ Pick 반영 ([47ea193](https://github.com/kes158/vitrine/commit/47ea1939c7e7b4de39ed4b9a412f0dd0315fadc1))
* AI DJ 옵저버 순서 경합 시 대기열 빈 화면 고착 방지 ([#149](https://github.com/kes158/vitrine/issues/149)) ([58d65b2](https://github.com/kes158/vitrine/commit/58d65b28f476a7d283cc6ab266333faebe2e6727))
* AI DJ 푸터 대기열 스타일 연동 및 재생 스냅샷 표시 ([#149](https://github.com/kes158/vitrine/issues/149)) ([259a1bb](https://github.com/kes158/vitrine/commit/259a1bb65cdcf4ae7c7c1e24ec56190c18b53bf2))
* AI DJ 플레이어 열 때 레이아웃 무한 반복 해소 ([8e399fc](https://github.com/kes158/vitrine/commit/8e399fc924c5a344eab7464fcca3326044410a88))
* AI DJ 형제 플레이어 대기열 전달 및 재생 스냅샷 추가 ([#149](https://github.com/kes158/vitrine/issues/149)) ([833e43c](https://github.com/kes158/vitrine/commit/833e43c5000de68b2ce5b3b926341d182940c715))
* AI DJ를 열 때 빈 대기열의 레이아웃 반복으로 죽던 문제 ([098ddc3](https://github.com/kes158/vitrine/commit/098ddc33bb73ebf3172fe08f2b6caaf96095f44d))
* Apple Music 대기열 드래그·iPad 겹침 수정 및 최근 재생 표시 옵션 추가 ([#76](https://github.com/kes158/vitrine/issues/76)) ([234be40](https://github.com/kes158/vitrine/commit/234be4074ab6aa77255beadcbc9e9a1564960c11))
* Apple Music 대기열의 손잡이 드래그와 AutoMix 토글 상태 동기화 ([#74](https://github.com/kes158/vitrine/issues/74)) ([0370439](https://github.com/kes158/vitrine/commit/037043960f51b4e07d1006ffcfd4cde7b418f568))
* Apple Music이 ' - EP'를 붙인 앨범의 움직이는 커버 찾기 ([664b56c](https://github.com/kes158/vitrine/commit/664b56c70c8639f3a0b58651c04b0337217d0802))
* Apple Music이 ' - Single'을 붙인 싱글의 움직이는 커버 찾기 ([0c2612e](https://github.com/kes158/vitrine/commit/0c2612e761e249fba829cd9ebe63eed9d82a0b77))
* Apple 기기 그림 권한·동시성·Connect 시트·하네스 보완 ([#122](https://github.com/kes158/vitrine/issues/122)) ([adce64c](https://github.com/kes158/vitrine/commit/adce64c3830c164fe5958b883ad5f307eefbbe5f))
* Connect 경로·음량 드래그·시트 가림 경계 조건 보강 ([#131](https://github.com/kes158/vitrine/issues/131)) ([bc70f76](https://github.com/kes158/vitrine/commit/bc70f763e43b34f8077cc4dd6d87a7ee6765e8aa))
* Connect 화면에서 기기 연결이 끊길 때 Spotify의 이전 기기 그림이 잠깐 비치지 않게 함 ([5e60272](https://github.com/kes158/vitrine/commit/5e60272f58b9a85dd12491898c0dcce84df71c40))
* Connect 화면에서 재생 표시를 겹친 뷰마다 따로 세어 기기 그림을 바꾸지 못하던 문제 수정 ([02383ca](https://github.com/kes158/vitrine/commit/02383ca9a62e24980cace7c98d4696ddb3b65e89))
* Connect 화면에서 재생이 멈춰 재생 표시가 없을 때도 기기 그림을 바꾸게 함 ([2c2caf1](https://github.com/kes158/vitrine/commit/2c2caf12c8dce592a6b0298fd2b7d83ad6ef8eab))
* DJ 멘트 아트워크 복구 및 DJ 설정 페이지 분리 ([#169](https://github.com/kes158/vitrine/issues/169)) ([b32adc2](https://github.com/kes158/vitrine/commit/b32adc27eab13995948b312235fbdc3c874d0b5e))
* DJ 이전 곡 복귀 및 대기열 전달·복구 수정 ([#124](https://github.com/kes158/vitrine/issues/124)) ([9a725ff](https://github.com/kes158/vitrine/commit/9a725ff5deda26876e3c11d07a993dac5b2266e3))
* DJ 이전 곡 복귀 후 원곡 건너뜀과 대기열 표시 누락 수정 ([#124](https://github.com/kes158/vitrine/issues/124)) ([0debd67](https://github.com/kes158/vitrine/commit/0debd676fdc754cc3f7a59ce65abaf504d9989bf))
* DJ 큐 훅이 일반 Spotify 큐의 곡 재정렬을 막는 문제 수정 ([#125](https://github.com/kes158/vitrine/issues/125)) ([687e80e](https://github.com/kes158/vitrine/commit/687e80e2d75aa335d4a1f59339200d142b9886d2))
* explicit·clean 쌍 앨범의 애니메이션 커버 누락 수정 ([#133](https://github.com/kes158/vitrine/issues/133)) ([5ad0c92](https://github.com/kes158/vitrine/commit/5ad0c9218a39eef061f8a81d5f918f541fe3188f))
* extract-flags 임시 바이너리 디렉터리 누수 제거 ([3053c90](https://github.com/kes158/vitrine/commit/3053c9048185364a3f3c3bcb2f64205664402e87))
* field-check.sh의 모든 바이너리를 .app 번들로 통일 ([04cc237](https://github.com/kes158/vitrine/commit/04cc23760ea6ef2df36d1d8e904d75af814210ba))
* floating-pills-check.sh의 삼중 따옴표 제거로 하네스 계획 감사 복구 ([4b78388](https://github.com/kes158/vitrine/commit/4b78388162a5dc4135b3049a6a84724e9c4fc554))
* Fluid 네모 조각 없애고 클립 없는 곡 배경 멈춤 추가 ([#66](https://github.com/kes158/vitrine/issues/66)) ([4d60954](https://github.com/kes158/vitrine/commit/4d609543ee3545a422c0a3f1587bd7226c053c52))
* Fluid 배경의 visibleRect를 렌더 영역에 맞춰 잘림 수정 ([#106](https://github.com/kes158/vitrine/issues/106)) ([#110](https://github.com/kes158/vitrine/issues/110)) ([219308e](https://github.com/kes158/vitrine/commit/219308e1d52e52b53f51f1e09c5ffe2e7f89d0f6))
* iOS 16 모드 설정 진입 시 클래스 이름 조회 크래시 수정 ([#120](https://github.com/kes158/vitrine/issues/120)) ([610d7c5](https://github.com/kes158/vitrine/commit/610d7c52a5b7045b19ed39226f5493c6c5b1fb9e))
* iOS 18 네비게이션 바 클래스·뒤로가기 및 아티스트 좋아요 클리핑 수정 ([#142](https://github.com/kes158/vitrine/issues/142)) ([8d04ba4](https://github.com/kes158/vitrine/commit/8d04ba41572cf29b0c736fd59ab52794521b28bb))
* iOS 26 미만 Home 피드 inset 계산에 UIKit 자동 조정 반영 ([3450ea1](https://github.com/kes158/vitrine/commit/3450ea14086b08f39107d9a9b92bc43f45ff1ac4))
* iOS 26 미만 Legacy Glass 컨트롤·알림·시트·드롭다운 메뉴 추가 ([#136](https://github.com/kes158/vitrine/issues/136)) ([5dd971c](https://github.com/kes158/vitrine/commit/5dd971c39bf6bd879b1779c00517f25c3e57941c))
* iOS 26 미만 Legacy Glass 탭바 2.0과 미니플레이어 모프 전환 추가 ([#136](https://github.com/kes158/vitrine/issues/136)) ([c3ed4bd](https://github.com/kes158/vitrine/commit/c3ed4bd5d72cca8bfb0e82232e921f1a8b31587d))
* iOS 26 미만 Legacy Glass 헤더·보조 페이지 및 Home 레이아웃 안전성 개선 ([#136](https://github.com/kes158/vitrine/issues/136)) ([5cde946](https://github.com/kes158/vitrine/commit/5cde9469a7609bd41f6acc05a82ec0b424b8ed29))
* iOS 26 미만 Legacy Liquid Glass 기반과 시작·백업 복구 추가 ([#136](https://github.com/kes158/vitrine/issues/136)) ([6f2dd18](https://github.com/kes158/vitrine/commit/6f2dd1861101f9f8c5459589b4572e6f2695c903))
* iOS 26 미만 레거시 글래스 제목 가림과 뒤로 버튼 타원 깨짐 수정 ([#142](https://github.com/kes158/vitrine/issues/142)) ([6c27f91](https://github.com/kes158/vitrine/commit/6c27f91e62dff332c34ea1e35f13eec81c5614b4))
* IPA 빌드가 macOS 러너를 못 받으면 Intel 러너로 다시 빌드 ([#69](https://github.com/kes158/vitrine/issues/69)) ([f4bf885](https://github.com/kes158/vitrine/commit/f4bf8857a1113c50369098823cefaa452b263381))
* iPad 재설계 화면에서 상단 ⋯ 버튼을 뒤로가기와 같은 높이로 ([5d94f86](https://github.com/kes158/vitrine/commit/5d94f86e441a66fbb6e356a3b178c6934da48a4c))
* iPad 창을 줄일 때 가사 커버가 헤더에 가려지지 않게 ([654271b](https://github.com/kes158/vitrine/commit/654271bf554b1c4dedac767f6f3dbd6216e8b9ab))
* iPad 탭 막대 아래 검은 띠와 잘린 탭 이름 수정 ([8384c0c](https://github.com/kes158/vitrine/commit/8384c0c37505bab782f18e30c1fe3addae11fa95))
* iPad 플레이어 패널을 여닫을 때 탭 막대 페이드 경계 없애기 ([#63](https://github.com/kes158/vitrine/issues/63)) ([e6d303c](https://github.com/kes158/vitrine/commit/e6d303c325047de768ac4c240b86474ba3f2ad7c))
* iPad 플레이어 확대 시 카드 높이 유지로 검은 지연 단축 ([#98](https://github.com/kes158/vitrine/issues/98)) ([#103](https://github.com/kes158/vitrine/issues/103)) ([1bf65be](https://github.com/kes158/vitrine/commit/1bf65be2183fba3e8a245b08ad71e55716955415))
* iPad을 돌리면 홈 머리 버튼이 아바타를 따라가지 않던 문제 ([66dfc1b](https://github.com/kes158/vitrine/commit/66dfc1b0144440433e161a2172f7e004a90e6a68))
* Live Activity 반복 전환에 Spotify 통합 옵션 요청을 사용 ([e214674](https://github.com/kes158/vitrine/commit/e21467414045ae577c0dd8b3b166e3a821b6b056))
* Live Activity 유휴 보고 재틱 방지 및 대기열 표시 메타데이터 비교 보완 ([5ec9ef8](https://github.com/kes158/vitrine/commit/5ec9ef80fd6b7dbf9f355dfe817e822452ff14c8))
* Live Activity가 변경 없는 플레이어 보고에 재실행되지 않도록 필터링 ([011538b](https://github.com/kes158/vitrine/commit/011538b6237c061fd4c686e0990bfa040be7346c))
* LiveContainer에서 Pixie가 재생을 막던 문제 ([f2ed4b5](https://github.com/kes158/vitrine/commit/f2ed4b5f44bff4943551a11bd9f7be0db23348b1))
* lyric preview margin 하네스의 가림 상태 선언 추출 ([c39f295](https://github.com/kes158/vitrine/commit/c39f2953f3cec4439ef5842dd3b683d0b1faf75c))
* Nebula 비주얼라이저 강도 조절 추가 ([#88](https://github.com/kes158/vitrine/issues/88)) ([20e0d07](https://github.com/kes158/vitrine/commit/20e0d07e2db437e89d1c441f2eb5f9622cdf5c02))
* NetEase·QQ Music 가사 검색·조회 오류 수정 ([#126](https://github.com/kes158/vitrine/issues/126)) ([0dabe8b](https://github.com/kes158/vitrine/commit/0dabe8ba454aa15af727999bf40bca5dc8912f83))
* Pixie 다운로드 곡의 오프라인 가사 저장을 추가 ([bed5796](https://github.com/kes158/vitrine/commit/bed5796142255907034c66e3cbcc53a21a4877bb))
* Pixie 레이아웃 가드 길이 검증 및 단위 테스트 추가 ([#169](https://github.com/kes158/vitrine/issues/169)) ([ced4709](https://github.com/kes158/vitrine/commit/ced4709c8b94abc13d0184620fc5c56b555f041c))
* Pixie 삭제 실패 안내를 개수와 이유로 요약 ([ac8f44e](https://github.com/kes158/vitrine/commit/ac8f44e21a1461a1a754a718dd2cdceab83bd4db))
* Pixie 오프라인 가사 삭제 검증에서 컬렉션 단위 중단을 제거 ([62be844](https://github.com/kes158/vitrine/commit/62be8448fa42f84c1228d90639a7323ce8a1001e))
* Pixie 오프라인 가사 삭제 세대를 요청 시점 기준으로 고정 ([b8a7630](https://github.com/kes158/vitrine/commit/b8a76309542237ae08758e9c6c546628a570ba1c))
* Pixie 오프라인 가사의 삭제 검증·세대 무효화·잠금 재개를 보강 ([ef2e651](https://github.com/kes158/vitrine/commit/ef2e6515d747c0ac718f5eca4171e669e049b41c))
* Pixie 패치가 실행 메모리 밖 패딩을 쓰지 않게 하기 ([a776af5](https://github.com/kes158/vitrine/commit/a776af56d4583f75fc8c84940539007d1af702f0))
* Pixie 화면 이동 충돌을 막고 지원 로그에서 기기 정보 빼기 ([182bb5d](https://github.com/kes158/vitrine/commit/182bb5d4e3e82d1c9e910011ebcc06c47d65584f))
* Pixie로 받은 곡의 가사를 오프라인용으로 저장 ([967aec7](https://github.com/kes158/vitrine/commit/967aec7dc65b812e802f6cfff4fc61cd90a7dde2))
* Premium 재생목록의 칩 줄이 곡 제목 위에 겹치던 문제 수정 ([6330524](https://github.com/kes158/vitrine/commit/63305246f2e3da47ae9f11b183fa5b7cdfe8931c))
* QQ·NetEase 가사, 플레이어 메뉴 아이콘, 설정 지연 수정 ([#145](https://github.com/kes158/vitrine/issues/145)) ([33b48dc](https://github.com/kes158/vitrine/commit/33b48dc3abe56f3dc4f9694b320da0c0eaf8815f))
* Redesign 가사를 줄별로 고쳐 저장 ([#164](https://github.com/kes158/vitrine/issues/164)) ([b19e055](https://github.com/kes158/vitrine/commit/b19e0553f3bc28701e8c2a10d11b96a2bb7c1939))
* Redesigned 설정 검색창을 아래로 당겨 열도록 변경 ([#101](https://github.com/kes158/vitrine/issues/101)) ([#102](https://github.com/kes158/vitrine/issues/102)) ([eb2da95](https://github.com/kes158/vitrine/commit/eb2da955e744e895bd6803856f8095801a84a5ad))
* RTL 언어와 큰 글자 크기에서 설정·Sing·Recap·투어 배치 수정 ([8a7b1e5](https://github.com/kes158/vitrine/commit/8a7b1e592d67343d6fda070f78882432e15f2c37))
* RTL에서 모드 설정 색상 견본 행 순서 수정 ([6c2910b](https://github.com/kes158/vitrine/commit/6c2910bb62a5311494b09bf15cf0e1df84233d73))
* Safari 확장의 링크 지원과 1회 자동 열기 보완 ([#100](https://github.com/kes158/vitrine/issues/100)) ([38ccf58](https://github.com/kes158/vitrine/commit/38ccf5882d79e451780fea4686b52a8825544aec))
* Safari에서 Spotify 링크를 Retrine으로 여는 확장 추가 ([#100](https://github.com/kes158/vitrine/issues/100)) ([b67c53c](https://github.com/kes158/vitrine/commit/b67c53c8899388e690df522c527f89caff0b6703))
* Spotify 9.2.0에서 Pixie 오디오 내보내기 복호화 키 캡처 복구 ([6748d16](https://github.com/kes158/vitrine/commit/6748d162ab65298492272373f6682295cdf6408e))
* Spotify 9.2.2를 Pixie 없이 지원 ([d7d70e2](https://github.com/kes158/vitrine/commit/d7d70e25a10e6020e21b2f552556dd803c700398))
* Spotify 9.2.2에서도 Pixie 다운로드 허용 ([5b07970](https://github.com/kes158/vitrine/commit/5b07970c0737d563507e17e5cfd5be89993b3091))
* Spotify 9.2.2에서도 크레딧 카드 숨기기 ([407e067](https://github.com/kes158/vitrine/commit/407e0677db1beeea76fa5d6d681dc502cc353c10))
* Spotify 9.2.4 WireGuard 타깃 허용 및 검증 반영 ([d961293](https://github.com/kes158/vitrine/commit/d9612932d91352aec04c55521a99f5ac53183f21))
* Spotify 9.2.4 호환·광고·업셀·SongDNA·뮤직비디오 반영 ([4cfffcb](https://github.com/kes158/vitrine/commit/4cfffcb73af32dc392d8b7c9a15660c11369d76c))
* Spotify 9.2.4·9.2.6 호환성 및 플래그 추출기 보정 ([#169](https://github.com/kes158/vitrine/issues/169)) ([ae2e55a](https://github.com/kes158/vitrine/commit/ae2e55a786ff36b7c5a4df25a7965c4bbfd2626c))
* Spotify 내부 구조가 바뀌어도 충돌하지 않게 보호 ([42d7665](https://github.com/kes158/vitrine/commit/42d7665bf31a892468cd58ceccafb48c43f6ecc2))
* Spotify 파일 이동에도 비공개 클래스를 찾고 9.2.0 로컬 재생 허용 ([a5dd8ab](https://github.com/kes158/vitrine/commit/a5dd8ab16307f97e648993acbc9e043cbe8625b0))
* state.reverse 시간순·되감기 경합·재읽기 상한 보완 ([#123](https://github.com/kes158/vitrine/issues/123)) ([08b744a](https://github.com/kes158/vitrine/commit/08b744a7ff4968eb3f594958cc0ad8d20d057d5d))
* TTML 크기 제한·모션 임시 파일 정리·잠금화면 반복 비용 수정 ([1a57904](https://github.com/kes158/vitrine/commit/1a579042658d18ccb402b238fee3cc64cb3114bb))
* WireGuard 시작 실패 복구와 연결·다이얼 시간 제한 수정 ([cd8c0eb](https://github.com/kes158/vitrine/commit/cd8c0ebb8e439fbbf65d62a8f605dcbfd5996087))
* WireGuard 유휴 연결 절단과 리스너 복구 회귀 수정 ([c4fa499](https://github.com/kes158/vitrine/commit/c4fa49985c63877628963bb564df00c420b59c70))
* 가로 가사 종료 시 컨트롤러를 해제하고 다운로드 회전 주사율을 제한 ([ca0d452](https://github.com/kes158/vitrine/commit/ca0d4524cd3c4f8de8f1c4c7176e08264862b42d))
* 가로 플레이어가 덮은 세로 플레이어의 배경·클립·시각화 정지 ([#115](https://github.com/kes158/vitrine/issues/115)) ([#119](https://github.com/kes158/vitrine/issues/119)) ([0b56825](https://github.com/kes158/vitrine/commit/0b568256feff4444d8324c68e50cf5be12a1b8ff))
* 가로·와이드 가사 오프라인 전환과 커버 공간 보완 ([f2f9609](https://github.com/kes158/vitrine/commit/f2f96091c2d40db94bead2b87c4bf29d896205d8))
* 가사 50ms 흔들림·마퀴 위상·App Group 실패 처리 정리 ([#151](https://github.com/kes158/vitrine/issues/151)) ([d6ca572](https://github.com/kes158/vitrine/commit/d6ca572d7d2185f86d5f59fdecf2b30ade7f1659))
* 가사 미리보기 탭이 커버 뷰어를 열던 문제 수정 ([b1fbf7a](https://github.com/kes158/vitrine/commit/b1fbf7a319a7cfbc09551741b42df4428720840f))
* 가사 삭제 직후 다시 켜기와 재생 저장 공간 확보 보완 ([f2a642a](https://github.com/kes158/vitrine/commit/f2a642a896fcbda74406d28fac26c001de4daf39))
* 가사 스타일 설정에서 프리셋이 한 박자 늦게 들어오던 문제 ([61be643](https://github.com/kes158/vitrine/commit/61be6430849e96b41125c1e25199cb83483511cb))
* 가사 열기 전환 중 레이아웃 재진입으로 애니메이션이 건너뛰던 문제 수정 ([#104](https://github.com/kes158/vitrine/issues/104)) ([#109](https://github.com/kes158/vitrine/issues/109)) ([b3508fe](https://github.com/kes158/vitrine/commit/b3508fe26aee2481687f27f152c37a6f706add7d))
* 가사 컨트롤 숨김 시 하단 탭이 탐색 대신 컨트롤을 복귀하도록 수정 ([#112](https://github.com/kes158/vitrine/issues/112)) ([#114](https://github.com/kes158/vitrine/issues/114)) ([a173722](https://github.com/kes158/vitrine/commit/a17372205ea1f7870e02e09ae474ff5ec2382e79))
* 가사 한 줄이 꺼지면 커버를 제 크기로 표시 ([22e1844](https://github.com/kes158/vitrine/commit/22e1844082fb6204383503b1d40eb4f3d15252f1))
* 가사 한 줄이 비디오로 전환 칩과 겹치지 않게 배치 ([d322721](https://github.com/kes158/vitrine/commit/d32272159994ce3c56e6f32d060337e179d91657))
* 가사 화면 꺼짐 방지 재고정 및 설정 검색 진입 시 New 배지 해제 ([25dfe23](https://github.com/kes158/vitrine/commit/25dfe23b5c71dedf0aac8f16c3b22ec8013da589))
* 가사 화면의 번역·탭·여백 결함 수정 ([c5a523f](https://github.com/kes158/vitrine/commit/c5a523f38da910a13978b78d701ee9a1aadcb0d7))
* 가사 화면의 임시 가림이 커버 자리 판단을 바꾸지 않도록 ([f97748c](https://github.com/kes158/vitrine/commit/f97748c9b998491ff3cfe33cf73cfb6352606f7e))
* 가사·대기열 전환을 순차 페이드로, 헤더 위치 조정 ([#95](https://github.com/kes158/vitrine/issues/95)) ([b7505a0](https://github.com/kes158/vitrine/commit/b7505a0611534c88db648d0e1060f964d4ad1ce5))
* 가사를 닫을 때 커버가 제 크기로 돌아오도록 ([f03f361](https://github.com/kes158/vitrine/commit/f03f361a1a085e1e4508b0cf57243ca9f9ef0afe))
* 개발 빌드의 폰 드라이버 토큰을 키체인에 저장 ([96d42c8](https://github.com/kes158/vitrine/commit/96d42c8e1f7e0b1c0ed91146da8780b45ad51668))
* 검색 추천어가 보일 때도 상위 결과 색상 적용 ([#153](https://github.com/kes158/vitrine/issues/153)) ([1da0dcb](https://github.com/kes158/vitrine/commit/1da0dcb89af151ea9423584c8b5dbed43e9fc763))
* 계정 설정 요금제 라벨 커스텀·숨김 옵션 추가 ([#162](https://github.com/kes158/vitrine/issues/162)) ([4d7c48f](https://github.com/kes158/vitrine/commit/4d7c48fab7000fde1af7b419838c58b39995dca1))
* 곡 끝에서 재생 바가 멈추던 문제 수정 ([#96](https://github.com/kes158/vitrine/issues/96)) ([9875c2c](https://github.com/kes158/vitrine/commit/9875c2c519886a5d748fe690a7e1365e6b28a345))
* 곡 제목 간단히·번역을 미니 플레이어에도 적용 ([f8f1d35](https://github.com/kes158/vitrine/commit/f8f1d35708006e93b602ea29f8570cd0169168c8))
* 곡을 넘길 때 플레이어 커버·제목 줄·음량 바가 어긋나던 문제 수정 ([06d3ac9](https://github.com/kes158/vitrine/commit/06d3ac9236e89c99608f5e38af29779d590a83fe))
* 관성 스크롤 중 탭 페이지로 옮겨진 목록도 탭 막대를 줄임 ([ac5f9fb](https://github.com/kes158/vitrine/commit/ac5f9fbe2eead3f549114e41c465b2254218b40c))
* 글꼴 가져오기 선택 창을 복사 모드로 전환해 파일 전달 호환성 개선 ([#142](https://github.com/kes158/vitrine/issues/142)) ([3c35bef](https://github.com/kes158/vitrine/commit/3c35bef4d8da5ec465db8c21b17a33d539e9f9bb))
* 글꼴 가져오기에서 선택 창 닫힘과 알림 표시 순서 수정 ([#142](https://github.com/kes158/vitrine/issues/142)) ([e7819ee](https://github.com/kes158/vitrine/commit/e7819ee93213297730e6580ee53d8c3d08f02217))
* 꺼진 오디오 경로·중복 출력 감시·무손실 무음 진입 정리 ([#151](https://github.com/kes158/vitrine/issues/151)) ([7cadf89](https://github.com/kes158/vitrine/commit/7cadf89fae687911c482660ec9a35fac47c110a3))
* 닫기 드래그·재조회·Visualizer 전환 시 플레이어 배경 깜빡임과 사라짐 수정 ([9f31efd](https://github.com/kes158/vitrine/commit/9f31efd57eafaeea15100882482b41bc1eabc5ef))
* 대기열 곡 이동 후 멈춤 진단 로그 추가 ([#87](https://github.com/kes158/vitrine/issues/87)) ([d2d447b](https://github.com/kes158/vitrine/commit/d2d447b4d9dcd3f25547a505867bec768c775528))
* 대기열 곡 이동 후 목록이 비어 보이는 문제 수정 ([#87](https://github.com/kes158/vitrine/issues/87)) ([20b1929](https://github.com/kes158/vitrine/commit/20b1929d874dbe3b115bd0211fc6c7e2e5350da0))
* 대기열 맨 위에서 당길 때 플레이어가 내려가는 문제 수정 ([#93](https://github.com/kes158/vitrine/issues/93)) ([d4556ac](https://github.com/kes158/vitrine/commit/d4556ac9bf07959d6c0061219367f27cd2e8c688))
* 대기열 손잡이를 당겨도 플레이어가 닫히지 않게 ([#87](https://github.com/kes158/vitrine/issues/87)) ([768fb7b](https://github.com/kes158/vitrine/commit/768fb7b0080cb24fbbb1bba3ca79342a420d84e0))
* 대기열 커버·제목 설정·앨범 커버의 갱신 누락 수정 ([9e4998e](https://github.com/kes158/vitrine/commit/9e4998e114fa520d5c3f63f2b1378424559136ce))
* 라이브러리에 없는 앨범도 Pixie로 다운로드되게 ([2d6cb80](https://github.com/kes158/vitrine/commit/2d6cb8048551bee3a26c876a9a456139e3216e06))
* 라이트 모드에서 Retrine 알림과 시트가 밝게 뜨는 문제 수정 ([4073088](https://github.com/kes158/vitrine/commit/40730888c74a02e6031a52b4bacf8b6f61611644))
* 레거시 글래스 시트·미니 플레이어 진행선·플레이리스트 칩 보정 ([#169](https://github.com/kes158/vitrine/issues/169)) ([fded22b](https://github.com/kes158/vitrine/commit/fded22b73e2450b00ca3a3055d5d785063a55dea))
* 레거시 드롭다운 라이브 행 전환 및 라이브러리 생성 직접 열기 ([#169](https://github.com/kes158/vitrine/issues/169)) ([39c8dc3](https://github.com/kes158/vitrine/commit/39c8dc314f8b730a84158b3f86cc2b77fbdbabd2))
* 레이어 훅·Connect·머리 제스처·폰트의 스레드 경쟁 수정 ([4d47d63](https://github.com/kes158/vitrine/commit/4d47d631e7191d78044128616f313e17d20eb0b6))
* 로드된 앨범 트랙 행에서 반복 아티스트 이름이 숨겨지지 않던 문제 수정 ([#108](https://github.com/kes158/vitrine/issues/108)) ([#113](https://github.com/kes158/vitrine/issues/113)) ([4713794](https://github.com/kes158/vitrine/commit/4713794bdfc8f8cf0b6ab51b46c3d2e2771d0f0e))
* 리디자인 유해 콘텐츠 배지 스타일 선택 및 Live Activity E 배지 추가 ([#84](https://github.com/kes158/vitrine/issues/84)) ([113ca2e](https://github.com/kes158/vitrine/commit/113ca2e91175e2ab96bf81ae2ea5b43d9616b0d8))
* 리디자인 플레이어에 배경·비주얼라이저 통합 시트 추가 ([190913e](https://github.com/kes158/vitrine/commit/190913e709cb76ff23e30f973c3239cd783859a7))
* 리디자인 플레이어에 회전 CD 커버 스타일 추가 ([a2a6a8a](https://github.com/kes158/vitrine/commit/a2a6a8a2d646698f92bd2fb2811efd2b46fb2ca5))
* 릴리스에서 진단 서버를 빼고 링크·로그·입력 검사 보강 ([22fb020](https://github.com/kes158/vitrine/commit/22fb020be76793ca9d3bd92e028998ed7d8f381f))
* 메뉴·헤더 묶음·검색 카메라·Library 만들기·엔티티 정렬·Friday 링 반영 ([d15555a](https://github.com/kes158/vitrine/commit/d15555a007c6c0bc3b1503904d94201606487c38))
* 모드 전환·가사 열림 중 가림 상태 및 플로팅 페이드 동기화 보강 ([4b8daaf](https://github.com/kes158/vitrine/commit/4b8daaf5f36fc238d24f6bdbbdc98c975b304f70))
* 모션 아트워크 하단 거울 연장 배율을 높여 뒤집힘 윤곽 제거 ([#82](https://github.com/kes158/vitrine/issues/82)) ([28684b4](https://github.com/kes158/vitrine/commit/28684b4908fbf00769241252d8a36d351277ae2f))
* 모션 위 가사 클립 교체와 할당 실패 처리 수정 ([b32ee6f](https://github.com/kes158/vitrine/commit/b32ee6f91163b2b426656843f2cfe55e81e9c3fc))
* 모션 커버 카탈로그의 다중 에디션·트랙 수 매칭 보강 ([8a8e6a4](https://github.com/kes158/vitrine/commit/8a8e6a46e7c51dc5b0d849fff1213276615b1c34))
* 목록과 대기열의 재생 중 막대 표시 추가 ([caecde2](https://github.com/kes158/vitrine/commit/caecde208c38ee1873b698576d73661f22f5874e))
* 목록과 재생 화면에도 고른 앨범 커버 표시 ([942e471](https://github.com/kes158/vitrine/commit/942e47158eabfc63e055ac32c6e0c6f719499d23))
* 미니 플레이어 아티스트 표시 선택 추가 ([3197210](https://github.com/kes158/vitrine/commit/3197210e3145c68d2f57efca91c77108ec045c00))
* 미니 플레이어 축소와 Spotify Mix 글꼴 미적용 수정 ([#107](https://github.com/kes158/vitrine/issues/107)) ([#111](https://github.com/kes158/vitrine/issues/111)) ([fe8279f](https://github.com/kes158/vitrine/commit/fe8279f7819a9f4e8599b87e5957f8e8f597c3b0))
* 믹스 전환 중 이전 앨범 아트워크가 다시 나타나는 문제 수정 ([#91](https://github.com/kes158/vitrine/issues/91)) ([ca93757](https://github.com/kes158/vitrine/commit/ca93757c0c7c517bd9dc05d469197b7fd25c65c8))
* 발열 무시를 켠 Visualizer 대체 화면이 과열 때 사라지지 않게 ([d14c165](https://github.com/kes158/vitrine/commit/d14c16574ff577aca00f311945957e10805f7e00))
* 밝은 배경 음질 팝오버 유리·재생 바 세로 고정·음량 바 캡슐 잘림 수정 ([2d4daab](https://github.com/kes158/vitrine/commit/2d4daabe42e4a77569933882e2bc4a0b01c6147e))
* 배경 색 읽기마다 진행 막대를 다시 배치하지 않기 ([8f74555](https://github.com/kes158/vitrine/commit/8f745551695aeabef37c33c3e71cbe41bf97e902))
* 배속·피치 기억 타일·DJ 동작 검색·b18 기능 문서 반영 ([8250d62](https://github.com/kes158/vitrine/commit/8250d62ffd7e4f34c7995b0e9446550e4628bf32))
* 백그라운드 가사 단어 싱크 재조회 및 설정 미리보기 활성 차단 ([#147](https://github.com/kes158/vitrine/issues/147)) ([cb3cac0](https://github.com/kes158/vitrine/commit/cb3cac0076b542b17f094bf57d14e2b01620c07f))
* 백그라운드 가사 조회·단절 재시도·취소·429 격리 정리 ([#151](https://github.com/kes158/vitrine/issues/151)) ([cc9f49e](https://github.com/kes158/vitrine/commit/cc9f49e0938525f0025e7d3b38b944b1435b601b))
* 백그라운드 오디오·네트워크·플레이어 UI 비활성 작업 절감 ([#146](https://github.com/kes158/vitrine/issues/146)) ([6bc1150](https://github.com/kes158/vitrine/commit/6bc1150bbb6dc266c44386d9014cea92b32a4e98))
* 백그라운드 재생 시 가사·방향 센서·재생 횟수·리포트 유휴 작업 축소 ([#144](https://github.com/kes158/vitrine/issues/144)) ([64adb3d](https://github.com/kes158/vitrine/commit/64adb3ddf582aa88016f57917d6e0e23e13d7d09))
* 백그라운드에서 모든 트랙 가사 훅 유휴 작업 중단 ([#157](https://github.com/kes158/vitrine/issues/157)) ([5c42d26](https://github.com/kes158/vitrine/commit/5c42d265920486bb1f1e81e6fb46cef69d369ed6))
* 백업에서 WireGuard 설정 제외와 확장·SponsorBlock 메모리 안정성 수정 ([3d91c93](https://github.com/kes158/vitrine/commit/3d91c93487e1844948e9a0bea459a29c8dd10d03))
* 번역 저장소·WireGuard 리스너·광고 차단 재생·빌드 스크립트 안정성 수정 ([0bc46ef](https://github.com/kes158/vitrine/commit/0bc46ef9f4516157d0eed1edb848a61053c103fa))
* 별 모양 추가 버튼을 켜면 설정 미리보기에도 별 표시 ([d91e94d](https://github.com/kes158/vitrine/commit/d91e94da8e89c7e54251e8a494cf1c5a2dc7f799))
* 별 모양 추가 버튼을 켜면 제목 옆에 별 표시 ([a7c1fae](https://github.com/kes158/vitrine/commit/a7c1faeb4ab3f88b28b014a9514d00ee9c2562b7))
* 보안·개인정보 감사 P0 항목 수정 ([8f0129a](https://github.com/kes158/vitrine/commit/8f0129ade93a86e5a5f3c66da26f024c92861cc5))
* 볼륨을 끄면 커버 아래 틈, DJ 버튼과 가사 머리 겹침 ([#71](https://github.com/kes158/vitrine/issues/71)) ([64275d8](https://github.com/kes158/vitrine/commit/64275d88308490cb382f70e27926ceb54cb835eb))
* 비활성 중 Spotify 가사 시계·가사 레이아웃 정지 ([#151](https://github.com/kes158/vitrine/issues/151)) ([f7432bc](https://github.com/kes158/vitrine/commit/f7432bcb58d40b814f13fa5547778b410ea730d3))
* 비활성·숨김 상태의 Fluid·배경 커버 전처리 보류 ([#79](https://github.com/kes158/vitrine/issues/79)) ([2568d9e](https://github.com/kes158/vitrine/commit/2568d9e69c7a82570c4342e96baa00e4695c5589))
* 사용이 꺼진 Pixie 대상은 어떤 빌드에도 넘기지 않기 ([bc228b6](https://github.com/kes158/vitrine/commit/bc228b6b90d50acc7a42bb00f47ed79e75a4da27))
* 새 디자인 레이어 훅 스레드 가드와 비활성 Fluid 배경 수정 ([1e0b6ee](https://github.com/kes158/vitrine/commit/1e0b6eea4214db5f1342a74d2d218b401135778d))
* 새 디자인 숨은 플레이어 GPU 작업·유리·앨범 노트 수정 ([0493378](https://github.com/kes158/vitrine/commit/0493378e257382bb841e2eedf02040df860a2fd3))
* 새 디자인 저장 표시·가사 카드·가사 버튼 유리 안정성 수정 ([1c20299](https://github.com/kes158/vitrine/commit/1c202995b9fbbb47efb22806d3c10fa3996e6598))
* 새 디자인 플레이어·Fluid·가사·재생목록을 Apple Music 방식으로 ([#64](https://github.com/kes158/vitrine/issues/64)) ([48f6a0a](https://github.com/kes158/vitrine/commit/48f6a0a720722b9c0c360c3eb6644fb37eb3d288))
* 설정 가져오기에서 파일 선택 뒤 반응이 없던 문제 ([#75](https://github.com/kes158/vitrine/issues/75)) ([21dac9f](https://github.com/kes158/vitrine/commit/21dac9fcb7b77712ca3640f0e1b092f28280e8e1))
* 설정 가져오기에서 파일을 골라도 반응이 없던 문제 ([#94](https://github.com/kes158/vitrine/issues/94)) ([6e610b8](https://github.com/kes158/vitrine/commit/6e610b8b0dc0314494e432a7e3511ac6c2f1cdbd))
* 설정 개편 남은 정리와 WireGuard 설정 검색 추가 ([8c3fae1](https://github.com/kes158/vitrine/commit/8c3fae11b051d8e77307eb09f97b4bffc60cb0f6))
* 설정 검색 기록과 번역 설정의 개편 후속 정리 ([0a98534](https://github.com/kes158/vitrine/commit/0a985347d2ee0365ae4eb2a2be9cd71f9e82d315))
* 설정 백업에 오디오 프리셋 포함 ([9f9c166](https://github.com/kes158/vitrine/commit/9f9c166df42938bdf245749d2750d2d63e374568))
* 설정 의존 행·경로 문구·백업 제외 정리 ([1aca697](https://github.com/kes158/vitrine/commit/1aca697cefb9296c45290c2abfcb1a2fdd71953c))
* 설정 첫 화면을 목적별 여섯 구역으로 정리 ([9af6032](https://github.com/kes158/vitrine/commit/9af6032c9afb18a1b28c4390245170118e3cdd33))
* 설정 페이지 안의 중복과 오배치 정리 ([cb9e731](https://github.com/kes158/vitrine/commit/cb9e7319db0c427ee47090796475976e2eabb9e8))
* 설정·진단·공용 유틸의 감사 지적 수정 ([ce4c44a](https://github.com/kes158/vitrine/commit/ce4c44a9ae215d77a88aa40329b00f7abc17e227))
* 숨은 대기열에 늦게 온 곡 이동 무시 ([#87](https://github.com/kes158/vitrine/issues/87)) ([6395e5e](https://github.com/kes158/vitrine/commit/6395e5e6f0933df7f43932530e1ccc91c932ead3))
* 시뮬레이터 테스트 음소거용 driver gain 명령을 추가 ([24bdf0a](https://github.com/kes158/vitrine/commit/24bdf0a9b9f6ccaec5e7b915b1501082ad2ec9a1))
* 시작 정리가 실패하면 가져오기 임시 폴더 정리를 다시 시도 ([5ad1a8d](https://github.com/kes158/vitrine/commit/5ad1a8dfbbe12c68292baccf39526fda21d95706))
* 아트워크·애니메이션 커버 조회·매칭·복구 안정성 개선 ([94f93b8](https://github.com/kes158/vitrine/commit/94f93b87052b599aa493a035862302a03c564f0d))
* 아티스트 로고 읽기 격리 회귀 및 CI 하네스 5건 수정 ([396f05c](https://github.com/kes158/vitrine/commit/396f05c439db00b52d4d7ee704a4548c321ecc0a))
* 아티스트 사진과 이름 사이 공간 확보 ([#165](https://github.com/kes158/vitrine/issues/165)) ([460dc20](https://github.com/kes158/vitrine/commit/460dc20cea5dc65a32c5a1fde34f6e9340284d21))
* 아티스트 월별 리스너를 정보 섹션 설정에서 첫 화면부터 숨김 ([0c24b60](https://github.com/kes158/vitrine/commit/0c24b608caed977949fc2071c697a99d9f9ded3d))
* 아티스트 커스텀 로고와 비파괴 로고 편집기 추가 ([b0c8c71](https://github.com/kes158/vitrine/commit/b0c8c71bd80827a8ec7f38d9a89f5e61a98a708a))
* 아티스트 프로필에서 개별 릴리스 숨기기 지원 ([#163](https://github.com/kes158/vitrine/issues/163)) ([8c0f5dd](https://github.com/kes158/vitrine/commit/8c0f5ddc0735b1ef7feb99be7618305f553e188d))
* 아티스트·앨범 스크롤 튐과 발매작 숨김 스크롤바 갱신 수정 ([#174](https://github.com/kes158/vitrine/issues/174), [#172](https://github.com/kes158/vitrine/issues/172)) ([786db1a](https://github.com/kes158/vitrine/commit/786db1aaf9ee5d19b8c5edd9e06976bfa03a4345)), closes [#169](https://github.com/kes158/vitrine/issues/169)
* 아티스트·플레이리스트 하단 페이드, 이모지 틴트, 재생 표시 정렬 수정 ([#143](https://github.com/kes158/vitrine/issues/143)) ([a6bf4db](https://github.com/kes158/vitrine/commit/a6bf4dbc5729016de41f3fc694bed7b0c9f24bd3))
* 알송 가사 제공자 및 수동 검색 추가 ([#152](https://github.com/kes158/vitrine/issues/152)) ([d282d77](https://github.com/kes158/vitrine/commit/d282d7706e4069827c2018a9d77057b55a3f12be))
* 애니메이션 커버 바 KVO 교착 및 페이드 깜빡임 수정 ([13d2c6b](https://github.com/kes158/vitrine/commit/13d2c6ba5355aca84a0bfebc5ff61a1c0c8f85e1))
* 앨범 곡 줄에서 재생 횟수가 좋아요 표시와 겹치던 문제 ([8dc539e](https://github.com/kes158/vitrine/commit/8dc539ed0c87ef12cba1486f0d569cadcc2937aa))
* 앨범 스크롤 흐림·콜드 스타트 배치·재생 바 끝단·플루이드 전환 개선 ([#143](https://github.com/kes158/vitrine/issues/143)) ([141bbe0](https://github.com/kes158/vitrine/commit/141bbe0753904ef87e2a4a0bd74a0449915fb654))
* 앨범 카드 커버가 다운로드·더보기 캡슐에 가려지던 문제 수정 ([06a5d51](https://github.com/kes158/vitrine/commit/06a5d51271f68eadfaabe11dec97f6412d921623))
* 앨범 커버 비율에 맞춰 헤더 공간 확보 ([#165](https://github.com/kes158/vitrine/issues/165)) ([e0c7e25](https://github.com/kes158/vitrine/commit/e0c7e259e883979c0f8b82eeb79515b2f1447569))
* 앨범 커버를 길게 눌러 움직이는 커버 고르기 ([fdb8d00](https://github.com/kes158/vitrine/commit/fdb8d009d6abe35f31604e95ecc3f966406b883d))
* 앨범 트랙 번호 재생 표시 겹침 수정 및 보조 투명도 적용 ([#140](https://github.com/kes158/vitrine/issues/140)) ([7066965](https://github.com/kes158/vitrine/commit/706696533eeddac1329f0d0378cf860b75642829))
* 앨범 트랙 번호를 고정 열에 가운데 정렬 ([#154](https://github.com/kes158/vitrine/issues/154)) ([66b76e1](https://github.com/kes158/vitrine/commit/66b76e185aca619837a7ee61712d19d6b0d9fdb1))
* 앨범 화면 곡 줄이 안 맞아도 움직이는 커버를 식별 코드로 찾기 ([fa7b57f](https://github.com/kes158/vitrine/commit/fa7b57f1e8e5d2cf55250be810bb4d7d5f20b8d0))
* 앨범 화면에서 곡을 눌러도 내보내기가 대기 중에 멈추지 않게 ([9754792](https://github.com/kes158/vitrine/commit/9754792884547ac07efc45ba7352b8ab7b79fe6f))
* 앨범·재생목록·검색·라이브러리 페이지 배치 결함 수정 ([7d4ff68](https://github.com/kes158/vitrine/commit/7d4ff685224f214d10927e61e23a8333baa1665b))
* 앱 소스 추가에 RyukSign 표시 ([febfbe7](https://github.com/kes158/vitrine/commit/febfbe715d74428864405ba366e7c5854b1bc6ea))
* 앱 전환 뒤 모션 커버 유지와 오른쪽 블러 빈틈 수정 ([#89](https://github.com/kes158/vitrine/issues/89)) ([2078066](https://github.com/kes158/vitrine/commit/207806683be0f5fae2071569d6d6876b58d2e51f))
* 업데이트 안내의 .deb·다운로드 문구 바로잡기 ([3c5ef6b](https://github.com/kes158/vitrine/commit/3c5ef6baf3178a34c29617e1ad384f33ebe56024))
* 업데이트 화면에 앱 소스 추가 버튼 ([9b20dc4](https://github.com/kes158/vitrine/commit/9b20dc462e2b860430d447c7524d7504a351d868))
* 영상 전환 중 플레이어 종료 방지 ([#149](https://github.com/kes158/vitrine/issues/149)) ([b7ecd82](https://github.com/kes158/vitrine/commit/b7ecd82fe89e18de63a370fa8eb0bca61dffc55d))
* 오디오 렌더링 경로의 버퍼 넘침·레이스·재귀 깊이 수정 ([e5b89a0](https://github.com/kes158/vitrine/commit/e5b89a0a272c472fa3f75c662d7f1aeaffb4bcc9))
* 오디오 효과에 출력별 좌우 밸런스 추가 ([67748ff](https://github.com/kes158/vitrine/commit/67748ffe1cbc055debf33c57964ad4ca8cee1f69))
* 오프라인 가사 열린 상태에서 곡 전환 시 썸네일·배경색 갱신 ([e5738de](https://github.com/kes158/vitrine/commit/e5738de4ef82b857fa6358338f0675a0a8558a8f))
* 오프라인에서도 가사 버튼이 가사를 열도록 ([5424fe3](https://github.com/kes158/vitrine/commit/5424fe390889e2c61ede85e167efde480dbd761f))
* 요금제 라벨 배지 배경·텍스트 색상 분리 적용 ([#173](https://github.com/kes158/vitrine/issues/173)) ([333e80b](https://github.com/kes158/vitrine/commit/333e80b60971fc4e62c6b663ca2968be8a6af5f6)), closes [#169](https://github.com/kes158/vitrine/issues/169)
* 움직이는 아트워크 누락·검은 띠 고치고 Smooth 기본 ([#67](https://github.com/kes158/vitrine/issues/67)) ([502a8f9](https://github.com/kes158/vitrine/commit/502a8f99d9ad03d81ae27545dafefd697bb29801))
* 움직임 배경의 클립 없는 노래에 정지·색상·플루이드 선택 추가 ([#80](https://github.com/kes158/vitrine/issues/80)) ([a579193](https://github.com/kes158/vitrine/commit/a5791934764d46e866d0a44242c246dd9f9f4ddf))
* 음량 바 held rail 배경 갱신과 축소 중 슬라이더 추적 보강 ([c77d23e](https://github.com/kes158/vitrine/commit/c77d23edff63eb2b328e6e8bd2f918539a97138f))
* 음악 앱이 모델로 그리는 Apple 기기(EarPods, 보청 모드 AirPods, iPhone·iPad·Mac·Studio Display)도 Connect 화면에 제품 그림으로 보이게 함 ([fab7be2](https://github.com/kes158/vitrine/commit/fab7be21fb3f8b5e73b89727d4e8aa61e40c23f1))
* 음질 상세 팝오버가 유리 설정을 따르게 ([#89](https://github.com/kes158/vitrine/issues/89)) ([74d6a58](https://github.com/kes158/vitrine/commit/74d6a581a35177ff39e636564911bd47fc4c64ce))
* 이름을 바꾼 AirPods에서 하단 출력 그림이 일반 스피커로 비치던 문제 수정 ([#131](https://github.com/kes158/vitrine/issues/131)) ([76d3cfa](https://github.com/kes158/vitrine/commit/76d3cfab87831cb2b90a2823d0860a220e7f3962))
* 이름이 다르게 적힌 같은 음반의 움직이는 커버 찾기 ([a20f7cc](https://github.com/kes158/vitrine/commit/a20f7cc1a598863bfc25a97032f3addef7f311de))
* 이모지 제목과 현재 곡 줄도 같은 열에 맞춤 ([#154](https://github.com/kes158/vitrine/issues/154)) ([8dd74d2](https://github.com/kes158/vitrine/commit/8dd74d2aa62343f0f3c3d947901313d43c8d7a26))
* 일시정지 유지 동시성·게인 분리·전역 훅 제거 및 하네스 보완 ([#123](https://github.com/kes158/vitrine/issues/123)) ([2bd04b9](https://github.com/kes158/vitrine/commit/2bd04b9ca561942fa708fc5d44cd6c4fb62a0c2b))
* 일시정지 중 다음·이전 곡으로 넘겨도 일시정지를 유지하는 설정 추가 ([5432819](https://github.com/kes158/vitrine/commit/54328196927880dd363a3f179500cde5bafd759f))
* 일시정지 중 다음·이전 곡으로 넘겨도 일시정지를 유지하는 설정 추가 ([b920ecc](https://github.com/kes158/vitrine/commit/b920ecc63841ae37f41eaa73f8b7fdcb1f6dfcac))
* 작은 보관함 필터 바 초기 접기 누락 및 헤더 순서 수정 ([#161](https://github.com/kes158/vitrine/issues/161)) ([971e08e](https://github.com/kes158/vitrine/commit/971e08e6620d0623eb53883c3a1ecf055da4a64a))
* 작은 보관함 헤더와 목록이 위로 밀려 올라가지 않게 ([015fe2a](https://github.com/kes158/vitrine/commit/015fe2ac87fd55c5284bb252ac192a1442b2992e))
* 잠금 중 DJ 세트 전환 완료 시 숨겨진 대기열 버튼 재그리기를 보류 ([93496d8](https://github.com/kes158/vitrine/commit/93496d84a957e1ebcbe31cace417bbb21d5fe863))
* 잠금 화면 가사 글꼴 크기 상향 및 크기 선택 옵션 추가 ([4375244](https://github.com/kes158/vitrine/commit/437524412febcf2addaaea89ef60e1fd0125dfc5))
* 잠금 화면 가사 클립 발열 대응 보완 ([c30cc3d](https://github.com/kes158/vitrine/commit/c30cc3de89e16308790df9242445a05170742159))
* 잠금 화면 가사 클립의 불필요한 인코딩 줄이기 ([1a2e1fd](https://github.com/kes158/vitrine/commit/1a2e1fd73d19b495710a699eb82653837b05d992))
* 잠금 화면 모션 가사 프리페치 우선순위 역전 및 유휴 복구 수정 ([#171](https://github.com/kes158/vitrine/issues/171)) ([525b870](https://github.com/kes158/vitrine/commit/525b87090545b12c093016ed130994ef43f94d10)), closes [#169](https://github.com/kes158/vitrine/issues/169)
* 잠금 화면 위젯 커버 유지·앱 글꼴 반영·모션 가사 인코딩 개선 ([#81](https://github.com/kes158/vitrine/issues/81)) ([899714d](https://github.com/kes158/vitrine/commit/899714d7b82b89048010fa2569f56784face1cf7))
* 잠금 화면 카드 부모 앱은 서명 불일치 때만 지정 ([586e50d](https://github.com/kes158/vitrine/commit/586e50d05944a4a8917673f7882604f50879d35d))
* 잠금화면 곡 넘김 커버·플루이드 배경·배지 정리 ([#154](https://github.com/kes158/vitrine/issues/154)) ([3b89a38](https://github.com/kes158/vitrine/commit/3b89a38898381a8cbc9815a3998f62fb20a6f471))
* 재생 모드 전환 시 커버와 컨트롤 위치 유지 ([#149](https://github.com/kes158/vitrine/issues/149)) ([43602c1](https://github.com/kes158/vitrine/commit/43602c170e03ad744c29c3d872407612bd2521d6))
* 재생 바가 곡 시작과 끝에서 끊기던 문제 수정 ([#96](https://github.com/kes158/vitrine/issues/96)) ([c18f148](https://github.com/kes158/vitrine/commit/c18f148db599c81664e4d10d52aa866ba23742a9))
* 재생 바를 끌 때 굵어진 막대 윗모서리가 깎이지 않도록 ([#154](https://github.com/kes158/vitrine/issues/154)) ([9167486](https://github.com/kes158/vitrine/commit/91674860d396f3f0c07bd2c948bbda4c44c8ad98))
* 재생 바와 목록에서 로컬 움직이는 커버 재생 추가 ([6bb8e73](https://github.com/kes158/vitrine/commit/6bb8e7316810a97290285c95db600b483921ef59))
* 재생 중 불필요한 백그라운드 작업 줄이기 ([1aa0336](https://github.com/kes158/vitrine/commit/1aa0336d91453655113a1f8f5f2a4a0e1f3fbdbd))
* 재생 화면 제스처와 속도 표시의 해제된 참조 제거 ([bc959f6](https://github.com/kes158/vitrine/commit/bc959f6709b90179741fb01cfb3ff17b2bc6fc98))
* 재서명한 앱에서 잠금 화면 카드를 누르면 Spotify가 열리게 하기 ([#65](https://github.com/kes158/vitrine/issues/65)) ([9099eae](https://github.com/kes158/vitrine/commit/9099eae87e121abf83b3e4fa6cf5b93bf3b0e14a))
* 재설계 가사에 백킹 보컬 타이밍 표시 옵션 추가 ([#135](https://github.com/kes158/vitrine/issues/135)) ([2d0030f](https://github.com/kes158/vitrine/commit/2d0030f840f58cc612227f6254298f846aeaf8f5))
* 재설계 노래방 아이콘·제스처·전환 애니메이션 개선 ([#158](https://github.com/kes158/vitrine/issues/158)) ([b28d0d0](https://github.com/kes158/vitrine/commit/b28d0d07e0c14b35f18a8b5a599d910d0f5413e6))
* 재설계 라이브러리 생성 시트에서 이름 입력 화면이 1초 뒤 닫히는 문제 수정 ([#137](https://github.com/kes158/vitrine/issues/137)) ([7b1f479](https://github.com/kes158/vitrine/commit/7b1f4792431cf3d82c6e1192881eeca29f8af3ff))
* 재설계 미니 플레이어 아티스트 앞 인라인 배지 빈 공간 제거 ([#159](https://github.com/kes158/vitrine/issues/159)) ([46064ff](https://github.com/kes158/vitrine/commit/46064ffbf28aae6bbd3dc6b355a4ad9276199d64))
* 재설계 쇼 컨트롤·필터 배경·앨범 자막·재생 행 틴트·iPad ⋯ 위치 보강 ([9718676](https://github.com/kes158/vitrine/commit/9718676b350ffdf40ca1024d0d3151aaf3b3735b))
* 재설계 앨범 페이지 세로 애니메이션 커버 헤더 공간 확장 ([#132](https://github.com/kes158/vitrine/issues/132)) ([51ff511](https://github.com/kes158/vitrine/commit/51ff511fcd09cd0b68f830daa030affe2001f0ec))
* 재설계 앨범 페이지 애니메이션 커버 상단 정렬 ([#132](https://github.com/kes158/vitrine/issues/132)) ([dab90b7](https://github.com/kes158/vitrine/commit/dab90b70b2eda90fd8e5d70f229363628cfc06c1))
* 재설계 음질 상세 팝오버를 밝기 반응형 Clear Liquid Glass로 전환 ([#83](https://github.com/kes158/vitrine/issues/83)) ([0b0d0c0](https://github.com/kes158/vitrine/commit/0b0d0c08995038fe701355631549a3d954e0f12b))
* 재설계 저장 표시에 하트 모양 추가 ([#130](https://github.com/kes158/vitrine/issues/130)) ([358fe57](https://github.com/kes158/vitrine/commit/358fe57150e01880ae862660f5ba1685581aedf2))
* 재설계 큐 '최근 재생' 이력 보존과 '계속 재생' 전환 모션 개선 ([6f3c439](https://github.com/kes158/vitrine/commit/6f3c4392a61dc1662c02220b9cd242b9bd2932b8))
* 재설계 푸터 출력 기기 아이콘 갱신·크기·별칭 처리 보완 ([#117](https://github.com/kes158/vitrine/issues/117)) ([59b3fd2](https://github.com/kes158/vitrine/commit/59b3fd2b666591badf4a19e1ba0040748fd769dc))
* 재설계 플레이리스트 스크롤 나란히 배치 이탈·상단 클리핑 수정 ([09664dc](https://github.com/kes158/vitrine/commit/09664dc048b8d49a96637404b46e5f16e2aa777f))
* 재설계 플레이리스트 저장 표시에도 화면 모양 저장 표시 설정 적용 ([#139](https://github.com/kes158/vitrine/issues/139)) ([a9a192c](https://github.com/kes158/vitrine/commit/a9a192c340a66089b1fcdf28229b8e4495af3685))
* 재설계 플레이어 AI DJ·뮤직비디오·팟캐스트 레이아웃 통일 ([#149](https://github.com/kes158/vitrine/issues/149)) ([398c0aa](https://github.com/kes158/vitrine/commit/398c0aa4e378cbb098549c2a947fc24e0fca91ec))
* 재설계 플레이어 기기 아이콘 깜빡임 및 일반 블루투스 고착 수정 ([#131](https://github.com/kes158/vitrine/issues/131)) ([ae3c962](https://github.com/kes158/vitrine/commit/ae3c962e0af9bc4510c4ac0027e87691db79cb36))
* 재설계 플레이어 메뉴 구성 편집과 메뉴 아이콘 토글 추가 ([#127](https://github.com/kes158/vitrine/issues/127)) ([c7d4707](https://github.com/kes158/vitrine/commit/c7d47073300580a7d5199b334ce0e4f3286080d8))
* 재설계 플레이어 오디오·뮤직비디오 전환 시 버튼·아이콘 복구 ([458a054](https://github.com/kes158/vitrine/commit/458a0544021acc51c71de53b0019e0062af9f82e))
* 재설계 플레이어 전환 중 CD 디스크 미표시 수정 ([#121](https://github.com/kes158/vitrine/issues/121)) ([547392d](https://github.com/kes158/vitrine/commit/547392d0965288d80ed40510bd8facba6886e020))
* 재설계 플레이어 추가 버튼 모양 선택(별·Spotify 체크·하트) 추가 ([#130](https://github.com/kes158/vitrine/issues/130)) ([174ce11](https://github.com/kes158/vitrine/commit/174ce1103bdfccb2b021aa30908070e548c82f2b))
* 재설계 홈 팔로잉·커버 틴트·대본 버튼·강조색 글래스·로고 배경 제거·출력별 내장 프리셋 추가 ([cacf5c4](https://github.com/kes158/vitrine/commit/cacf5c4f3f70f6c2a24029b5d9f7d12c7faf98d1))
* 재연결된 트랙도 Pixie로 내보내기 ([be7bfda](https://github.com/kes158/vitrine/commit/be7bfda394232f31eeef8ff6bb97d8f19c4bbf6d))
* 재질로 그려진 비디오로 전환 칩을 가사 한 줄이 인식 ([5e6623e](https://github.com/kes158/vitrine/commit/5e6623e36a940589be68ead487011f6188febba9))
* 전체 화면 커버·잠금 화면 애니메이션 아트워크 일관성 보강 ([#160](https://github.com/kes158/vitrine/issues/160)) ([42354f8](https://github.com/kes158/vitrine/commit/42354f8c3fa208a85273eaca9ee16b657a15e3a3))
* 접힌 라이브러리 헤더가 safe area 변경을 따라가게 ([de1452c](https://github.com/kes158/vitrine/commit/de1452cd8fd2631aee0c4be351d8401870e2d049))
* 정적 배경 잉크 최종 캡처 경합 및 완료 재샘플링 보완 ([6a524fb](https://github.com/kes158/vitrine/commit/6a524fb16f7b1b8dee4af76c8056eb2baf5ab008))
* 정지된 미리보기 움직이는 커버 디코더 즉시 해제 ([555e2f8](https://github.com/kes158/vitrine/commit/555e2f864ee56e17b355bc633c4a8f529c3c4913))
* 좁은 행의 둥근 재생 버튼과 미니 플레이어 영상 마스크 ([e250b11](https://github.com/kes158/vitrine/commit/e250b11cbacaba0d3b24a6ff2ba52988affff5ca))
* 중국어 가사 한자 매칭 보강 및 오프라인 가사 캐시 신선도·선택 서명 추가 ([e517d0d](https://github.com/kes158/vitrine/commit/e517d0d38e812a5a5e28a10061fa12845787cf11))
* 지역 spclient 서버를 쓰는 계정에서도 요청 헤더 수집 ([79e5de2](https://github.com/kes158/vitrine/commit/79e5de226c4264f9a0c48181207a708f65b44339))
* 진단 내보내기의 로그 접두사 범위 오류 수정 ([4eb6ca2](https://github.com/kes158/vitrine/commit/4eb6ca23e61131318f13d2cb99e700f7631254f7))
* 카드를 모두 숨긴 플레이어 아래 빈 스크롤 없애기 ([d949236](https://github.com/kes158/vitrine/commit/d9492360e84fe7fca2c8f045316a1df8b14643ca))
* 카플레이 음량 바 잠김 표시와 가사만 남을 때 제목 위치 고정 ([ea393c4](https://github.com/kes158/vitrine/commit/ea393c4f52e0c6c4eda565e49032022309561eb2))
* 카플레이 출력일 때 하단 출력 버튼과 Connect 화면에 자동차 대신 카플레이 그림을 쓰고 누를 때 자동차가 비치지 않게 함 ([b78190a](https://github.com/kes158/vitrine/commit/b78190a80a7dfa64988761128888bb53a77cde08))
* 카플레이처럼 기기 음량을 쓸 수 없는 경로에서 플레이어 음량 바가 사라지지 않고 잠긴 채 보이게 함 ([33ec9ae](https://github.com/kes158/vitrine/commit/33ec9ae876fc857f03bf38473d8b9781219afe57))
* 커버 따라가기가 셔플·반복·Connect·대기열 아이콘 색도 반영하게 수정 ([#85](https://github.com/kes158/vitrine/issues/85)) ([957ec24](https://github.com/kes158/vitrine/commit/957ec2465303020e36397cdcde4ab5d3ef49d729))
* 커버 자리 예약 재진입과 CI 하네스 스텁 복구 ([4b4d8e0](https://github.com/kes158/vitrine/commit/4b4d8e050d2202d628be289454e6df0387a86c94))
* 커스텀 탭 막대가 실행 직후 일부 탭과 아이콘을 놓치던 문제 ([#72](https://github.com/kes158/vitrine/issues/72)) ([47ae35c](https://github.com/kes158/vitrine/commit/47ae35cba45f47a1a1f9969586d5553f54b4d565))
* 컨트롤 숨기기(제목 유지)로 가사만 남을 때 제목·커버가 위로 밀려나지 않게 고정 ([5af7b30](https://github.com/kes158/vitrine/commit/5af7b3087679344ee2b4cf64b88efd7260a1c988))
* 컴필레이션·사운드트랙의 Apple Music 움직이는 커버 찾기 ([03a393b](https://github.com/kes158/vitrine/commit/03a393b6fded2d64446b7d16881558a22bca00d6))
* 큐 재정렬 거절·닫기 취소 후 그립 소실과 중단 고착 수정 ([fa3e7fb](https://github.com/kes158/vitrine/commit/fa3e7fb20295ec3265421394180522ce9399c101))
* 키 없는 가사 소스가 오프라인 저장을 막던 문제와 잠금화면 가사 안정성 수정 ([af3e2f2](https://github.com/kes158/vitrine/commit/af3e2f28b36222e38692a02141890357d366acc2))
* 탭 막대 펼칠 때 검색 원이 줄 위로 떠서 튀던 문제 ([c0f930b](https://github.com/kes158/vitrine/commit/c0f930b0ce38e11408c46a5af26fc9bae70c2740))
* 탭 막대·미니 플레이어·고정 메뉴 결함 수정 ([12ae018](https://github.com/kes158/vitrine/commit/12ae018561e3b4f5a148ff7a7cd4ea141e9082ce))
* 탭 막대를 펼칠 때 검색 아이콘이 유리에 덮여 흐려지던 문제 수정 ([a4d9292](https://github.com/kes158/vitrine/commit/a4d929240d647495314a84f45b5b2933c0227ec8))
* 탭 막대를 펼칠 때 검색 원이 막대 위에 떠 보이던 문제 수정 ([7fb2428](https://github.com/kes158/vitrine/commit/7fb2428f2f462d997366e99c515fcc82c59c1cb7))
* 탭 바 탭별 배치·숨김·이름·아이콘 통합 편집 추가 ([acda6fa](https://github.com/kes158/vitrine/commit/acda6fa20c1f3653cc090214151d5ee53e6db0be))
* 탭바 축소 외부 스크롤 빠른 반환 및 부모 해제 크래시 수정 ([dc0d082](https://github.com/kes158/vitrine/commit/dc0d08205e8b27203a0de6a8b8d59c0fc809d2fe))
* 팟캐스트 로딩 띠가 재생 바 위로 뜨던 문제 수정 ([0d50b65](https://github.com/kes158/vitrine/commit/0d50b65ba503e50f55a09fa2b27ce77512285cf2))
* 팟캐스트 재생 시간 사이 챕터 제목 세로 높이 맞춤 ([#156](https://github.com/kes158/vitrine/issues/156)) ([8b5c5bf](https://github.com/kes158/vitrine/commit/8b5c5bf019776ce2caeff2680641804ba345e4c0))
* 폰트 가져오기·번역 저장소 잠금 해제 순서·정리 용량 표시 수정 ([b210914](https://github.com/kes158/vitrine/commit/b2109142418827c8a9d574844d34496ed73cfc52))
* 푸터 AirPlay·기기 색상·가사 상태·배속/피치 기억 반영 ([19cc206](https://github.com/kes158/vitrine/commit/19cc206f38fe44b2f3c173c6bc1fe2897f88f3e2))
* 푸터 활성 디스크 초기 정렬과 Encore 아이콘 배경 갱신 중복 렌더 제거 ([bd7e4f0](https://github.com/kes158/vitrine/commit/bd7e4f0aa34383b7f64256cef0a03bd3bfed932d))
* 푸터 활성 버튼의 destOut 제거 및 마스크 구멍 전환으로 검정 채움 수정 ([#83](https://github.com/kes158/vitrine/issues/83)) ([38e232b](https://github.com/kes158/vitrine/commit/38e232b26ff494449f0532c57f960bf1e5417973))
* 프로필 드로어에서 모드 설정 행이 사라지던 문제 수정 ([3e4c2b5](https://github.com/kes158/vitrine/commit/3e4c2b51ae0d667b06b03a9065ee4dfd8d0765d2))
* 플레이어 UI 잉크가 배경 색감과 밝기에 반응하도록 개선 ([#82](https://github.com/kes158/vitrine/issues/82)) ([a4a9eb4](https://github.com/kes158/vitrine/commit/a4a9eb4eceb0d2c259e3b4f49703dfb2ae22e272))
* 플레이어 가사 미리보기와 제목 줄이 24pt에 남던 문제 수정 ([4a50168](https://github.com/kes158/vitrine/commit/4a50168042fbb3db88bb448b70542aec5d8574fa))
* 플레이어 가사 버튼을 길게 눌러 가사 소스·싱크 열기 ([3e59829](https://github.com/kes158/vitrine/commit/3e598291b45059b50521d5ad069bd65973bc3d47))
* 플레이어 닫기 취소·알림 센터 전환 시 모션 커버 유지 ([0329e9a](https://github.com/kes158/vitrine/commit/0329e9a8ecd36b18abfda4b5034d04394c89ab60))
* 플레이어 위로 밀어 올린 뒤 첫 탭이 먹히지 않던 문제 ([#89](https://github.com/kes158/vitrine/issues/89)) ([446121e](https://github.com/kes158/vitrine/commit/446121e5a638840a895148144a50acc1c495ef4f))
* 플레이어 재생 바 끝점과 비정사각 커버 표시 수정 ([#94](https://github.com/kes158/vitrine/issues/94)) ([aadebe5](https://github.com/kes158/vitrine/commit/aadebe5e81bb2a5bc4c97ca16a816b32f0412c29))
* 플레이어 제목 줄이 여백 밖이나 안쪽으로 어긋나던 문제 수정 ([966b973](https://github.com/kes158/vitrine/commit/966b9731e7b7d74f63e63c5402291d29e092001a))
* 플레이어 카드 머리글 숨기기와 Messages 링크 정리 ([bc6f172](https://github.com/kes158/vitrine/commit/bc6f1723baed4988185c0a7cde4c28c89492f494))
* 플레이어 하네스에 Pixie 가사 큐 대역 추가 ([4cf44ff](https://github.com/kes158/vitrine/commit/4cf44ff99b74e0e1cea7f03e76c829b31c067990))
* 플레이어를 끌어내릴 때 화면이 통째로 내려가게 ([#95](https://github.com/kes158/vitrine/issues/95)) ([54f5319](https://github.com/kes158/vitrine/commit/54f5319c158e28d580903531c8cafad184680ddd))
* 플레이어를 닫았다 연 뒤 믹스 아트워크 전환 누락 수정 ([#91](https://github.com/kes158/vitrine/issues/91)) ([7b8d197](https://github.com/kes158/vitrine/commit/7b8d1974b9f30ea2af4b5378ded9aa930b84c2de))
* 플레이어와 Connect 시트에 연결된 Apple 기기의 제품 그림 표시 ([eb61b23](https://github.com/kes158/vitrine/commit/eb61b231746de64f23ac68f1ce5cb230181bb78a))
* 플레이어와 Connect 시트에 연결된 Apple 기기의 제품 그림 표시 ([2d0823f](https://github.com/kes158/vitrine/commit/2d0823f8e350639ae5c0e109855f19f03862257f))
* 플레이어의 가사·대기열 전환에서 남던 어긋남 수정 ([646b8c0](https://github.com/kes158/vitrine/commit/646b8c033ecce379e7788053592bbdf464370cf6))
* 플루이드 Smooth 배경의 채도 클램프와 하단 음영을 Apple Music 색감에 맞춤 ([#82](https://github.com/kes158/vitrine/issues/82)) ([d7cb4a5](https://github.com/kes158/vitrine/commit/d7cb4a5a3708c2747807ac8cc1403716a198b22d))
* 한국어 앨범 섹션 제목도 스위치로 숨김 ([befb87e](https://github.com/kes158/vitrine/commit/befb87e057d56b2e5c12dfd6a803a5012b64c344))
* 한국어 콘서트 섹션도 앨범 스위치로 숨김 ([1ee9347](https://github.com/kes158/vitrine/commit/1ee934788aed6e606c17968e6d21932c8d250ac6))
* 한국어가 아닌 화면에서 영어 체인지로그 표시 ([4220569](https://github.com/kes158/vitrine/commit/422056955ab963d44afa1ef079a98cdf8b26430b))
* 화면 꺼짐 중 백그라운드 작업 줄이기 ([#151](https://github.com/kes158/vitrine/issues/151)) ([2ed8d66](https://github.com/kes158/vitrine/commit/2ed8d6630077531221180f49f092f7629a3da26e))


### Performance

* Connect Bonjour 탐색 실패에 지수 백오프 적용 ([0c084d7](https://github.com/kes158/vitrine/commit/0c084d72809c3519b21b2b940f2e1c617c0ea784))
* DJ 큐·수면 타이머·리캡·Safari 유휴 작업 제거 ([8cb13ec](https://github.com/kes158/vitrine/commit/8cb13ec19b5628f2bb795f9a094bfff7e2e5dd74))
* Live Activity가 가사 조회 완료 기록을 따로 쌓지 않기 ([e38010c](https://github.com/kes158/vitrine/commit/e38010c20d215f3d71608fce02dd39d1b000ffc8))
* OfflineCompanion dyld 이미지 탐색 세대 캐싱 ([e62a4c9](https://github.com/kes158/vitrine/commit/e62a4c90bea4415399928c58160943ba1971a494))
* SGPrefs·SGLocalize·SGGlass 핫패스 조회 캐싱 ([379eddc](https://github.com/kes158/vitrine/commit/379eddcf5bc1319a1c0cf58a6543fc8407b63895))
* SGRebind 이미지별 Mach-O 배치 리바인딩 및 캐싱 ([794ea33](https://github.com/kes158/vitrine/commit/794ea33781baee761f2696a74236a397569d8386))
* Sing의 CPU·ANE 모델 동시 상주 줄이기 ([929e2b3](https://github.com/kes158/vitrine/commit/929e2b3204a9983249faa30e392455860f121abd))
* Smooth 배경·가사 화면·이미지 렌더의 메모리 줄이기 ([f573dae](https://github.com/kes158/vitrine/commit/f573daec4e5abbce0838e9b1bc4e5e5792160544))
* Smooth 셰이더가 전환 뒤 다음 그림만 읽게 하기 ([130493c](https://github.com/kes158/vitrine/commit/130493c67b25c661ecd26362239fee3dde72f816))
* Visualizer가 그리는 빈도만큼만 화면 주사율 요청 ([3f89dc2](https://github.com/kes158/vitrine/commit/3f89dc2a2d3bd41689d34e5fd3e01f82216ead41))
* WireGuard 이미지 변경 때 준비 재검증을 하나로 합치기 ([4c3a186](https://github.com/kes158/vitrine/commit/4c3a18662fba3a42a736fbf5456f272873ce7eef))
* WireGuard 준비 후 복구 타이머·직접 가사 세션·바이트 집계 줄이기 ([f906985](https://github.com/kes158/vitrine/commit/f9069859d2126228ad9f92b5ed6318cdf4be772c))
* WireGuard를 끄면 Go 런타임을 불러오지 않기 ([860724f](https://github.com/kes158/vitrine/commit/860724f65e3e99bd6d5b102aa7a8f0d366b68f78))
* 가려지거나 사라진 가사·배경·진행 막대 갱신 멈추기 ([b430906](https://github.com/kes158/vitrine/commit/b43090674fd4ec2387b3f2839a57e43ec99ca0c7))
* 가사 렌더링·애니메이션 커버·아티스트 블러·UI 스크롤 최적화 ([0fd525e](https://github.com/kes158/vitrine/commit/0fd525edda1049597f4890d623c7f23f2e2d0a76))
* 가사 배경·설정 화면·가사 줄 배치의 반복 비용 줄임 ([9c089df](https://github.com/kes158/vitrine/commit/9c089df16fe3aba17dfceaa18fde9c451121184b))
* 가사 저장소·PiP·잠금화면·Live Activity 전력 최적화 ([306fc14](https://github.com/kes158/vitrine/commit/306fc14ae3b1e5e8220d6d9f293a220595793710))
* 가사 조회·저장과 잠금화면·Live Activity·가사 화면 유휴 작업 줄이기 ([af4ac9e](https://github.com/kes158/vitrine/commit/af4ac9e793a06b878477fd9301f09b2dfeb9f468))
* 감상기록을 메모리에 다 올리지 않고 필요할 때 읽기 ([d11b307](https://github.com/kes158/vitrine/commit/d11b3078072d514f7576717253e2b3f555263c2a))
* 광고 차단 네트워크 훅의 청크별 경로 검사와 응답별 할당 제거 ([e00763e](https://github.com/kes158/vitrine/commit/e00763e050c333bb0581989946af38fe48aaf81f))
* 기기가 뜨거울 때 장식 모션을 멈춤 ([c6431e8](https://github.com/kes158/vitrine/commit/c6431e88989d36b4029f3a288930e8923560d6ce))
* 꺼진 기능의 시작 작업을 미루고 시작 안정성 보강 ([9ca8c94](https://github.com/kes158/vitrine/commit/9ca8c94185db14ea43799b367c2436bfcc270011))
* 네이티브 화면 CPU 최적화 및 라이프사이클 버그 수정 ([f8a8f25](https://github.com/kes158/vitrine/commit/f8a8f254da0b650808e24aa1f7c2a1282599844d))
* 노래방 워커 100 Hz 폴링 제거 및 제어 타이머 파킹 ([8d952bd](https://github.com/kes158/vitrine/commit/8d952bd1df71581be81476f2bbf874d91c864601))
* 누수와 무제한 캐시를 정리하고 번역 첫 읽기 대기 줄이기 ([ec83db9](https://github.com/kes158/vitrine/commit/ec83db954f86898ca0ba0d5adc4d697cc21e2c5e))
* 리디자인 화면 CPU·배터리 최적화 및 검색 탭 전환 수정 ([bbb5e06](https://github.com/kes158/vitrine/commit/bbb5e06683e404dcb267b6b27574c8cf5ddb9e2d))
* 무손실 재생 링 폴링 제거 및 스토어 이벤트 전환 ([3fb14e4](https://github.com/kes158/vitrine/commit/3fb14e4accea3afa77f560f8f905be2de0cf4ed2))
* 보이지 않는 Spotify 진행 타이머를 멈추고 호출당 낭비를 정리 ([12b6a0f](https://github.com/kes158/vitrine/commit/12b6a0f6d3eeb230b22c22393f89239fc7246fbb))
* 뷰 탐색·클래스 캐시·핫 훅 경량화 선별 이식 ([#169](https://github.com/kes158/vitrine/issues/169)) ([2f98a12](https://github.com/kes158/vitrine/commit/2f98a124a416b9760ce32aa8b30d91eff9583913))
* 비활성 중 아트워크·큐·미니플레이어 갱신 보류와 가사 중복 조회 줄이기 ([4facb03](https://github.com/kes158/vitrine/commit/4facb03219fdd0a8a9154b34e1341894dc512c50))
* 빌드·저장소 검사·하네스 실행 속도 최적화 ([ceb4a75](https://github.com/kes158/vitrine/commit/ceb4a75a2e855cec77fec8365fe842ea0a060483))
* 새 디자인 탭바·색 훅·금요일 링·다운로드 버튼 반복 작업 줄이기 ([f39299e](https://github.com/kes158/vitrine/commit/f39299eeac2e6c4d65188b3852daec0e40509170))
* 설정 진입 시 objc_getClassList 메인 스레드 hang 제거 ([0aee76e](https://github.com/kes158/vitrine/commit/0aee76e6046ff774d51dc989dce492c996d19205))
* 설정 화면·검색·WireGuard 설정 UI 핫패스 최적화 ([c89999e](https://github.com/kes158/vitrine/commit/c89999e9008bc1fbfc089c3777dcc349b02d49f2))
* 아티스트 블러·유체 배경·가사 화면의 GPU 메모리 줄이기 ([00e20ee](https://github.com/kes158/vitrine/commit/00e20ee7c2287149877e6e7b0bdaa726cae742b6))
* 오디오 기능의 유휴 깨우기 줄이기 ([c560878](https://github.com/kes158/vitrine/commit/c560878f9549a5d61fe01e072ffe89c0b1c78d48))
* 유체 배경 GPU 잉크 샘플링 전환 및 블러 탭 폴딩 ([#169](https://github.com/kes158/vitrine/issues/169)) ([9234614](https://github.com/kes158/vitrine/commit/9234614064f425b9085bd56515fdbb040a41340d)), closes [#150](https://github.com/kes158/vitrine/issues/150)
* 유휴 재생 오디오 프로브·버퍼 훅 부하 절감 ([#169](https://github.com/kes158/vitrine/issues/169)) ([9776c0f](https://github.com/kes158/vitrine/commit/9776c0ffc0fb2fca5104de4388f428a1bbff7d5d)), closes [#150](https://github.com/kes158/vitrine/issues/150)
* 잠금화면 미리보기 메모리 경고 대응과 시작 시 검색 줄이기 ([4dc6333](https://github.com/kes158/vitrine/commit/4dc633303fe93653ccc1333de18bfbe9ebe9c92c))
* 잠금화면 배경·모션 클립·PiP·수면 타이머 반복 작업 줄이기 ([f1a4c25](https://github.com/kes158/vitrine/commit/f1a4c25ec033807fa5b64cfe482e5c2d5d549708))
* 저장소·파서·캐시맵·AppGroups·LiveActivity 병목 최적화 ([7f301dd](https://github.com/kes158/vitrine/commit/7f301dd2f4746c470b196e50433b5aeef01a4e30))
* 카운터 저장·AutoMix·언어 인식기의 반복 비용 줄이기 ([3d6f4f2](https://github.com/kes158/vitrine/commit/3d6f4f2c4f5114c0b0b4d85b8788a2e5ccb54d5f))
* 컨볼버 IR 로드와 무손실 엔진 버퍼 메모리 줄이기 ([2680c8f](https://github.com/kes158/vitrine/commit/2680c8fe45d786eb64c7b8375de55a86666504a4))
* 패키징 단일 패스 통합 및 빌드·검증 파이프라인 최적화 ([#150](https://github.com/kes158/vitrine/issues/150)) ([77d3108](https://github.com/kes158/vitrine/commit/77d31080c0319005d9226ef6723bf308cc1a2e9d)), closes [#169](https://github.com/kes158/vitrine/issues/169)
* 플레이어 색 배경의 GPU 사용을 절반 아래로 줄임 ([571ec87](https://github.com/kes158/vitrine/commit/571ec8723f979a9b43826342ea8a9a3a00342b00))
* 화면 밖 앨범·아티스트 영상 헤더의 디코더 해제 ([10be11f](https://github.com/kes158/vitrine/commit/10be11f70a2253f637697cb4ab9ea4a2c7a26e4b))
* 화면이 안 바뀌는 동안의 갱신과 타이머를 줄임 ([db12c4d](https://github.com/kes158/vitrine/commit/db12c4d5d61cb9cfbb4cd91cb827f724a0395485))
* 훅·타이머·Live Activity 유휴 작업 선별 제거 ([#169](https://github.com/kes158/vitrine/issues/169)) ([5173607](https://github.com/kes158/vitrine/commit/5173607629e517df13c28fb5e98c593917564eed))


### Chores

* 1.0.0 정식 출시 ([76145ff](https://github.com/kes158/vitrine/commit/76145ffda12ec73fa29f07007aade03166c77980))
* 1.0.1 정식 출시 ([d486bad](https://github.com/kes158/vitrine/commit/d486bad7bfeb4cba642ae5cd3543b16ac1f3768f))
* 다음 베타 버전을 1.0.1-beta.2로 고정 ([34b08a5](https://github.com/kes158/vitrine/commit/34b08a56a107b489206d21da9e7e6e4f955d8a88))
* 다음 베타를 1.0.1로 지정 ([7667374](https://github.com/kes158/vitrine/commit/7667374b1b314ccb6720193983cfa563ffdfb082))

## [1.0.1](https://github.com/oneulddu/Retrine/compare/v1.0.0...v1.0.1) (2026-12-11)


### Features

* Apple Music 스타일의 재설계 플레이어, Fluid 배경, 가사 및 재생목록 구성과 배경·비주얼라이저 통합 시트, 회전 CD 커버, Nebula 강도 조절 추가
* iOS 26 미만 기기용 Legacy Liquid Glass 지원(탭바 2.0, 미니플레이어 모프 전환, 컨트롤·시트·알림·드롭다운 메뉴) 추가
* 탭 바 통합 편집(배치·숨김·이름·아이콘), 플레이어 메뉴 구성 편집, 저장 버튼 모양(별·체크·하트), 유리 재질·색조·터치 반응, 유해 콘텐츠 배지 스타일, 미니 플레이어 아티스트 표시 옵션 추가
* 아티스트 커스텀 로고 및 비파괴 로고 편집기, 앨범 커버 길게 눌러 움직이는 커버 고르기, 목록·재생 바 로컬 움직이는 커버 및 재생 중 막대 표시 추가
* 아티스트 프로필 개별 릴리스 숨기기, 아티스트 재생 버튼 길게 눌러 셔플, 앨범 트랙 번호 디스크별 표시, 플레이리스트 헤더 정보 표시 스위치 추가
* 계정 설정 요금제 라벨 커스텀·숨김 옵션, 스모크 유리 등 추가 앱 아이콘 변형, Safari에서 Spotify 링크를 Retrine으로 여는 확장 추가
* 알송 가사 제공자 및 수동 검색, 재설계 가사 줄별 개인 편집·저장, 백킹 보컬 타이밍 표시, 가사 버튼 길게 눌러 가사 소스·싱크 열기 추가
* 모든 곡 가사 가져오기, 로컬 파일 내장 가사, Pixie 다운로드 곡 오프라인 가사 저장 및 오프라인 가사 열기, 잠금 화면 가사 글꼴 크기 선택 추가
* AI DJ 대기열·Let DJ Pick, 일시정지 중 곡을 넘겨도 일시정지 유지, 출력별 좌우 밸런스 및 오디오 프리셋 백업 포함 추가
* 플레이어와 Connect 시트에 연결된 Apple 기기 제품 그림 및 CarPlay 출력 아이콘 표시 추가
* 설정 첫 화면 6구역 개편, 아래로 당겨 설정 검색, 업데이트 화면 앱 소스 추가(RyukSign 포함) 및 한국어 외 환경 영어 체인지로그 표시 지원
* Spotify 9.2.2·9.2.4 호환 지원(Spotify 9.1.78·9.1.88 지원 종료)

### Performance

* 화면 꺼짐·백그라운드·비활성 중 가사 시계·조회, 오디오 경로, 네트워크, 플레이어 UI, 방향 센서 및 유휴 작업 대폭 절감
* Smooth·Fluid 배경, 아티스트 블러, 애니메이션 커버, 가사 렌더링, Sing 모델, 무손실 엔진 및 컨볼버의 CPU·GPU·메모리 사용량 최적화
* 설정 진입 시 메인 스레드 멈춤 제거, 설정·다국어·유리·훅·저장소·파서·Live Activity 핫패스 캐싱 및 WireGuard 비활성 시 런타임 지연 로드

### Fixes

* AI DJ·뮤직비디오·팟캐스트·일반 재생 전반의 재설계 플레이어 레이아웃 통일 및 모드 전환 시 버튼·커버·대기열 상태 복구 개선
* 앨범·아티스트 커버 비율에 맞춘 헤더 공간 확보, 앨범 트랙 번호 및 이모지 제목 열 정렬, 작은 보관함 필터 바 초기 접기, 팟캐스트 챕터 제목 정렬 수정
* 전체 화면·잠금 화면·믹스 전환 시 아트워크 및 애니메이션 커버 일관성, 미니 플레이어 인라인 배지 빈 공간, 재설계 노래방 아이콘·제스처·전환 애니메이션 개선
* 대기열 드래그·재정렬·최근 재생 이력 보존, 1.2배속 초과 재생 끊김, 오디오 렌더링 안정성, Connect·AirPods·CarPlay 출력 표시 및 음량 바 수정
* iOS 16·18 호환성, 글꼴·설정 가져오기, RTL 및 큰 글자 크기 레이아웃, QQ·NetEase·중국어 가사 매칭, 보안·개인정보 보호 보강

<!-- en -->
**English**

### Features

* Redesigned player, Fluid background, lyrics, and playlist layouts inspired by Apple Music, plus a unified background and visualizer sheet, spinning CD cover style, and Nebula intensity control
* Legacy Liquid Glass support for iOS versions below 26, including Tab Bar 2.0, mini-player morph transitions, controls, sheets, alerts, and dropdown menus
* Expanded customization including unified tab bar editing, player menu editor, save button styles (star, checkmark, heart), glass material, tint, touch feedback, explicit badge styles, and mini-player artist display
* Custom artist logos with a non-destructive editor, long-press album covers to pick animated artwork, local animated covers in lists and the playback bar, and live playing indicator bars
* Hide individual releases on artist profiles, long-press artist Play to shuffle, show album track numbers by disc, and toggle playlist header details
* Custom and hidden plan label options in Account Settings, additional alternate app icons including smoke glass, and a Safari extension to open Spotify links in Retrine
* ALSong lyrics provider and manual search, per-line personal lyric editing in Redesign, backing vocals timing display, and long-press the lyrics button for sources and sync
* Fetch lyrics for all tracks, embedded local file lyrics, offline lyrics saving and access for Pixie downloads, and lock screen lyrics font size options
* AI DJ queue and Let DJ Pick support, keep paused when skipping tracks, per-output stereo balance, and audio presets included in settings backup
* Product artwork for connected Apple devices and CarPlay icons in the player footer and Connect sheet
* Reorganized Settings home into six categories, pull down to search settings, app source links on the Updates screen including RyukSign, and English changelogs for non-Korean locales
* Compatibility with Spotify 9.2.2 and 9.2.4 (dropped support for Spotify 9.1.78 and 9.1.88)

### Performance

* Significantly reduced idle CPU, network, audio, sensor, lyric lookup, and player UI work in the background and while the screen is off
* Reduced CPU, GPU, and memory usage across Smooth and Fluid backgrounds, artist blur, animated covers, lyric rendering, Sing models, lossless playback, and convolver buffers
* Eliminated main-thread hangs when opening Settings, cached hot paths across preferences, localization, glass, hooks, storage, parsers, and Live Activities, and deferred WireGuard runtime loading until enabled

### Fixes

* Unified redesigned player layouts across normal playback, AI DJ, music videos, and podcasts, with reliable button, cover, and queue restoration when switching modes
* Adjusted album and artist header spacing for cover aspect ratios, aligned album track numbers and emoji titles, restored compact library filter collapse, and aligned podcast chapter titles
* Improved artwork and animated cover consistency across fullscreen, lock screen, and mix transitions, removed mini-player inline badge gaps, and refined karaoke icons, gestures, and transitions
* Fixed queue dragging, reordering, and recently played history, playback above 1.2x speed, audio render stability, and Connect, AirPods, and CarPlay icon and volume bar behavior
* Fixed iOS 16 and 18 compatibility, font and settings import, RTL and large text layouts, QQ, NetEase, and Chinese lyric matching, and security and privacy hardening

## [1.0.1-beta.16](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.15...v1.0.1-beta.16) (2026-12-11)


### Fixes

* Redesign 가사를 줄별로 고쳐 저장 ([#164](https://github.com/oneulddu/Retrine/issues/164)) ([b19e055](https://github.com/oneulddu/Retrine/commit/b19e0553f3bc28701e8c2a10d11b96a2bb7c1939))
* 계정 설정 요금제 라벨 커스텀·숨김 옵션 추가 ([#162](https://github.com/oneulddu/Retrine/issues/162)) ([4d7c48f](https://github.com/oneulddu/Retrine/commit/4d7c48fab7000fde1af7b419838c58b39995dca1))
* 백그라운드에서 모든 트랙 가사 훅 유휴 작업 중단 ([#157](https://github.com/oneulddu/Retrine/issues/157)) ([5c42d26](https://github.com/oneulddu/Retrine/commit/5c42d265920486bb1f1e81e6fb46cef69d369ed6))
* 아티스트 사진과 이름 사이 공간 확보 ([#165](https://github.com/oneulddu/Retrine/issues/165)) ([460dc20](https://github.com/oneulddu/Retrine/commit/460dc20cea5dc65a32c5a1fde34f6e9340284d21))
* 아티스트 프로필에서 개별 릴리스 숨기기 지원 ([#163](https://github.com/oneulddu/Retrine/issues/163)) ([8c0f5dd](https://github.com/oneulddu/Retrine/commit/8c0f5ddc0735b1ef7feb99be7618305f553e188d))
* 알송 가사 제공자 및 수동 검색 추가 ([#152](https://github.com/oneulddu/Retrine/issues/152)) ([d282d77](https://github.com/oneulddu/Retrine/commit/d282d7706e4069827c2018a9d77057b55a3f12be))
* 앨범 커버 비율에 맞춰 헤더 공간 확보 ([#165](https://github.com/oneulddu/Retrine/issues/165)) ([e0c7e25](https://github.com/oneulddu/Retrine/commit/e0c7e259e883979c0f8b82eeb79515b2f1447569))
* 앨범 트랙 번호를 고정 열에 가운데 정렬 ([#154](https://github.com/oneulddu/Retrine/issues/154)) ([66b76e1](https://github.com/oneulddu/Retrine/commit/66b76e185aca619837a7ee61712d19d6b0d9fdb1))
* 이모지 제목과 현재 곡 줄도 같은 열에 맞춤 ([#154](https://github.com/oneulddu/Retrine/issues/154)) ([8dd74d2](https://github.com/oneulddu/Retrine/commit/8dd74d2aa62343f0f3c3d947901313d43c8d7a26))
* 작은 보관함 필터 바 초기 접기 누락 및 헤더 순서 수정 ([#161](https://github.com/oneulddu/Retrine/issues/161)) ([971e08e](https://github.com/oneulddu/Retrine/commit/971e08e6620d0623eb53883c3a1ecf055da4a64a))
* 잠금화면 곡 넘김 커버·플루이드 배경·배지 정리 ([#154](https://github.com/oneulddu/Retrine/issues/154)) ([3b89a38](https://github.com/oneulddu/Retrine/commit/3b89a38898381a8cbc9815a3998f62fb20a6f471))
* 재생 바를 끌 때 굵어진 막대 윗모서리가 깎이지 않도록 ([#154](https://github.com/oneulddu/Retrine/issues/154)) ([9167486](https://github.com/oneulddu/Retrine/commit/91674860d396f3f0c07bd2c948bbda4c44c8ad98))
* 재설계 노래방 아이콘·제스처·전환 애니메이션 개선 ([#158](https://github.com/oneulddu/Retrine/issues/158)) ([b28d0d0](https://github.com/oneulddu/Retrine/commit/b28d0d07e0c14b35f18a8b5a599d910d0f5413e6))
* 재설계 미니 플레이어 아티스트 앞 인라인 배지 빈 공간 제거 ([#159](https://github.com/oneulddu/Retrine/issues/159)) ([46064ff](https://github.com/oneulddu/Retrine/commit/46064ffbf28aae6bbd3dc6b355a4ad9276199d64))
* 전체 화면 커버·잠금 화면 애니메이션 아트워크 일관성 보강 ([#160](https://github.com/oneulddu/Retrine/issues/160)) ([42354f8](https://github.com/oneulddu/Retrine/commit/42354f8c3fa208a85273eaca9ee16b657a15e3a3))
* 정지된 미리보기 움직이는 커버 디코더 즉시 해제 ([555e2f8](https://github.com/oneulddu/Retrine/commit/555e2f864ee56e17b355bc633c4a8f529c3c4913))
* 팟캐스트 재생 시간 사이 챕터 제목 세로 높이 맞춤 ([#156](https://github.com/oneulddu/Retrine/issues/156)) ([8b5c5bf](https://github.com/oneulddu/Retrine/commit/8b5c5bf019776ce2caeff2680641804ba345e4c0))

<!-- en -->
**English**

### Fixes

* Redesign: Edit and save lyrics line by line ([#164](https://github.com/oneulddu/Retrine/issues/164)) ([b19e055](https://github.com/oneulddu/Retrine/commit/b19e0553f3bc28701e8c2a10d11b96a2bb7c1939))
* Added options to customize and hide plan labels in Account Settings ([#162](https://github.com/oneulddu/Retrine/issues/162)) ([4d7c48f](https://github.com/oneulddu/Retrine/commit/4d7c48fab7000fde1af7b419838c58b39995dca1))
* Stop all track lyrics hook idle tasks in the background ([#157](https://github.com/oneulddu/Retrine/issues/157)) ([5c42d26](https://github.com/oneulddu/Retrine/commit/5c42d265920486bb1f1e81e6fb46cef69d369ed6))
* Added space between artist photo and name ([#165](https://github.com/oneulddu/Retrine/issues/165)) ([460dc20](https://github.com/oneulddu/Retrine/commit/460dc20cea5dc65a32c5a1fde34f6e9340284d21))
* Support hiding individual releases on artist profiles ([#163](https://github.com/oneulddu/Retrine/issues/163)) ([8c0f5dd](https://github.com/oneulddu/Retrine/commit/8c0f5ddc0735b1ef7feb99be7618305f553e188d))
* Added ALSong lyrics provider and manual search ([#152](https://github.com/oneulddu/Retrine/issues/152)) ([d282d77](https://github.com/oneulddu/Retrine/commit/d282d7706e4069827c2018a9d77057b55a3f12be))
* Adjusted header space to match album cover aspect ratio ([#165](https://github.com/oneulddu/Retrine/issues/165)) ([e0c7e25](https://github.com/oneulddu/Retrine/commit/e0c7e259e883979c0f8b82eeb79515b2f1447569))
* Center album track numbers in a fixed column ([#154](https://github.com/oneulddu/Retrine/issues/154)) ([66b76e1](https://github.com/oneulddu/Retrine/commit/66b76e185aca619837a7ee61712d19d6b0d9fdb1))
* Align emoji titles and current track row to the same column ([#154](https://github.com/oneulddu/Retrine/issues/154)) ([8dd74d2](https://github.com/oneulddu/Retrine/commit/8dd74d2aa62343f0f3c3d947901313d43c8d7a26))
* Fixed missing initial collapse of the small storage filter bar and corrected header order ([#161](https://github.com/oneulddu/Retrine/issues/161)) ([971e08e](https://github.com/oneulddu/Retrine/commit/971e08e6620d0623eb53883c3a1ecf055da4a64a))
* Clean up lock screen track-skip cover, fluid background, and badges ([#154](https://github.com/oneulddu/Retrine/issues/154)) ([3b89a38](https://github.com/oneulddu/Retrine/commit/3b89a38898381a8cbc9815a3998f62fb20a6f471))
* Prevent top corners of the expanded playback bar from clipping when dragging ([#154](https://github.com/oneulddu/Retrine/issues/154)) ([9167486](https://github.com/oneulddu/Retrine/commit/91674860d396f3f0c07bd2c948bbda4c44c8ad98))
* Redesigned karaoke icon; improved gestures and transition animations. ([#158](https://github.com/oneulddu/Retrine/issues/158)) ([b28d0d0](https://github.com/oneulddu/Retrine/commit/b28d0d07e0c14b35f18a8b5a599d910d0f5413e6))
* Removed empty space before the inline badge in front of the artist in the redesigned mini-player ([#159](https://github.com/oneulddu/Retrine/issues/159)) ([46064ff](https://github.com/oneulddu/Retrine/commit/46064ffbf28aae6bbd3dc6b355a4ad9276199d64))
* Improved animated artwork consistency across the full-screen cover and lock screen. ([#160](https://github.com/oneulddu/Retrine/issues/160)) ([42354f8](https://github.com/oneulddu/Retrine/commit/42354f8c3fa208a85273eaca9ee16b657a15e3a3))
* Immediately release animated cover decoder on paused previews ([555e2f8](https://github.com/oneulddu/Retrine/commit/555e2f864ee56e17b355bc633c4a8f529c3c4913))
* Adjusted the vertical height of chapter titles between podcast playback times ([#156](https://github.com/oneulddu/Retrine/issues/156)) ([8b5c5bf](https://github.com/oneulddu/Retrine/commit/8b5c5bf019776ce2caeff2680641804ba345e4c0))

## [1.0.1-beta.15](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.14...v1.0.1-beta.15) (2026-12-10)


### Fixes

* [#151](https://github.com/oneulddu/Retrine/issues/151) 변경을 따라 CI 하네스 5건 복구 ([f59c9fc](https://github.com/oneulddu/Retrine/commit/f59c9fcd92b533d5c8c01ff8b4e7e1bcee05edb8))
* 1.2배속 초과 재생 시 믹서 토큰 버킷 제한이 끊김을 유발하지 않도록 보정 ([cfe62ee](https://github.com/oneulddu/Retrine/commit/cfe62ee9e53f67472a8250a236b10d6642032907))
* AI DJ 플레이어 열 때 레이아웃 무한 반복 해소 ([8e399fc](https://github.com/oneulddu/Retrine/commit/8e399fc924c5a344eab7464fcca3326044410a88))
* extract-flags 임시 바이너리 디렉터리 누수 제거 ([3053c90](https://github.com/oneulddu/Retrine/commit/3053c9048185364a3f3c3bcb2f64205664402e87))
* field-check.sh의 모든 바이너리를 .app 번들로 통일 ([04cc237](https://github.com/oneulddu/Retrine/commit/04cc23760ea6ef2df36d1d8e904d75af814210ba))
* floating-pills-check.sh의 삼중 따옴표 제거로 하네스 계획 감사 복구 ([4b78388](https://github.com/oneulddu/Retrine/commit/4b78388162a5dc4135b3049a6a84724e9c4fc554))
* iOS 18 네비게이션 바 클래스·뒤로가기 및 아티스트 좋아요 클리핑 수정 ([#142](https://github.com/oneulddu/Retrine/issues/142)) ([8d04ba4](https://github.com/oneulddu/Retrine/commit/8d04ba41572cf29b0c736fd59ab52794521b28bb))
* Live Activity 반복 전환에 Spotify 통합 옵션 요청을 사용 ([e214674](https://github.com/oneulddu/Retrine/commit/e21467414045ae577c0dd8b3b166e3a821b6b056))
* Live Activity 유휴 보고 재틱 방지 및 대기열 표시 메타데이터 비교 보완 ([5ec9ef8](https://github.com/oneulddu/Retrine/commit/5ec9ef80fd6b7dbf9f355dfe817e822452ff14c8))
* Live Activity가 변경 없는 플레이어 보고에 재실행되지 않도록 필터링 ([011538b](https://github.com/oneulddu/Retrine/commit/011538b6237c061fd4c686e0990bfa040be7346c))
* lyric preview margin 하네스의 가림 상태 선언 추출 ([c39f295](https://github.com/oneulddu/Retrine/commit/c39f2953f3cec4439ef5842dd3b683d0b1faf75c))
* Pixie 다운로드 곡의 오프라인 가사 저장을 추가 ([bed5796](https://github.com/oneulddu/Retrine/commit/bed5796142255907034c66e3cbcc53a21a4877bb))
* Pixie 오프라인 가사 삭제 검증에서 컬렉션 단위 중단을 제거 ([62be844](https://github.com/oneulddu/Retrine/commit/62be8448fa42f84c1228d90639a7323ce8a1001e))
* Pixie 오프라인 가사 삭제 세대를 요청 시점 기준으로 고정 ([b8a7630](https://github.com/oneulddu/Retrine/commit/b8a76309542237ae08758e9c6c546628a570ba1c))
* Pixie 오프라인 가사의 삭제 검증·세대 무효화·잠금 재개를 보강 ([ef2e651](https://github.com/oneulddu/Retrine/commit/ef2e6515d747c0ac718f5eca4171e669e049b41c))
* 가로 가사 종료 시 컨트롤러를 해제하고 다운로드 회전 주사율을 제한 ([ca0d452](https://github.com/oneulddu/Retrine/commit/ca0d4524cd3c4f8de8f1c4c7176e08264862b42d))
* 가로·와이드 가사 오프라인 전환과 커버 공간 보완 ([f2f9609](https://github.com/oneulddu/Retrine/commit/f2f96091c2d40db94bead2b87c4bf29d896205d8))
* 가사 50ms 흔들림·마퀴 위상·App Group 실패 처리 정리 ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([d6ca572](https://github.com/oneulddu/Retrine/commit/d6ca572d7d2185f86d5f59fdecf2b30ade7f1659))
* 가사 한 줄이 꺼지면 커버를 제 크기로 표시 ([22e1844](https://github.com/oneulddu/Retrine/commit/22e1844082fb6204383503b1d40eb4f3d15252f1))
* 가사 화면의 임시 가림이 커버 자리 판단을 바꾸지 않도록 ([f97748c](https://github.com/oneulddu/Retrine/commit/f97748c9b998491ff3cfe33cf73cfb6352606f7e))
* 가사를 닫을 때 커버가 제 크기로 돌아오도록 ([f03f361](https://github.com/oneulddu/Retrine/commit/f03f361a1a085e1e4508b0cf57243ca9f9ef0afe))
* 검색 추천어가 보일 때도 상위 결과 색상 적용 ([#153](https://github.com/oneulddu/Retrine/issues/153)) ([1da0dcb](https://github.com/oneulddu/Retrine/commit/1da0dcb89af151ea9423584c8b5dbed43e9fc763))
* 꺼진 오디오 경로·중복 출력 감시·무손실 무음 진입 정리 ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([7cadf89](https://github.com/oneulddu/Retrine/commit/7cadf89fae687911c482660ec9a35fac47c110a3))
* 모드 전환·가사 열림 중 가림 상태 및 플로팅 페이드 동기화 보강 ([4b8daaf](https://github.com/oneulddu/Retrine/commit/4b8daaf5f36fc238d24f6bdbbdc98c975b304f70))
* 백그라운드 가사 단어 싱크 재조회 및 설정 미리보기 활성 차단 ([#147](https://github.com/oneulddu/Retrine/issues/147)) ([cb3cac0](https://github.com/oneulddu/Retrine/commit/cb3cac0076b542b17f094bf57d14e2b01620c07f))
* 백그라운드 가사 조회·단절 재시도·취소·429 격리 정리 ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([cc9f49e](https://github.com/oneulddu/Retrine/commit/cc9f49e0938525f0025e7d3b38b944b1435b601b))
* 백그라운드 오디오·네트워크·플레이어 UI 비활성 작업 절감 ([#146](https://github.com/oneulddu/Retrine/issues/146)) ([6bc1150](https://github.com/oneulddu/Retrine/commit/6bc1150bbb6dc266c44386d9014cea92b32a4e98))
* 비활성 중 Spotify 가사 시계·가사 레이아웃 정지 ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([f7432bc](https://github.com/oneulddu/Retrine/commit/f7432bcb58d40b814f13fa5547778b410ea730d3))
* 시뮬레이터 테스트 음소거용 driver gain 명령을 추가 ([24bdf0a](https://github.com/oneulddu/Retrine/commit/24bdf0a9b9f6ccaec5e7b915b1501082ad2ec9a1))
* 아트워크·애니메이션 커버 조회·매칭·복구 안정성 개선 ([94f93b8](https://github.com/oneulddu/Retrine/commit/94f93b87052b599aa493a035862302a03c564f0d))
* 오프라인 가사 열린 상태에서 곡 전환 시 썸네일·배경색 갱신 ([e5738de](https://github.com/oneulddu/Retrine/commit/e5738de4ef82b857fa6358338f0675a0a8558a8f))
* 오프라인에서도 가사 버튼이 가사를 열도록 ([5424fe3](https://github.com/oneulddu/Retrine/commit/5424fe390889e2c61ede85e167efde480dbd761f))
* 잠금 중 DJ 세트 전환 완료 시 숨겨진 대기열 버튼 재그리기를 보류 ([93496d8](https://github.com/oneulddu/Retrine/commit/93496d84a957e1ebcbe31cace417bbb21d5fe863))
* 재설계 플레이어 AI DJ·뮤직비디오·팟캐스트 레이아웃 통일 ([#149](https://github.com/oneulddu/Retrine/issues/149)) ([398c0aa](https://github.com/oneulddu/Retrine/commit/398c0aa4e378cbb098549c2a947fc24e0fca91ec))
* 재설계 플레이어 오디오·뮤직비디오 전환 시 버튼·아이콘 복구 ([458a054](https://github.com/oneulddu/Retrine/commit/458a0544021acc51c71de53b0019e0062af9f82e))
* 커버 자리 예약 재진입과 CI 하네스 스텁 복구 ([4b4d8e0](https://github.com/oneulddu/Retrine/commit/4b4d8e050d2202d628be289454e6df0387a86c94))
* 화면 꺼짐 중 백그라운드 작업 줄이기 ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([2ed8d66](https://github.com/oneulddu/Retrine/commit/2ed8d6630077531221180f49f092f7629a3da26e))


### Performance

* OfflineCompanion dyld 이미지 탐색 세대 캐싱 ([e62a4c9](https://github.com/oneulddu/Retrine/commit/e62a4c90bea4415399928c58160943ba1971a494))
* SGPrefs·SGLocalize·SGGlass 핫패스 조회 캐싱 ([379eddc](https://github.com/oneulddu/Retrine/commit/379eddcf5bc1319a1c0cf58a6543fc8407b63895))
* SGRebind 이미지별 Mach-O 배치 리바인딩 및 캐싱 ([794ea33](https://github.com/oneulddu/Retrine/commit/794ea33781baee761f2696a74236a397569d8386))
* 가사 렌더링·애니메이션 커버·아티스트 블러·UI 스크롤 최적화 ([0fd525e](https://github.com/oneulddu/Retrine/commit/0fd525edda1049597f4890d623c7f23f2e2d0a76))
* 빌드·저장소 검사·하네스 실행 속도 최적화 ([ceb4a75](https://github.com/oneulddu/Retrine/commit/ceb4a75a2e855cec77fec8365fe842ea0a060483))
* 설정 진입 시 objc_getClassList 메인 스레드 hang 제거 ([0aee76e](https://github.com/oneulddu/Retrine/commit/0aee76e6046ff774d51dc989dce492c996d19205))
* 설정 화면·검색·WireGuard 설정 UI 핫패스 최적화 ([c89999e](https://github.com/oneulddu/Retrine/commit/c89999e9008bc1fbfc089c3777dcc349b02d49f2))
* 저장소·파서·캐시맵·AppGroups·LiveActivity 병목 최적화 ([7f301dd](https://github.com/oneulddu/Retrine/commit/7f301dd2f4746c470b196e50433b5aeef01a4e30))

<!-- en -->
**English**

### Fixes

* Restore 5 CI harnesses following changes in [#151](https://github.com/oneulddu/Retrine/issues/151) ([f59c9fc](https://github.com/oneulddu/Retrine/commit/f59c9fcd92b533d5c8c01ff8b4e7e1bcee05edb8))
* Adjusted mixer token bucket limits to prevent stuttering when playing above 1.2x speed ([cfe62ee](https://github.com/oneulddu/Retrine/commit/cfe62ee9e53f67472a8250a236b10d6642032907))
* Resolved infinite layout loops when opening the AI DJ player ([8e399fc](https://github.com/oneulddu/Retrine/commit/8e399fc924c5a344eab7464fcca3326044410a88))
* Fix temporary binary directory leak in extract-flags ([3053c90](https://github.com/oneulddu/Retrine/commit/3053c9048185364a3f3c3bcb2f64205664402e87))
* Unified all binaries in field-check.sh into .app bundles ([04cc237](https://github.com/oneulddu/Retrine/commit/04cc23760ea6ef2df36d1d8e904d75af814210ba))
* Restore harness plan audit by removing triple quotes from floating-pills-check.sh ([4b78388](https://github.com/oneulddu/Retrine/commit/4b78388162a5dc4135b3049a6a84724e9c4fc554))
* Fixed iOS 18 navigation bar class, back button, and artist like clipping. ([#142](https://github.com/oneulddu/Retrine/issues/142)) ([8d04ba4](https://github.com/oneulddu/Retrine/commit/8d04ba41572cf29b0c736fd59ab52794521b28bb))
* Used Spotify integration option requests for repeated Live Activity transitions ([e214674](https://github.com/oneulddu/Retrine/commit/e21467414045ae577c0dd8b3b166e3a821b6b056))
* Prevented Live Activity idle re-ticks and improved queue display metadata comparisons ([5ec9ef8](https://github.com/oneulddu/Retrine/commit/5ec9ef80fd6b7dbf9f355dfe817e822452ff14c8))
* Filtered Live Activities to prevent re-triggering on unchanged player reports ([011538b](https://github.com/oneulddu/Retrine/commit/011538b6237c061fd4c686e0990bfa040be7346c))
* Extract occlusion state declaration from the lyric preview margin harness ([c39f295](https://github.com/oneulddu/Retrine/commit/c39f2953f3cec4439ef5842dd3b683d0b1faf75c))
* Added offline lyrics saving for downloaded Pixie songs ([bed5796](https://github.com/oneulddu/Retrine/commit/bed5796142255907034c66e3cbcc53a21a4877bb))
* Removed collection-level aborts during Pixie offline lyrics deletion validation ([62be844](https://github.com/oneulddu/Retrine/commit/62be8448fa42f84c1228d90639a7323ce8a1001e))
* Pinned the Pixie offline lyrics deletion generation to the time of request ([b8a7630](https://github.com/oneulddu/Retrine/commit/b8a76309542237ae08758e9c6c546628a570ba1c))
* Enhanced deletion validation, generation invalidation, and lock resumption for Pixie offline lyrics ([ef2e651](https://github.com/oneulddu/Retrine/commit/ef2e6515d747c0ac718f5eca4171e669e049b41c))
* Released the controller and capped download spinner refresh rates when exiting landscape lyrics ([ca0d452](https://github.com/oneulddu/Retrine/commit/ca0d4524cd3c4f8de8f1c4c7176e08264862b42d))
* Improved offline transitions and cover art spacing in landscape and wide lyrics views ([f2f9609](https://github.com/oneulddu/Retrine/commit/f2f96091c2d40db94bead2b87c4bf29d896205d8))
* Cleaned up 50ms lyric jitter, marquee phase, and App Group failure handling ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([d6ca572](https://github.com/oneulddu/Retrine/commit/d6ca572d7d2185f86d5f59fdecf2b30ade7f1659))
* Restored full cover art size when one-line lyrics is disabled ([22e1844](https://github.com/oneulddu/Retrine/commit/22e1844082fb6204383503b1d40eb4f3d15252f1))
* Prevented temporary lyrics occlusion from altering cover layout positioning ([f97748c](https://github.com/oneulddu/Retrine/commit/f97748c9b998491ff3cfe33cf73cfb6352606f7e))
* Ensured cover art returns to its original size upon closing lyrics ([f03f361](https://github.com/oneulddu/Retrine/commit/f03f361a1a085e1e4508b0cf57243ca9f9ef0afe))
* Apply top result color even when search suggestions are visible ([#153](https://github.com/oneulddu/Retrine/issues/153)) ([1da0dcb](https://github.com/oneulddu/Retrine/commit/1da0dcb89af151ea9423584c8b5dbed43e9fc763))
* Cleaned up inactive audio routes, duplicate output monitoring, and lossless silence transitions ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([7cadf89](https://github.com/oneulddu/Retrine/commit/7cadf89fae687911c482660ec9a35fac47c110a3))
* Enhanced floating fade and occlusion state synchronization during mode transitions and lyrics opening ([4b8daaf](https://github.com/oneulddu/Retrine/commit/4b8daaf5f36fc238d24f6bdbbdc98c975b304f70))
* Re-fetch background lyric word sync and block settings preview activation ([#147](https://github.com/oneulddu/Retrine/issues/147)) ([cb3cac0](https://github.com/oneulddu/Retrine/commit/cb3cac0076b542b17f094bf57d14e2b01620c07f))
* Cleaned up background lyric lookup, disconnect retries, cancellation, and 429 isolation ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([cc9f49e](https://github.com/oneulddu/Retrine/commit/cc9f49e0938525f0025e7d3b38b944b1435b601b))
* Reduced background audio, network, and inactive player UI operations. ([#146](https://github.com/oneulddu/Retrine/issues/146)) ([6bc1150](https://github.com/oneulddu/Retrine/commit/6bc1150bbb6dc266c44386d9014cea92b32a4e98))
* Paused Spotify lyric clock and lyric layout during inactivity ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([f7432bc](https://github.com/oneulddu/Retrine/commit/f7432bcb58d40b814f13fa5547778b410ea730d3))
* Added a driver gain command to mute simulator tests ([24bdf0a](https://github.com/oneulddu/Retrine/commit/24bdf0a9b9f6ccaec5e7b915b1501082ad2ec9a1))
* Improved stability for artwork and animated cover lookup, matching, and recovery. ([94f93b8](https://github.com/oneulddu/Retrine/commit/94f93b87052b599aa493a035862302a03c564f0d))
* Updated thumbnails and background colors when switching tracks with offline lyrics open ([e5738de](https://github.com/oneulddu/Retrine/commit/e5738de4ef82b857fa6358338f0675a0a8558a8f))
* Allowed the lyrics button to open lyrics while offline ([5424fe3](https://github.com/oneulddu/Retrine/commit/5424fe390889e2c61ede85e167efde480dbd761f))
* Deferred redrawing hidden queue buttons upon completing DJ set transitions while locked ([93496d8](https://github.com/oneulddu/Retrine/commit/93496d84a957e1ebcbe31cace417bbb21d5fe863))
* Redesigned player with a unified layout for AI DJ, music videos, and podcasts. ([#149](https://github.com/oneulddu/Retrine/issues/149)) ([398c0aa](https://github.com/oneulddu/Retrine/commit/398c0aa4e378cbb098549c2a947fc24e0fca91ec))
* Restored buttons and icons when switching between audio and music video in the redesigned player ([458a054](https://github.com/oneulddu/Retrine/commit/458a0544021acc51c71de53b0019e0062af9f82e))
* Cover seat reservation re-entrancy and CI harness stub restoration ([4b4d8e0](https://github.com/oneulddu/Retrine/commit/4b4d8e050d2202d628be289454e6df0387a86c94))
* Reduce background tasks while the screen is off ([#151](https://github.com/oneulddu/Retrine/issues/151)) ([2ed8d66](https://github.com/oneulddu/Retrine/commit/2ed8d6630077531221180f49f092f7629a3da26e))

### Performance

* Generation-based dyld image lookup caching for OfflineCompanion ([e62a4c9](https://github.com/oneulddu/Retrine/commit/e62a4c90bea4415399928c58160943ba1971a494))
* Hot-path lookup caching for SGPrefs, SGLocalize, and SGGlass ([379eddc](https://github.com/oneulddu/Retrine/commit/379eddcf5bc1319a1c0cf58a6543fc8407b63895))
* Per-image Mach-O batch rebinding and caching in SGRebind ([794ea33](https://github.com/oneulddu/Retrine/commit/794ea33781baee761f2696a74236a397569d8386))
* Optimized lyrics rendering, animated covers, artist blur, and UI scrolling ([0fd525e](https://github.com/oneulddu/Retrine/commit/0fd525edda1049597f4890d623c7f23f2e2d0a76))
* Optimized build, repository check, and test harness execution speeds ([ceb4a75](https://github.com/oneulddu/Retrine/commit/ceb4a75a2e855cec77fec8365fe842ea0a060483))
* Fixed main thread hang in objc_getClassList when entering Settings. ([0aee76e](https://github.com/oneulddu/Retrine/commit/0aee76e6046ff774d51dc989dce492c996d19205))
* Hot-path optimizations for Settings, Search, and WireGuard configuration UI ([c89999e](https://github.com/oneulddu/Retrine/commit/c89999e9008bc1fbfc089c3777dcc349b02d49f2))
* Bottleneck optimizations for storage, parsers, cache maps, App Groups, and Live Activities ([7f301dd](https://github.com/oneulddu/Retrine/commit/7f301dd2f4746c470b196e50433b5aeef01a4e30))

## [1.0.1-beta.14](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.13...v1.0.1-beta.14) (2026-12-08)


### Fixes

* iOS 26 미만 레거시 글래스 제목 가림과 뒤로 버튼 타원 깨짐 수정 ([#142](https://github.com/oneulddu/Retrine/issues/142)) ([6c27f91](https://github.com/oneulddu/Retrine/commit/6c27f91e62dff332c34ea1e35f13eec81c5614b4))
* QQ·NetEase 가사, 플레이어 메뉴 아이콘, 설정 지연 수정 ([#145](https://github.com/oneulddu/Retrine/issues/145)) ([33b48dc](https://github.com/oneulddu/Retrine/commit/33b48dc3abe56f3dc4f9694b320da0c0eaf8815f))
* 가사 화면 꺼짐 방지 재고정 및 설정 검색 진입 시 New 배지 해제 ([25dfe23](https://github.com/oneulddu/Retrine/commit/25dfe23b5c71dedf0aac8f16c3b22ec8013da589))
* 글꼴 가져오기 선택 창을 복사 모드로 전환해 파일 전달 호환성 개선 ([#142](https://github.com/oneulddu/Retrine/issues/142)) ([3c35bef](https://github.com/oneulddu/Retrine/commit/3c35bef4d8da5ec465db8c21b17a33d539e9f9bb))
* 글꼴 가져오기에서 선택 창 닫힘과 알림 표시 순서 수정 ([#142](https://github.com/oneulddu/Retrine/issues/142)) ([e7819ee](https://github.com/oneulddu/Retrine/commit/e7819ee93213297730e6580ee53d8c3d08f02217))
* 백그라운드 재생 시 가사·방향 센서·재생 횟수·리포트 유휴 작업 축소 ([#144](https://github.com/oneulddu/Retrine/issues/144)) ([64adb3d](https://github.com/oneulddu/Retrine/commit/64adb3ddf582aa88016f57917d6e0e23e13d7d09))
* 아티스트 로고 읽기 격리 회귀 및 CI 하네스 5건 수정 ([396f05c](https://github.com/oneulddu/Retrine/commit/396f05c439db00b52d4d7ee704a4548c321ecc0a))
* 아티스트·플레이리스트 하단 페이드, 이모지 틴트, 재생 표시 정렬 수정 ([#143](https://github.com/oneulddu/Retrine/issues/143)) ([a6bf4db](https://github.com/oneulddu/Retrine/commit/a6bf4dbc5729016de41f3fc694bed7b0c9f24bd3))
* 앨범 스크롤 흐림·콜드 스타트 배치·재생 바 끝단·플루이드 전환 개선 ([#143](https://github.com/oneulddu/Retrine/issues/143)) ([141bbe0](https://github.com/oneulddu/Retrine/commit/141bbe0753904ef87e2a4a0bd74a0449915fb654))
* 앨범 트랙 번호 재생 표시 겹침 수정 및 보조 투명도 적용 ([#140](https://github.com/oneulddu/Retrine/issues/140)) ([7066965](https://github.com/oneulddu/Retrine/commit/706696533eeddac1329f0d0378cf860b75642829))
* 재설계 라이브러리 생성 시트에서 이름 입력 화면이 1초 뒤 닫히는 문제 수정 ([#137](https://github.com/oneulddu/Retrine/issues/137)) ([7b1f479](https://github.com/oneulddu/Retrine/commit/7b1f4792431cf3d82c6e1192881eeca29f8af3ff))
* 재설계 쇼 컨트롤·필터 배경·앨범 자막·재생 행 틴트·iPad ⋯ 위치 보강 ([9718676](https://github.com/oneulddu/Retrine/commit/9718676b350ffdf40ca1024d0d3151aaf3b3735b))
* 재설계 플레이리스트 스크롤 나란히 배치 이탈·상단 클리핑 수정 ([09664dc](https://github.com/oneulddu/Retrine/commit/09664dc048b8d49a96637404b46e5f16e2aa777f))
* 재설계 플레이리스트 저장 표시에도 화면 모양 저장 표시 설정 적용 ([#139](https://github.com/oneulddu/Retrine/issues/139)) ([a9a192c](https://github.com/oneulddu/Retrine/commit/a9a192c340a66089b1fcdf28229b8e4495af3685))
* 재설계 홈 팔로잉·커버 틴트·대본 버튼·강조색 글래스·로고 배경 제거·출력별 내장 프리셋 추가 ([cacf5c4](https://github.com/oneulddu/Retrine/commit/cacf5c4f3f70f6c2a24029b5d9f7d12c7faf98d1))
* 중국어 가사 한자 매칭 보강 및 오프라인 가사 캐시 신선도·선택 서명 추가 ([e517d0d](https://github.com/oneulddu/Retrine/commit/e517d0d38e812a5a5e28a10061fa12845787cf11))

<!-- en -->
**English**

### Fixes

* Fixed legacy glass title occlusion and back button oval clipping on iOS versions below 26 ([#142](https://github.com/oneulddu/Retrine/issues/142)) ([6c27f91](https://github.com/oneulddu/Retrine/commit/6c27f91e62dff332c34ea1e35f13eec81c5614b4))
* Fixed QQ·NetEase lyrics, player menu icons, and settings delay ([#145](https://github.com/oneulddu/Retrine/issues/145)) ([33b48dc](https://github.com/oneulddu/Retrine/commit/33b48dc3abe56f3dc4f9694b320da0c0eaf8815f))
* Restored lyrics screen sleep prevention and cleared the New badge upon entering Settings Search ([25dfe23](https://github.com/oneulddu/Retrine/commit/25dfe23b5c71dedf0aac8f16c3b22ec8013da589))
* Switched the font import picker to copy mode to improve file transfer compatibility ([#142](https://github.com/oneulddu/Retrine/issues/142)) ([3c35bef](https://github.com/oneulddu/Retrine/commit/3c35bef4d8da5ec465db8c21b17a33d539e9f9bb))
* Fixed the order of picker dismissal and alert display during font import ([#142](https://github.com/oneulddu/Retrine/issues/142)) ([e7819ee](https://github.com/oneulddu/Retrine/commit/e7819ee93213297730e6580ee53d8c3d08f02217))
* Reduced idle tasks for lyrics, orientation sensor, play count, and reports during background playback. ([#144](https://github.com/oneulddu/Retrine/issues/144)) ([64adb3d](https://github.com/oneulddu/Retrine/commit/64adb3ddf582aa88016f57917d6e0e23e13d7d09))
* Fixed artist logo read isolation regression and 5 CI harness issues ([396f05c](https://github.com/oneulddu/Retrine/commit/396f05c439db00b52d4d7ee704a4548c321ecc0a))
* Fixed artist and playlist bottom fade, emoji tint, and playback indicator alignment. ([#143](https://github.com/oneulddu/Retrine/issues/143)) ([a6bf4db](https://github.com/oneulddu/Retrine/commit/a6bf4dbc5729016de41f3fc694bed7b0c9f24bd3))
* Improved album scroll blur, cold start layout, playback bar ends, and fluid transitions. ([#143](https://github.com/oneulddu/Retrine/issues/143)) ([141bbe0](https://github.com/oneulddu/Retrine/commit/141bbe0753904ef87e2a4a0bd74a0449915fb654))
* Fixed playback indicator overlapping album track numbers and applied secondary opacity ([#140](https://github.com/oneulddu/Retrine/issues/140)) ([7066965](https://github.com/oneulddu/Retrine/commit/706696533eeddac1329f0d0378cf860b75642829))
* Fixed an issue in the redesigned library creation sheet where the name input screen closed after 1 second ([#137](https://github.com/oneulddu/Retrine/issues/137)) ([7b1f479](https://github.com/oneulddu/Retrine/commit/7b1f4792431cf3d82c6e1192881eeca29f8af3ff))
* Polished redesigned show controls, filter backgrounds, album subtitles, playback row tint, and iPad ⋯ positioning ([9718676](https://github.com/oneulddu/Retrine/commit/9718676b350ffdf40ca1024d0d3151aaf3b3735b))
* Fixed side-by-side scroll misalignment and top clipping in the redesigned playlist. ([09664dc](https://github.com/oneulddu/Retrine/commit/09664dc048b8d49a96637404b46e5f16e2aa777f))
* Applied the saved indicator display setting to redesigned playlist saved indicators ([#139](https://github.com/oneulddu/Retrine/issues/139)) ([a9a192c](https://github.com/oneulddu/Retrine/commit/a9a192c340a66089b1fcdf28229b8e4495af3685))
* Added redesigned Home Following, cover tint, script button, accent glass, logo background removal, and per-output built-in presets ([cacf5c4](https://github.com/oneulddu/Retrine/commit/cacf5c4f3f70f6c2a24029b5d9f7d12c7faf98d1))
* Improved Chinese Hanzi lyric matching, and added offline lyric cache freshness and selection signatures ([e517d0d](https://github.com/oneulddu/Retrine/commit/e517d0d38e812a5a5e28a10061fa12845787cf11))

## [1.0.1-beta.13](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.12...v1.0.1-beta.13) (2026-12-07)


### Fixes

* Connect 경로·음량 드래그·시트 가림 경계 조건 보강 ([#131](https://github.com/oneulddu/Retrine/issues/131)) ([bc70f76](https://github.com/oneulddu/Retrine/commit/bc70f763e43b34f8077cc4dd6d87a7ee6765e8aa))
* Connect 화면에서 기기 연결이 끊길 때 Spotify의 이전 기기 그림이 잠깐 비치지 않게 함 ([5e60272](https://github.com/oneulddu/Retrine/commit/5e60272f58b9a85dd12491898c0dcce84df71c40))
* Connect 화면에서 재생 표시를 겹친 뷰마다 따로 세어 기기 그림을 바꾸지 못하던 문제 수정 ([02383ca](https://github.com/oneulddu/Retrine/commit/02383ca9a62e24980cace7c98d4696ddb3b65e89))
* Connect 화면에서 재생이 멈춰 재생 표시가 없을 때도 기기 그림을 바꾸게 함 ([2c2caf1](https://github.com/oneulddu/Retrine/commit/2c2caf12c8dce592a6b0298fd2b7d83ad6ef8eab))
* DJ 이전 곡 복귀 후 원곡 건너뜀과 대기열 표시 누락 수정 ([#124](https://github.com/oneulddu/Retrine/issues/124)) ([0debd67](https://github.com/oneulddu/Retrine/commit/0debd676fdc754cc3f7a59ce65abaf504d9989bf))
* DJ 큐 훅이 일반 Spotify 큐의 곡 재정렬을 막는 문제 수정 ([#125](https://github.com/oneulddu/Retrine/issues/125)) ([687e80e](https://github.com/oneulddu/Retrine/commit/687e80e2d75aa335d4a1f59339200d142b9886d2))
* explicit·clean 쌍 앨범의 애니메이션 커버 누락 수정 ([#133](https://github.com/oneulddu/Retrine/issues/133)) ([5ad0c92](https://github.com/oneulddu/Retrine/commit/5ad0c9218a39eef061f8a81d5f918f541fe3188f))
* iOS 26 미만 Home 피드 inset 계산에 UIKit 자동 조정 반영 ([3450ea1](https://github.com/oneulddu/Retrine/commit/3450ea14086b08f39107d9a9b92bc43f45ff1ac4))
* iOS 26 미만 Legacy Glass 컨트롤·알림·시트·드롭다운 메뉴 추가 ([#136](https://github.com/oneulddu/Retrine/issues/136)) ([5dd971c](https://github.com/oneulddu/Retrine/commit/5dd971c39bf6bd879b1779c00517f25c3e57941c))
* iOS 26 미만 Legacy Glass 탭바 2.0과 미니플레이어 모프 전환 추가 ([#136](https://github.com/oneulddu/Retrine/issues/136)) ([c3ed4bd](https://github.com/oneulddu/Retrine/commit/c3ed4bd5d72cca8bfb0e82232e921f1a8b31587d))
* iOS 26 미만 Legacy Glass 헤더·보조 페이지 및 Home 레이아웃 안전성 개선 ([#136](https://github.com/oneulddu/Retrine/issues/136)) ([5cde946](https://github.com/oneulddu/Retrine/commit/5cde9469a7609bd41f6acc05a82ec0b424b8ed29))
* iOS 26 미만 Legacy Liquid Glass 기반과 시작·백업 복구 추가 ([#136](https://github.com/oneulddu/Retrine/issues/136)) ([6f2dd18](https://github.com/oneulddu/Retrine/commit/6f2dd1861101f9f8c5459589b4572e6f2695c903))
* NetEase·QQ Music 가사 검색·조회 오류 수정 ([#126](https://github.com/oneulddu/Retrine/issues/126)) ([0dabe8b](https://github.com/oneulddu/Retrine/commit/0dabe8ba454aa15af727999bf40bca5dc8912f83))
* 애니메이션 커버 바 KVO 교착 및 페이드 깜빡임 수정 ([13d2c6b](https://github.com/oneulddu/Retrine/commit/13d2c6ba5355aca84a0bfebc5ff61a1c0c8f85e1))
* 음악 앱이 모델로 그리는 Apple 기기(EarPods, 보청 모드 AirPods, iPhone·iPad·Mac·Studio Display)도 Connect 화면에 제품 그림으로 보이게 함 ([fab7be2](https://github.com/oneulddu/Retrine/commit/fab7be21fb3f8b5e73b89727d4e8aa61e40c23f1))
* 이름을 바꾼 AirPods에서 하단 출력 그림이 일반 스피커로 비치던 문제 수정 ([#131](https://github.com/oneulddu/Retrine/issues/131)) ([76d3cfa](https://github.com/oneulddu/Retrine/commit/76d3cfab87831cb2b90a2823d0860a220e7f3962))
* 재설계 가사에 백킹 보컬 타이밍 표시 옵션 추가 ([#135](https://github.com/oneulddu/Retrine/issues/135)) ([2d0030f](https://github.com/oneulddu/Retrine/commit/2d0030f840f58cc612227f6254298f846aeaf8f5))
* 재설계 앨범 페이지 세로 애니메이션 커버 헤더 공간 확장 ([#132](https://github.com/oneulddu/Retrine/issues/132)) ([51ff511](https://github.com/oneulddu/Retrine/commit/51ff511fcd09cd0b68f830daa030affe2001f0ec))
* 재설계 앨범 페이지 애니메이션 커버 상단 정렬 ([#132](https://github.com/oneulddu/Retrine/issues/132)) ([dab90b7](https://github.com/oneulddu/Retrine/commit/dab90b70b2eda90fd8e5d70f229363628cfc06c1))
* 재설계 저장 표시에 하트 모양 추가 ([#130](https://github.com/oneulddu/Retrine/issues/130)) ([358fe57](https://github.com/oneulddu/Retrine/commit/358fe57150e01880ae862660f5ba1685581aedf2))
* 재설계 플레이어 기기 아이콘 깜빡임 및 일반 블루투스 고착 수정 ([#131](https://github.com/oneulddu/Retrine/issues/131)) ([ae3c962](https://github.com/oneulddu/Retrine/commit/ae3c962e0af9bc4510c4ac0027e87691db79cb36))
* 재설계 플레이어 메뉴 구성 편집과 메뉴 아이콘 토글 추가 ([#127](https://github.com/oneulddu/Retrine/issues/127)) ([c7d4707](https://github.com/oneulddu/Retrine/commit/c7d47073300580a7d5199b334ce0e4f3286080d8))
* 재설계 플레이어 추가 버튼 모양 선택(별·Spotify 체크·하트) 추가 ([#130](https://github.com/oneulddu/Retrine/issues/130)) ([174ce11](https://github.com/oneulddu/Retrine/commit/174ce1103bdfccb2b021aa30908070e548c82f2b))
* 카플레이 출력일 때 하단 출력 버튼과 Connect 화면에 자동차 대신 카플레이 그림을 쓰고 누를 때 자동차가 비치지 않게 함 ([b78190a](https://github.com/oneulddu/Retrine/commit/b78190a80a7dfa64988761128888bb53a77cde08))
* 카플레이처럼 기기 음량을 쓸 수 없는 경로에서 플레이어 음량 바가 사라지지 않고 잠긴 채 보이게 함 ([33ec9ae](https://github.com/oneulddu/Retrine/commit/33ec9ae876fc857f03bf38473d8b9781219afe57))
* 컨트롤 숨기기(제목 유지)로 가사만 남을 때 제목·커버가 위로 밀려나지 않게 고정 ([5af7b30](https://github.com/oneulddu/Retrine/commit/5af7b3087679344ee2b4cf64b88efd7260a1c988))

<!-- en -->
**English**

### Fixes

* Hardened edge cases for Connect routing, volume dragging, and sheet occlusion ([#131](https://github.com/oneulddu/Retrine/issues/131)) ([bc70f76](https://github.com/oneulddu/Retrine/commit/bc70f763e43b34f8077cc4dd6d87a7ee6765e8aa))
* Prevented Spotify's previous device glyph from flashing briefly when a device disconnects on the Connect screen ([5e60272](https://github.com/oneulddu/Retrine/commit/5e60272f58b9a85dd12491898c0dcce84df71c40))
* Fixed device glyphs not updating on the Connect screen when overlapping views counted playback indicators separately ([02383ca](https://github.com/oneulddu/Retrine/commit/02383ca9a62e24980cace7c98d4696ddb3b65e89))
* Updated device glyphs on the Connect screen even when playback is paused and no playback indicator is shown ([2c2caf1](https://github.com/oneulddu/Retrine/commit/2c2caf12c8dce592a6b0298fd2b7d83ad6ef8eab))
* Fixed skipping the original track and missing queue display after returning to a previous AI DJ track ([#124](https://github.com/oneulddu/Retrine/issues/124)) ([0debd67](https://github.com/oneulddu/Retrine/commit/0debd676fdc754cc3f7a59ce65abaf504d9989bf))
* Fixed the AI DJ queue hook blocking track reordering in the standard Spotify queue ([#125](https://github.com/oneulddu/Retrine/issues/125)) ([687e80e](https://github.com/oneulddu/Retrine/commit/687e80e2d75aa335d4a1f59339200d142b9886d2))
* Fixed missing animated covers on explicit/clean paired albums ([#133](https://github.com/oneulddu/Retrine/issues/133)) ([5ad0c92](https://github.com/oneulddu/Retrine/commit/5ad0c9218a39eef061f8a81d5f918f541fe3188f))
* Accounted for UIKit automatic inset adjustments in Home feed inset calculations below iOS 26 ([3450ea1](https://github.com/oneulddu/Retrine/commit/3450ea14086b08f39107d9a9b92bc43f45ff1ac4))
* Added Legacy Glass controls, alerts, sheets, and dropdown menus for iOS versions below 26 ([#136](https://github.com/oneulddu/Retrine/issues/136)) ([5dd971c](https://github.com/oneulddu/Retrine/commit/5dd971c39bf6bd879b1779c00517f25c3e57941c))
* Added Legacy Glass Tab Bar 2.0 and mini player morph transitions for iOS versions below 26 ([#136](https://github.com/oneulddu/Retrine/issues/136)) ([c3ed4bd](https://github.com/oneulddu/Retrine/commit/c3ed4bd5d72cca8bfb0e82232e921f1a8b31587d))
* Improved Legacy Glass headers, secondary pages, and Home layout safety below iOS 26 ([#136](https://github.com/oneulddu/Retrine/issues/136)) ([5cde946](https://github.com/oneulddu/Retrine/commit/5cde9469a7609bd41f6acc05a82ec0b424b8ed29))
* Added Legacy Liquid Glass foundation with launch and backup recovery for iOS versions below 26 ([#136](https://github.com/oneulddu/Retrine/issues/136)) ([6f2dd18](https://github.com/oneulddu/Retrine/commit/6f2dd1861101f9f8c5459589b4572e6f2695c903))
* Fixed NetEase and QQ Music lyrics search and lookup errors ([#126](https://github.com/oneulddu/Retrine/issues/126)) ([0dabe8b](https://github.com/oneulddu/Retrine/commit/0dabe8ba454aa15af727999bf40bca5dc8912f83))
* Fixed animated cover bar KVO deadlock and fade flicker ([13d2c6b](https://github.com/oneulddu/Retrine/commit/13d2c6ba5355aca84a0bfebc5ff61a1c0c8f85e1))
* Displayed product glyphs on the Connect screen for additional Apple devices modeled by the Music app (EarPods, Hearing Aid AirPods, iPhone, iPad, Mac, and Studio Display) ([fab7be2](https://github.com/oneulddu/Retrine/commit/fab7be21fb3f8b5e73b89727d4e8aa61e40c23f1))
* Fixed renamed AirPods showing a generic speaker icon in the footer output button ([#131](https://github.com/oneulddu/Retrine/issues/131)) ([76d3cfa](https://github.com/oneulddu/Retrine/commit/76d3cfab87831cb2b90a2823d0860a220e7f3962))
* Added a backing vocal timing display option to redesigned lyrics ([#135](https://github.com/oneulddu/Retrine/issues/135)) ([2d0030f](https://github.com/oneulddu/Retrine/commit/2d0030f840f58cc612227f6254298f846aeaf8f5))
* Expanded portrait animated cover header space on the redesigned album page ([#132](https://github.com/oneulddu/Retrine/issues/132)) ([51ff511](https://github.com/oneulddu/Retrine/commit/51ff511fcd09cd0b68f830daa030affe2001f0ec))
* Aligned animated covers to the top on the redesigned album page ([#132](https://github.com/oneulddu/Retrine/issues/132)) ([dab90b7](https://github.com/oneulddu/Retrine/commit/dab90b70b2eda90fd8e5d70f229363628cfc06c1))
* Added a heart shape option for redesigned saved indicators ([#130](https://github.com/oneulddu/Retrine/issues/130)) ([358fe57](https://github.com/oneulddu/Retrine/commit/358fe57150e01880ae862660f5ba1685581aedf2))
* Fixed redesigned player device icon flicker and getting stuck on the generic Bluetooth icon ([#131](https://github.com/oneulddu/Retrine/issues/131)) ([ae3c962](https://github.com/oneulddu/Retrine/commit/ae3c962e0af9bc4510c4ac0027e87691db79cb36))
* Added redesigned player menu customization and a menu icon toggle ([#127](https://github.com/oneulddu/Retrine/issues/127)) ([c7d4707](https://github.com/oneulddu/Retrine/commit/c7d47073300580a7d5199b334ce0e4f3286080d8))
* Added shape selection (star, Spotify check, heart) for the redesigned player add button ([#130](https://github.com/oneulddu/Retrine/issues/130)) ([174ce11](https://github.com/oneulddu/Retrine/commit/174ce1103bdfccb2b021aa30908070e548c82f2b))
* Showed the CarPlay glyph instead of a car icon on the footer output button and Connect screen when playing via CarPlay, preventing the car icon from flashing on tap ([b78190a](https://github.com/oneulddu/Retrine/commit/b78190a80a7dfa64988761128888bb53a77cde08))
* Kept the player volume bar visible in a locked state instead of hiding it on routes without device volume control such as CarPlay ([33ec9ae](https://github.com/oneulddu/Retrine/commit/33ec9ae876fc857f03bf38473d8b9781219afe57))
* Prevented the title and cover from shifting upward when only lyrics remain in Hide Controls (Keep Title) mode ([5af7b30](https://github.com/oneulddu/Retrine/commit/5af7b3087679344ee2b4cf64b88efd7260a1c988))

## [1.0.1-beta.12](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.11...v1.0.1-beta.12) (2026-12-05)


### Fixes

* Apple 기기 그림 권한·동시성·Connect 시트·하네스 보완 ([#122](https://github.com/oneulddu/Retrine/issues/122)) ([adce64c](https://github.com/oneulddu/Retrine/commit/adce64c3830c164fe5958b883ad5f307eefbbe5f))
* DJ 이전 곡 복귀 및 대기열 전달·복구 수정 ([#124](https://github.com/oneulddu/Retrine/issues/124)) ([9a725ff](https://github.com/oneulddu/Retrine/commit/9a725ff5deda26876e3c11d07a993dac5b2266e3))
* Fluid 배경의 visibleRect를 렌더 영역에 맞춰 잘림 수정 ([#106](https://github.com/oneulddu/Retrine/issues/106)) ([#110](https://github.com/oneulddu/Retrine/issues/110)) ([219308e](https://github.com/oneulddu/Retrine/commit/219308e1d52e52b53f51f1e09c5ffe2e7f89d0f6))
* iOS 16 모드 설정 진입 시 클래스 이름 조회 크래시 수정 ([#120](https://github.com/oneulddu/Retrine/issues/120)) ([610d7c5](https://github.com/oneulddu/Retrine/commit/610d7c52a5b7045b19ed39226f5493c6c5b1fb9e))
* Spotify 9.2.4 WireGuard 타깃 허용 및 검증 반영 ([d961293](https://github.com/oneulddu/Retrine/commit/d9612932d91352aec04c55521a99f5ac53183f21))
* state.reverse 시간순·되감기 경합·재읽기 상한 보완 ([#123](https://github.com/oneulddu/Retrine/issues/123)) ([08b744a](https://github.com/oneulddu/Retrine/commit/08b744a7ff4968eb3f594958cc0ad8d20d057d5d))
* 가로 플레이어가 덮은 세로 플레이어의 배경·클립·시각화 정지 ([#115](https://github.com/oneulddu/Retrine/issues/115)) ([#119](https://github.com/oneulddu/Retrine/issues/119)) ([0b56825](https://github.com/oneulddu/Retrine/commit/0b568256feff4444d8324c68e50cf5be12a1b8ff))
* 가사 열기 전환 중 레이아웃 재진입으로 애니메이션이 건너뛰던 문제 수정 ([#104](https://github.com/oneulddu/Retrine/issues/104)) ([#109](https://github.com/oneulddu/Retrine/issues/109)) ([b3508fe](https://github.com/oneulddu/Retrine/commit/b3508fe26aee2481687f27f152c37a6f706add7d))
* 가사 컨트롤 숨김 시 하단 탭이 탐색 대신 컨트롤을 복귀하도록 수정 ([#112](https://github.com/oneulddu/Retrine/issues/112)) ([#114](https://github.com/oneulddu/Retrine/issues/114)) ([a173722](https://github.com/oneulddu/Retrine/commit/a17372205ea1f7870e02e09ae474ff5ec2382e79))
* 로드된 앨범 트랙 행에서 반복 아티스트 이름이 숨겨지지 않던 문제 수정 ([#108](https://github.com/oneulddu/Retrine/issues/108)) ([#113](https://github.com/oneulddu/Retrine/issues/113)) ([4713794](https://github.com/oneulddu/Retrine/commit/4713794bdfc8f8cf0b6ab51b46c3d2e2771d0f0e))
* 미니 플레이어 축소와 Spotify Mix 글꼴 미적용 수정 ([#107](https://github.com/oneulddu/Retrine/issues/107)) ([#111](https://github.com/oneulddu/Retrine/issues/111)) ([fe8279f](https://github.com/oneulddu/Retrine/commit/fe8279f7819a9f4e8599b87e5957f8e8f597c3b0))
* 일시정지 유지 동시성·게인 분리·전역 훅 제거 및 하네스 보완 ([#123](https://github.com/oneulddu/Retrine/issues/123)) ([2bd04b9](https://github.com/oneulddu/Retrine/commit/2bd04b9ca561942fa708fc5d44cd6c4fb62a0c2b))
* 일시정지 중 다음·이전 곡으로 넘겨도 일시정지를 유지하는 설정 추가 ([#123](https://github.com/oneulddu/Retrine/issues/123)) ([b920ecc](https://github.com/oneulddu/Retrine/commit/b920ecc63841ae37f41eaa73f8b7fdcb1f6dfcac))
* 재설계 푸터 출력 기기 아이콘 갱신·크기·별칭 처리 보완 ([#117](https://github.com/oneulddu/Retrine/issues/117)) ([59b3fd2](https://github.com/oneulddu/Retrine/commit/59b3fd2b666591badf4a19e1ba0040748fd769dc))
* 재설계 플레이어 전환 중 CD 디스크 미표시 수정 ([#121](https://github.com/oneulddu/Retrine/issues/121)) ([547392d](https://github.com/oneulddu/Retrine/commit/547392d0965288d80ed40510bd8facba6886e020))
* 정적 배경 잉크 최종 캡처 경합 및 완료 재샘플링 보완 ([6a524fb](https://github.com/oneulddu/Retrine/commit/6a524fb16f7b1b8dee4af76c8056eb2baf5ab008))
* 탭바 축소 외부 스크롤 빠른 반환 및 부모 해제 크래시 수정 ([dc0d082](https://github.com/oneulddu/Retrine/commit/dc0d08205e8b27203a0de6a8b8d59c0fc809d2fe))
* 플레이어와 Connect 시트에 연결된 Apple 기기의 제품 그림 표시 ([#122](https://github.com/oneulddu/Retrine/issues/122)) ([2d0823f](https://github.com/oneulddu/Retrine/commit/2d0823f8e350639ae5c0e109855f19f03862257f))


### Performance

* DJ 큐·수면 타이머·리캡·Safari 유휴 작업 제거 ([8cb13ec](https://github.com/oneulddu/Retrine/commit/8cb13ec19b5628f2bb795f9a094bfff7e2e5dd74))
* 가사 저장소·PiP·잠금화면·Live Activity 전력 최적화 ([306fc14](https://github.com/oneulddu/Retrine/commit/306fc14ae3b1e5e8220d6d9f293a220595793710))
* 네이티브 화면 CPU 최적화 및 라이프사이클 버그 수정 ([f8a8f25](https://github.com/oneulddu/Retrine/commit/f8a8f254da0b650808e24aa1f7c2a1282599844d))
* 노래방 워커 100 Hz 폴링 제거 및 제어 타이머 파킹 ([8d952bd](https://github.com/oneulddu/Retrine/commit/8d952bd1df71581be81476f2bbf874d91c864601))
* 리디자인 화면 CPU·배터리 최적화 및 검색 탭 전환 수정 ([bbb5e06](https://github.com/oneulddu/Retrine/commit/bbb5e06683e404dcb267b6b27574c8cf5ddb9e2d))
* 무손실 재생 링 폴링 제거 및 스토어 이벤트 전환 ([3fb14e4](https://github.com/oneulddu/Retrine/commit/3fb14e4accea3afa77f560f8f905be2de0cf4ed2))

<!-- en -->
**English**

### Fixes

* Refined Apple device glyph permissions, concurrency, Connect sheet handling, and harness coverage ([#122](https://github.com/oneulddu/Retrine/issues/122)) ([adce64c](https://github.com/oneulddu/Retrine/commit/adce64c3830c164fe5958b883ad5f307eefbbe5f))
* Fixed AI DJ previous-track return and queue forwarding and recovery ([#124](https://github.com/oneulddu/Retrine/issues/124)) ([9a725ff](https://github.com/oneulddu/Retrine/commit/9a725ff5deda26876e3c11d07a993dac5b2266e3))
* Fixed Fluid background clipping by matching visibleRect to the render area ([#106](https://github.com/oneulddu/Retrine/issues/106)) ([#110](https://github.com/oneulddu/Retrine/issues/110)) ([219308e](https://github.com/oneulddu/Retrine/commit/219308e1d52e52b53f51f1e09c5ffe2e7f89d0f6))
* Fixed a crash when looking up class names upon opening Mod Settings on iOS 16 ([#120](https://github.com/oneulddu/Retrine/issues/120)) ([610d7c5](https://github.com/oneulddu/Retrine/commit/610d7c52a5b7045b19ed39226f5493c6c5b1fb9e))
* Allowed Spotify 9.2.4 as a WireGuard target and updated verification status ([d961293](https://github.com/oneulddu/Retrine/commit/d9612932d91352aec04c55521a99f5ac53183f21))
* Refined state.reverse chronological ordering, rewind races, and reread limits ([#123](https://github.com/oneulddu/Retrine/issues/123)) ([08b744a](https://github.com/oneulddu/Retrine/commit/08b744a7ff4968eb3f594958cc0ad8d20d057d5d))
* Stopped background, clip, and visualizer rendering on the portrait player while covered by the landscape player ([#115](https://github.com/oneulddu/Retrine/issues/115)) ([#119](https://github.com/oneulddu/Retrine/issues/119)) ([0b56825](https://github.com/oneulddu/Retrine/commit/0b568256feff4444d8324c68e50cf5be12a1b8ff))
* Fixed skipped animations caused by layout re-entry while opening lyrics ([#104](https://github.com/oneulddu/Retrine/issues/104)) ([#109](https://github.com/oneulddu/Retrine/issues/109)) ([b3508fe](https://github.com/oneulddu/Retrine/commit/b3508fe26aee2481687f27f152c37a6f706add7d))
* Restored hidden lyrics controls on bottom tap instead of seeking ([#112](https://github.com/oneulddu/Retrine/issues/112)) ([#114](https://github.com/oneulddu/Retrine/issues/114)) ([a173722](https://github.com/oneulddu/Retrine/commit/a17372205ea1f7870e02e09ae474ff5ec2382e79))
* Fixed repeated artist names not hiding in loaded album track rows ([#108](https://github.com/oneulddu/Retrine/issues/108)) ([#113](https://github.com/oneulddu/Retrine/issues/113)) ([4713794](https://github.com/oneulddu/Retrine/commit/4713794bdfc8f8cf0b6ab51b46c3d2e2771d0f0e))
* Fixed mini player collapsing and missing Spotify Mix font application ([#107](https://github.com/oneulddu/Retrine/issues/107)) ([#111](https://github.com/oneulddu/Retrine/issues/111)) ([fe8279f](https://github.com/oneulddu/Retrine/commit/fe8279f7819a9f4e8599b87e5957f8e8f597c3b0))
* Refined keep-paused-on-skip concurrency, gain isolation, global hook removal, and harness coverage ([#123](https://github.com/oneulddu/Retrine/issues/123)) ([2bd04b9](https://github.com/oneulddu/Retrine/commit/2bd04b9ca561942fa708fc5d44cd6c4fb62a0c2b))
* Added a setting to stay paused when skipping to the next or previous track ([#123](https://github.com/oneulddu/Retrine/issues/123)) ([b920ecc](https://github.com/oneulddu/Retrine/commit/b920ecc63841ae37f41eaa73f8b7fdcb1f6dfcac))
* Improved redesigned footer output device icon updates, sizing, and alias handling ([#117](https://github.com/oneulddu/Retrine/issues/117)) ([59b3fd2](https://github.com/oneulddu/Retrine/commit/59b3fd2b666591badf4a19e1ba0040748fd769dc))
* Fixed missing CD disc during redesigned player transitions ([#121](https://github.com/oneulddu/Retrine/issues/121)) ([547392d](https://github.com/oneulddu/Retrine/commit/547392d0965288d80ed40510bd8facba6886e020))
* Fixed final capture race and completion resampling for static background ink ([6a524fb](https://github.com/oneulddu/Retrine/commit/6a524fb16f7b1b8dee4af76c8056eb2baf5ab008))
* Fixed fast return on external scroll and parent-deallocation crash in tab bar collapse ([dc0d082](https://github.com/oneulddu/Retrine/commit/dc0d08205e8b27203a0de6a8b8d59c0fc809d2fe))
* Displayed connected Apple device product glyphs in the player and Connect sheet ([#122](https://github.com/oneulddu/Retrine/issues/122)) ([2d0823f](https://github.com/oneulddu/Retrine/commit/2d0823f8e350639ae5c0e109855f19f03862257f))

### Performance

* Removed idle work in DJ queue, sleep timer, recap, and Safari integration ([8cb13ec](https://github.com/oneulddu/Retrine/commit/8cb13ec19b5628f2bb795f9a094bfff7e2e5dd74))
* Optimized power usage for lyrics store, PiP, lock screen, and Live Activity ([306fc14](https://github.com/oneulddu/Retrine/commit/306fc14ae3b1e5e8220d6d9f293a220595793710))
* Optimized Native UI CPU usage and fixed lifecycle bugs ([f8a8f25](https://github.com/oneulddu/Retrine/commit/f8a8f254da0b650808e24aa1f7c2a1282599844d))
* Removed 100 Hz polling in the Sing worker and parked its control timer ([8d952bd](https://github.com/oneulddu/Retrine/commit/8d952bd1df71581be81476f2bbf874d91c864601))
* Optimized Redesigned UI CPU and battery usage and fixed Search tab switching ([bbb5e06](https://github.com/oneulddu/Retrine/commit/bbb5e06683e404dcb267b6b27574c8cf5ddb9e2d))
* Removed lossless playback ring polling and switched the store to events ([3fb14e4](https://github.com/oneulddu/Retrine/commit/3fb14e4accea3afa77f560f8f905be2de0cf4ed2))

## [1.0.1-beta.11](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.10...v1.0.1-beta.11) (2026-12-04)


### Fixes

* AI DJ 대기열·Let DJ Pick 반영 ([47ea193](https://github.com/oneulddu/Retrine/commit/47ea1939c7e7b4de39ed4b9a412f0dd0315fadc1))
* iPad 플레이어 확대 시 카드 높이 유지로 검은 지연 단축 ([#98](https://github.com/oneulddu/Retrine/issues/98)) ([#103](https://github.com/oneulddu/Retrine/issues/103)) ([1bf65be](https://github.com/oneulddu/Retrine/commit/1bf65be2183fba3e8a245b08ad71e55716955415))
* Redesigned 설정 검색창을 아래로 당겨 열도록 변경 ([#101](https://github.com/oneulddu/Retrine/issues/101)) ([#102](https://github.com/oneulddu/Retrine/issues/102)) ([eb2da95](https://github.com/oneulddu/Retrine/commit/eb2da955e744e895bd6803856f8095801a84a5ad))
* Safari 확장의 링크 지원과 1회 자동 열기 보완 ([#100](https://github.com/oneulddu/Retrine/issues/100)) ([38ccf58](https://github.com/oneulddu/Retrine/commit/38ccf5882d79e451780fea4686b52a8825544aec))
* Safari에서 Spotify 링크를 Retrine으로 여는 확장 추가 ([#100](https://github.com/oneulddu/Retrine/issues/100)) ([b67c53c](https://github.com/oneulddu/Retrine/commit/b67c53c8899388e690df522c527f89caff0b6703))
* Spotify 9.2.4 호환·광고·업셀·SongDNA·뮤직비디오 반영 ([4cfffcb](https://github.com/oneulddu/Retrine/commit/4cfffcb73af32dc392d8b7c9a15660c11369d76c))
* 메뉴·헤더 묶음·검색 카메라·Library 만들기·엔티티 정렬·Friday 링 반영 ([d15555a](https://github.com/oneulddu/Retrine/commit/d15555a007c6c0bc3b1503904d94201606487c38))
* 배속·피치 기억 타일·DJ 동작 검색·b18 기능 문서 반영 ([8250d62](https://github.com/oneulddu/Retrine/commit/8250d62ffd7e4f34c7995b0e9446550e4628bf32))
* 푸터 AirPlay·기기 색상·가사 상태·배속/피치 기억 반영 ([19cc206](https://github.com/oneulddu/Retrine/commit/19cc206f38fe44b2f3c173c6bc1fe2897f88f3e2))
* 플레이어를 닫았다 연 뒤 믹스 아트워크 전환 누락 수정 ([#91](https://github.com/oneulddu/Retrine/issues/91)) ([7b8d197](https://github.com/oneulddu/Retrine/commit/7b8d1974b9f30ea2af4b5378ded9aa930b84c2de))

<!-- en -->
**English**

### Fixes

* Added AI DJ queue support and Let DJ Pick ([47ea193](https://github.com/oneulddu/Retrine/commit/47ea1939c7e7b4de39ed4b9a412f0dd0315fadc1))
* Kept player card height steady while expanding on iPad to reduce the black flash ([#98](https://github.com/oneulddu/Retrine/issues/98)) ([#103](https://github.com/oneulddu/Retrine/issues/103)) ([1bf65be](https://github.com/oneulddu/Retrine/commit/1bf65be2183fba3e8a245b08ad71e55716955415))
* Hid the Redesigned settings search bar until pulled down ([#101](https://github.com/oneulddu/Retrine/issues/101)) ([#102](https://github.com/oneulddu/Retrine/issues/102)) ([eb2da95](https://github.com/oneulddu/Retrine/commit/eb2da955e744e895bd6803856f8095801a84a5ad))
* Improved Safari extension link coverage and single automatic handoff ([#100](https://github.com/oneulddu/Retrine/issues/100)) ([38ccf58](https://github.com/oneulddu/Retrine/commit/38ccf5882d79e451780fea4686b52a8825544aec))
* Added a Safari extension to open Spotify links in Retrine ([#100](https://github.com/oneulddu/Retrine/issues/100)) ([b67c53c](https://github.com/oneulddu/Retrine/commit/b67c53c8899388e690df522c527f89caff0b6703))
* Updated compatibility for Spotify 9.2.4 alongside ad, upsell, SongDNA, and music video improvements ([4cfffcb](https://github.com/oneulddu/Retrine/commit/4cfffcb73af32dc392d8b7c9a15660c11369d76c))
* Updated menus, grouped headers, Search camera button, Library Create, entity sorting, and Friday rings ([d15555a](https://github.com/oneulddu/Retrine/commit/d15555a007c6c0bc3b1503904d94201606487c38))
* Added speed and pitch memory tile, DJ action search, and updated feature documentation ([8250d62](https://github.com/oneulddu/Retrine/commit/8250d62ffd7e4f34c7995b0e9446550e4628bf32))
* Updated footer AirPlay route handling, device colors, lyrics state, and per-song speed and pitch memory ([19cc206](https://github.com/oneulddu/Retrine/commit/19cc206f38fe44b2f3c173c6bc1fe2897f88f3e2))
* Fixed missing mix artwork transitions after closing and reopening the player ([#91](https://github.com/oneulddu/Retrine/issues/91)) ([7b8d197](https://github.com/oneulddu/Retrine/commit/7b8d1974b9f30ea2af4b5378ded9aa930b84c2de))

## [1.0.1-beta.10](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.9...v1.0.1-beta.10) (2026-12-03)


### Fixes

* 가사·대기열 전환을 순차 페이드로, 헤더 위치 조정 ([#95](https://github.com/oneulddu/Retrine/issues/95)) ([b7505a0](https://github.com/oneulddu/Retrine/commit/b7505a0611534c88db648d0e1060f964d4ad1ce5))
* 곡 끝에서 재생 바가 멈추던 문제 수정 ([#96](https://github.com/oneulddu/Retrine/issues/96)) ([9875c2c](https://github.com/oneulddu/Retrine/commit/9875c2c519886a5d748fe690a7e1365e6b28a345))
* 대기열 곡 이동 후 목록이 비어 보이는 문제 수정 ([#87](https://github.com/oneulddu/Retrine/issues/87)) ([20b1929](https://github.com/oneulddu/Retrine/commit/20b1929d874dbe3b115bd0211fc6c7e2e5350da0))
* 대기열 맨 위에서 당길 때 플레이어가 내려가는 문제 수정 ([#93](https://github.com/oneulddu/Retrine/issues/93)) ([d4556ac](https://github.com/oneulddu/Retrine/commit/d4556ac9bf07959d6c0061219367f27cd2e8c688))
* 리디자인 플레이어에 배경·비주얼라이저 통합 시트 추가 ([190913e](https://github.com/oneulddu/Retrine/commit/190913e709cb76ff23e30f973c3239cd783859a7))
* 리디자인 플레이어에 회전 CD 커버 스타일 추가 ([a2a6a8a](https://github.com/oneulddu/Retrine/commit/a2a6a8a2d646698f92bd2fb2811efd2b46fb2ca5))
* 목록과 대기열의 재생 중 막대 표시 추가 ([caecde2](https://github.com/oneulddu/Retrine/commit/caecde208c38ee1873b698576d73661f22f5874e))
* 목록과 재생 화면에도 고른 앨범 커버 표시 ([942e471](https://github.com/oneulddu/Retrine/commit/942e47158eabfc63e055ac32c6e0c6f719499d23))
* 미니 플레이어 아티스트 표시 선택 추가 ([3197210](https://github.com/oneulddu/Retrine/commit/3197210e3145c68d2f57efca91c77108ec045c00))
* 믹스 전환 중 이전 앨범 아트워크가 다시 나타나는 문제 수정 ([#91](https://github.com/oneulddu/Retrine/issues/91)) ([ca93757](https://github.com/oneulddu/Retrine/commit/ca93757c0c7c517bd9dc05d469197b7fd25c65c8))
* 설정 가져오기에서 파일을 골라도 반응이 없던 문제 ([#94](https://github.com/oneulddu/Retrine/issues/94)) ([6e610b8](https://github.com/oneulddu/Retrine/commit/6e610b8b0dc0314494e432a7e3511ac6c2f1cdbd))
* 설정 백업에 오디오 프리셋 포함 ([9f9c166](https://github.com/oneulddu/Retrine/commit/9f9c166df42938bdf245749d2750d2d63e374568))
* 숨은 대기열에 늦게 온 곡 이동 무시 ([#87](https://github.com/oneulddu/Retrine/issues/87)) ([6395e5e](https://github.com/oneulddu/Retrine/commit/6395e5e6f0933df7f43932530e1ccc91c932ead3))
* 아티스트 커스텀 로고와 비파괴 로고 편집기 추가 ([b0c8c71](https://github.com/oneulddu/Retrine/commit/b0c8c71bd80827a8ec7f38d9a89f5e61a98a708a))
* 앨범 커버를 길게 눌러 움직이는 커버 고르기 ([fdb8d00](https://github.com/oneulddu/Retrine/commit/fdb8d009d6abe35f31604e95ecc3f966406b883d))
* 앱 소스 추가에 RyukSign 표시 ([febfbe7](https://github.com/oneulddu/Retrine/commit/febfbe715d74428864405ba366e7c5854b1bc6ea))
* 업데이트 안내의 .deb·다운로드 문구 바로잡기 ([3c5ef6b](https://github.com/oneulddu/Retrine/commit/3c5ef6baf3178a34c29617e1ad384f33ebe56024))
* 업데이트 화면에 앱 소스 추가 버튼 ([9b20dc4](https://github.com/oneulddu/Retrine/commit/9b20dc462e2b860430d447c7524d7504a351d868))
* 오디오 효과에 출력별 좌우 밸런스 추가 ([67748ff](https://github.com/oneulddu/Retrine/commit/67748ffe1cbc055debf33c57964ad4ca8cee1f69))
* 재생 바가 곡 시작과 끝에서 끊기던 문제 수정 ([#96](https://github.com/oneulddu/Retrine/issues/96)) ([c18f148](https://github.com/oneulddu/Retrine/commit/c18f148db599c81664e4d10d52aa866ba23742a9))
* 재생 바와 목록에서 로컬 움직이는 커버 재생 추가 ([6bb8e73](https://github.com/oneulddu/Retrine/commit/6bb8e7316810a97290285c95db600b483921ef59))
* 탭 바 탭별 배치·숨김·이름·아이콘 통합 편집 추가 ([acda6fa](https://github.com/oneulddu/Retrine/commit/acda6fa20c1f3653cc090214151d5ee53e6db0be))
* 플레이어 가사 버튼을 길게 눌러 가사 소스·싱크 열기 ([3e59829](https://github.com/oneulddu/Retrine/commit/3e598291b45059b50521d5ad069bd65973bc3d47))
* 플레이어 재생 바 끝점과 비정사각 커버 표시 수정 ([#94](https://github.com/oneulddu/Retrine/issues/94)) ([aadebe5](https://github.com/oneulddu/Retrine/commit/aadebe5e81bb2a5bc4c97ca16a816b32f0412c29))
* 플레이어를 끌어내릴 때 화면이 통째로 내려가게 ([#95](https://github.com/oneulddu/Retrine/issues/95)) ([54f5319](https://github.com/oneulddu/Retrine/commit/54f5319c158e28d580903531c8cafad184680ddd))

<!-- en -->
**English**

### Fixes

* Lyrics and the queue switch with a sequential fade, and the header moves into place ([#95](https://github.com/oneulddu/Retrine/issues/95)) ([b7505a0](https://github.com/oneulddu/Retrine/commit/b7505a0611534c88db648d0e1060f964d4ad1ce5))
* The progress bar no longer stops short at the end of a song ([#96](https://github.com/oneulddu/Retrine/issues/96)) ([9875c2c](https://github.com/oneulddu/Retrine/commit/9875c2c519886a5d748fe690a7e1365e6b28a345))
* The queue no longer looks empty after moving a song ([#87](https://github.com/oneulddu/Retrine/issues/87)) ([20b1929](https://github.com/oneulddu/Retrine/commit/20b1929d874dbe3b115bd0211fc6c7e2e5350da0))
* Pulling down at the top of the queue no longer lowers the player ([#93](https://github.com/oneulddu/Retrine/issues/93)) ([d4556ac](https://github.com/oneulddu/Retrine/commit/d4556ac9bf07959d6c0061219367f27cd2e8c688))
* A combined background and visualizer sheet in the redesigned player ([190913e](https://github.com/oneulddu/Retrine/commit/190913e709cb76ff23e30f973c3239cd783859a7))
* A spinning CD cover style in the redesigned player ([a2a6a8a](https://github.com/oneulddu/Retrine/commit/a2a6a8a2d646698f92bd2fb2811efd2b46fb2ca5))
* Now-playing bars in lists and the queue ([caecde2](https://github.com/oneulddu/Retrine/commit/caecde208c38ee1873b698576d73661f22f5874e))
* A chosen album cover also shows in lists and the player ([942e471](https://github.com/oneulddu/Retrine/commit/942e47158eabfc63e055ac32c6e0c6f719499d23))
* A choice of how the mini player shows the artist ([3197210](https://github.com/oneulddu/Retrine/commit/3197210e3145c68d2f57efca91c77108ec045c00))
* The previous album artwork no longer reappears during a mix transition ([#91](https://github.com/oneulddu/Retrine/issues/91)) ([ca93757](https://github.com/oneulddu/Retrine/commit/ca93757c0c7c517bd9dc05d469197b7fd25c65c8))
* Picking a file in settings import works again ([#94](https://github.com/oneulddu/Retrine/issues/94)) ([6e610b8](https://github.com/oneulddu/Retrine/commit/6e610b8b0dc0314494e432a7e3511ac6c2f1cdbd))
* Settings backups include audio presets ([9f9c166](https://github.com/oneulddu/Retrine/commit/9f9c166df42938bdf245749d2750d2d63e374568))
* Late song moves are ignored while the queue is hidden ([#87](https://github.com/oneulddu/Retrine/issues/87)) ([6395e5e](https://github.com/oneulddu/Retrine/commit/6395e5e6f0933df7f43932530e1ccc91c932ead3))
* Custom artist logos with a non-destructive logo editor ([b0c8c71](https://github.com/oneulddu/Retrine/commit/b0c8c71bd80827a8ec7f38d9a89f5e61a98a708a))
* Long-press an album cover to choose a motion cover ([fdb8d00](https://github.com/oneulddu/Retrine/commit/fdb8d009d6abe35f31604e95ecc3f966406b883d))
* RyukSign is listed when adding the app source ([febfbe7](https://github.com/oneulddu/Retrine/commit/febfbe715d74428864405ba366e7c5854b1bc6ea))
* Corrected .deb and download wording in the update notice ([3c5ef6b](https://github.com/oneulddu/Retrine/commit/3c5ef6baf3178a34c29617e1ad384f33ebe56024))
* An Add App Source button on the update screen ([9b20dc4](https://github.com/oneulddu/Retrine/commit/9b20dc462e2b860430d447c7524d7504a351d868))
* Per-output left/right balance in audio effects ([67748ff](https://github.com/oneulddu/Retrine/commit/67748ffe1cbc055debf33c57964ad4ca8cee1f69))
* The progress bar no longer cuts off at the start and end of a song ([#96](https://github.com/oneulddu/Retrine/issues/96)) ([c18f148](https://github.com/oneulddu/Retrine/commit/c18f148db599c81664e4d10d52aa866ba23742a9))
* Local motion covers play in the playback bar and lists ([6bb8e73](https://github.com/oneulddu/Retrine/commit/6bb8e7316810a97290285c95db600b483921ef59))
* Edit each tab bar tab's position, visibility, name and icon in one place ([acda6fa](https://github.com/oneulddu/Retrine/commit/acda6fa20c1f3653cc090214151d5ee53e6db0be))
* Long-press the player's lyrics button to open lyrics sources and sync ([3e59829](https://github.com/oneulddu/Retrine/commit/3e598291b45059b50521d5ad069bd65973bc3d47))
* Fixed the player progress bar's end point and non-square cover display ([#94](https://github.com/oneulddu/Retrine/issues/94)) ([aadebe5](https://github.com/oneulddu/Retrine/commit/aadebe5e81bb2a5bc4c97ca16a816b32f0412c29))
* Dragging the player down moves the whole screen ([#95](https://github.com/oneulddu/Retrine/issues/95)) ([54f5319](https://github.com/oneulddu/Retrine/commit/54f5319c158e28d580903531c8cafad184680ddd))

## [1.0.1-beta.9](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.8...v1.0.1-beta.9) (2026-11-30)


### Fixes

* Nebula 비주얼라이저 강도 조절 추가 ([#88](https://github.com/oneulddu/Retrine/issues/88)) ([20e0d07](https://github.com/oneulddu/Retrine/commit/20e0d07e2db437e89d1c441f2eb5f9622cdf5c02))
* 대기열 곡 이동 후 멈춤 진단 로그 추가 ([#87](https://github.com/oneulddu/Retrine/issues/87)) ([d2d447b](https://github.com/oneulddu/Retrine/commit/d2d447b4d9dcd3f25547a505867bec768c775528))
* 대기열 손잡이를 당겨도 플레이어가 닫히지 않게 ([#87](https://github.com/oneulddu/Retrine/issues/87)) ([768fb7b](https://github.com/oneulddu/Retrine/commit/768fb7b0080cb24fbbb1bba3ca79342a420d84e0))
* 리디자인 유해 콘텐츠 배지 스타일 선택 및 Live Activity E 배지 추가 ([#84](https://github.com/oneulddu/Retrine/issues/84)) ([113ca2e](https://github.com/oneulddu/Retrine/commit/113ca2e91175e2ab96bf81ae2ea5b43d9616b0d8))
* 설정 개편 남은 정리와 WireGuard 설정 검색 추가 ([8c3fae1](https://github.com/oneulddu/Retrine/commit/8c3fae11b051d8e77307eb09f97b4bffc60cb0f6))
* 앱 전환 뒤 모션 커버 유지와 오른쪽 블러 빈틈 수정 ([#89](https://github.com/oneulddu/Retrine/issues/89)) ([2078066](https://github.com/oneulddu/Retrine/commit/207806683be0f5fae2071569d6d6876b58d2e51f))
* 음질 상세 팝오버가 유리 설정을 따르게 ([#89](https://github.com/oneulddu/Retrine/issues/89)) ([74d6a58](https://github.com/oneulddu/Retrine/commit/74d6a581a35177ff39e636564911bd47fc4c64ce))
* 커버 따라가기가 셔플·반복·Connect·대기열 아이콘 색도 반영하게 수정 ([#85](https://github.com/oneulddu/Retrine/issues/85)) ([957ec24](https://github.com/oneulddu/Retrine/commit/957ec2465303020e36397cdcde4ab5d3ef49d729))
* 플레이어 위로 밀어 올린 뒤 첫 탭이 먹히지 않던 문제 ([#89](https://github.com/oneulddu/Retrine/issues/89)) ([446121e](https://github.com/oneulddu/Retrine/commit/446121e5a638840a895148144a50acc1c495ef4f))
* 한국어가 아닌 화면에서 영어 체인지로그 표시 ([4220569](https://github.com/oneulddu/Retrine/commit/422056955ab963d44afa1ef079a98cdf8b26430b))

<!-- en -->
**English**

### Fixes

* Intensity control for the Nebula visualizer ([#88](https://github.com/oneulddu/Retrine/issues/88)) ([20e0d07](https://github.com/oneulddu/Retrine/commit/20e0d07e2db437e89d1c441f2eb5f9622cdf5c02))
* Diagnostic logging for the queue stalling after a song is moved ([#87](https://github.com/oneulddu/Retrine/issues/87)) ([d2d447b](https://github.com/oneulddu/Retrine/commit/d2d447b4d9dcd3f25547a505867bec768c775528))
* Dragging a queue handle no longer closes the player ([#87](https://github.com/oneulddu/Retrine/issues/87)) ([768fb7b](https://github.com/oneulddu/Retrine/commit/768fb7b0080cb24fbbb1bba3ca79342a420d84e0))
* A choice of explicit badge style in the redesign, and an E badge in the Live Activity ([#84](https://github.com/oneulddu/Retrine/issues/84)) ([113ca2e](https://github.com/oneulddu/Retrine/commit/113ca2e91175e2ab96bf81ae2ea5b43d9616b0d8))
* The rest of the settings reorganization, and WireGuard settings in search ([8c3fae1](https://github.com/oneulddu/Retrine/commit/8c3fae11b051d8e77307eb09f97b4bffc60cb0f6))
* The motion cover stays after switching apps, and the blur reaches the right edge ([#89](https://github.com/oneulddu/Retrine/issues/89)) ([2078066](https://github.com/oneulddu/Retrine/commit/207806683be0f5fae2071569d6d6876b58d2e51f))
* The audio quality popover follows the glass settings ([#89](https://github.com/oneulddu/Retrine/issues/89)) ([74d6a58](https://github.com/oneulddu/Retrine/commit/74d6a581a35177ff39e636564911bd47fc4c64ce))
* Follow the cover also colors the shuffle, repeat, Connect and queue icons ([#85](https://github.com/oneulddu/Retrine/issues/85)) ([957ec24](https://github.com/oneulddu/Retrine/commit/957ec2465303020e36397cdcde4ab5d3ef49d729))
* The first tap works again after pushing the player up past the top ([#89](https://github.com/oneulddu/Retrine/issues/89)) ([446121e](https://github.com/oneulddu/Retrine/commit/446121e5a638840a895148144a50acc1c495ef4f))
* English release notes on screens in languages other than Korean ([4220569](https://github.com/oneulddu/Retrine/commit/422056955ab963d44afa1ef079a98cdf8b26430b))

## [1.0.1-beta.8](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.7...v1.0.1-beta.8) (2026-11-28)


### Fixes

* Apple Music 대기열 드래그·iPad 겹침 수정 및 최근 재생 표시 옵션 추가 ([#76](https://github.com/oneulddu/Retrine/issues/76)) ([234be40](https://github.com/oneulddu/Retrine/commit/234be4074ab6aa77255beadcbc9e9a1564960c11))
* 닫기 드래그·재조회·Visualizer 전환 시 플레이어 배경 깜빡임과 사라짐 수정 ([9f31efd](https://github.com/oneulddu/Retrine/commit/9f31efd57eafaeea15100882482b41bc1eabc5ef))
* 모션 아트워크 하단 거울 연장 배율을 높여 뒤집힘 윤곽 제거 ([#82](https://github.com/oneulddu/Retrine/issues/82)) ([28684b4](https://github.com/oneulddu/Retrine/commit/28684b4908fbf00769241252d8a36d351277ae2f))
* 모션 커버 카탈로그의 다중 에디션·트랙 수 매칭 보강 ([8a8e6a4](https://github.com/oneulddu/Retrine/commit/8a8e6a46e7c51dc5b0d849fff1213276615b1c34))
* 밝은 배경 음질 팝오버 유리·재생 바 세로 고정·음량 바 캡슐 잘림 수정 ([2d4daab](https://github.com/oneulddu/Retrine/commit/2d4daabe42e4a77569933882e2bc4a0b01c6147e))
* 비활성·숨김 상태의 Fluid·배경 커버 전처리 보류 ([#79](https://github.com/oneulddu/Retrine/issues/79)) ([2568d9e](https://github.com/oneulddu/Retrine/commit/2568d9e69c7a82570c4342e96baa00e4695c5589))
* 움직임 배경의 클립 없는 노래에 정지·색상·플루이드 선택 추가 ([#80](https://github.com/oneulddu/Retrine/issues/80)) ([a579193](https://github.com/oneulddu/Retrine/commit/a5791934764d46e866d0a44242c246dd9f9f4ddf))
* 음량 바 held rail 배경 갱신과 축소 중 슬라이더 추적 보강 ([c77d23e](https://github.com/oneulddu/Retrine/commit/c77d23edff63eb2b328e6e8bd2f918539a97138f))
* 잠금 화면 가사 글꼴 크기 상향 및 크기 선택 옵션 추가 ([4375244](https://github.com/oneulddu/Retrine/commit/437524412febcf2addaaea89ef60e1fd0125dfc5))
* 잠금 화면 위젯 커버 유지·앱 글꼴 반영·모션 가사 인코딩 개선 ([#81](https://github.com/oneulddu/Retrine/issues/81)) ([899714d](https://github.com/oneulddu/Retrine/commit/899714d7b82b89048010fa2569f56784face1cf7))
* 재설계 음질 상세 팝오버를 밝기 반응형 Clear Liquid Glass로 전환 ([#83](https://github.com/oneulddu/Retrine/issues/83)) ([0b0d0c0](https://github.com/oneulddu/Retrine/commit/0b0d0c08995038fe701355631549a3d954e0f12b))
* 재설계 큐 '최근 재생' 이력 보존과 '계속 재생' 전환 모션 개선 ([6f3c439](https://github.com/oneulddu/Retrine/commit/6f3c4392a61dc1662c02220b9cd242b9bd2932b8))
* 큐 재정렬 거절·닫기 취소 후 그립 소실과 중단 고착 수정 ([fa3e7fb](https://github.com/oneulddu/Retrine/commit/fa3e7fb20295ec3265421394180522ce9399c101))
* 푸터 활성 디스크 초기 정렬과 Encore 아이콘 배경 갱신 중복 렌더 제거 ([bd7e4f0](https://github.com/oneulddu/Retrine/commit/bd7e4f0aa34383b7f64256cef0a03bd3bfed932d))
* 푸터 활성 버튼의 destOut 제거 및 마스크 구멍 전환으로 검정 채움 수정 ([#83](https://github.com/oneulddu/Retrine/issues/83)) ([38e232b](https://github.com/oneulddu/Retrine/commit/38e232b26ff494449f0532c57f960bf1e5417973))
* 플레이어 UI 잉크가 배경 색감과 밝기에 반응하도록 개선 ([#82](https://github.com/oneulddu/Retrine/issues/82)) ([a4a9eb4](https://github.com/oneulddu/Retrine/commit/a4a9eb4eceb0d2c259e3b4f49703dfb2ae22e272))
* 플레이어 닫기 취소·알림 센터 전환 시 모션 커버 유지 ([0329e9a](https://github.com/oneulddu/Retrine/commit/0329e9a8ecd36b18abfda4b5034d04394c89ab60))
* 플루이드 Smooth 배경의 채도 클램프와 하단 음영을 Apple Music 색감에 맞춤 ([#82](https://github.com/oneulddu/Retrine/issues/82)) ([d7cb4a5](https://github.com/oneulddu/Retrine/commit/d7cb4a5a3708c2747807ac8cc1403716a198b22d))


### Performance

* Connect Bonjour 탐색 실패에 지수 백오프 적용 ([0c084d7](https://github.com/oneulddu/Retrine/commit/0c084d72809c3519b21b2b940f2e1c617c0ea784))
* 비활성 중 아트워크·큐·미니플레이어 갱신 보류와 가사 중복 조회 줄이기 ([4facb03](https://github.com/oneulddu/Retrine/commit/4facb03219fdd0a8a9154b34e1341894dc512c50))

## [1.0.1-beta.7](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.6...v1.0.1-beta.7) (2026-11-27)


### Fixes

* AI DJ를 열 때 빈 대기열의 레이아웃 반복으로 죽던 문제 ([098ddc3](https://github.com/oneulddu/Retrine/commit/098ddc33bb73ebf3172fe08f2b6caaf96095f44d))
* Apple Music 대기열의 손잡이 드래그와 AutoMix 토글 상태 동기화 ([#74](https://github.com/oneulddu/Retrine/issues/74)) ([0370439](https://github.com/oneulddu/Retrine/commit/037043960f51b4e07d1006ffcfd4cde7b418f568))
* Fluid 네모 조각 없애고 클립 없는 곡 배경 멈춤 추가 ([#66](https://github.com/oneulddu/Retrine/issues/66)) ([4d60954](https://github.com/oneulddu/Retrine/commit/4d609543ee3545a422c0a3f1587bd7226c053c52))
* IPA 빌드가 macOS 러너를 못 받으면 Intel 러너로 다시 빌드 ([#69](https://github.com/oneulddu/Retrine/issues/69)) ([f4bf885](https://github.com/oneulddu/Retrine/commit/f4bf8857a1113c50369098823cefaa452b263381))
* iPad을 돌리면 홈 머리 버튼이 아바타를 따라가지 않던 문제 ([66dfc1b](https://github.com/oneulddu/Retrine/commit/66dfc1b0144440433e161a2172f7e004a90e6a68))
* 볼륨을 끄면 커버 아래 틈, DJ 버튼과 가사 머리 겹침 ([#71](https://github.com/oneulddu/Retrine/issues/71)) ([64275d8](https://github.com/oneulddu/Retrine/commit/64275d88308490cb382f70e27926ceb54cb835eb))
* 설정 가져오기에서 파일 선택 뒤 반응이 없던 문제 ([#75](https://github.com/oneulddu/Retrine/issues/75)) ([21dac9f](https://github.com/oneulddu/Retrine/commit/21dac9fcb7b77712ca3640f0e1b092f28280e8e1))
* 설정 검색 기록과 번역 설정의 개편 후속 정리 ([0a98534](https://github.com/oneulddu/Retrine/commit/0a985347d2ee0365ae4eb2a2be9cd71f9e82d315))
* 설정 의존 행·경로 문구·백업 제외 정리 ([1aca697](https://github.com/oneulddu/Retrine/commit/1aca697cefb9296c45290c2abfcb1a2fdd71953c))
* 설정 첫 화면을 목적별 여섯 구역으로 정리 ([9af6032](https://github.com/oneulddu/Retrine/commit/9af6032c9afb18a1b28c4390245170118e3cdd33))
* 설정 페이지 안의 중복과 오배치 정리 ([cb9e731](https://github.com/oneulddu/Retrine/commit/cb9e7319db0c427ee47090796475976e2eabb9e8))
* 움직이는 아트워크 누락·검은 띠 고치고 Smooth 기본 ([#67](https://github.com/oneulddu/Retrine/issues/67)) ([502a8f9](https://github.com/oneulddu/Retrine/commit/502a8f99d9ad03d81ae27545dafefd697bb29801))
* 커스텀 탭 막대가 실행 직후 일부 탭과 아이콘을 놓치던 문제 ([#72](https://github.com/oneulddu/Retrine/issues/72)) ([47ae35c](https://github.com/oneulddu/Retrine/commit/47ae35cba45f47a1a1f9969586d5553f54b4d565))

## [1.0.1-beta.6](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.5...v1.0.1-beta.6) (2026-11-26)


### Fixes

* iPad 창을 줄일 때 가사 커버가 헤더에 가려지지 않게 ([654271b](https://github.com/oneulddu/Retrine/commit/654271bf554b1c4dedac767f6f3dbd6216e8b9ab))
* iPad 플레이어 패널을 여닫을 때 탭 막대 페이드 경계 없애기 ([#63](https://github.com/oneulddu/Retrine/issues/63)) ([e6d303c](https://github.com/oneulddu/Retrine/commit/e6d303c325047de768ac4c240b86474ba3f2ad7c))
* Pixie 패치가 실행 메모리 밖 패딩을 쓰지 않게 하기 ([a776af5](https://github.com/oneulddu/Retrine/commit/a776af56d4583f75fc8c84940539007d1af702f0))
* 배경 색 읽기마다 진행 막대를 다시 배치하지 않기 ([8f74555](https://github.com/oneulddu/Retrine/commit/8f745551695aeabef37c33c3e71cbe41bf97e902))
* 새 디자인 플레이어·Fluid·가사·재생목록을 Apple Music 방식으로 ([#64](https://github.com/oneulddu/Retrine/issues/64)) ([48f6a0a](https://github.com/oneulddu/Retrine/commit/48f6a0a720722b9c0c360c3eb6644fb37eb3d288))
* 잠금 화면 가사 클립 발열 대응 보완 ([c30cc3d](https://github.com/oneulddu/Retrine/commit/c30cc3de89e16308790df9242445a05170742159))
* 잠금 화면 가사 클립의 불필요한 인코딩 줄이기 ([1a2e1fd](https://github.com/oneulddu/Retrine/commit/1a2e1fd73d19b495710a699eb82653837b05d992))
* 잠금 화면 카드 부모 앱은 서명 불일치 때만 지정 ([586e50d](https://github.com/oneulddu/Retrine/commit/586e50d05944a4a8917673f7882604f50879d35d))
* 재생 중 불필요한 백그라운드 작업 줄이기 ([1aa0336](https://github.com/oneulddu/Retrine/commit/1aa0336d91453655113a1f8f5f2a4a0e1f3fbdbd))
* 재서명한 앱에서 잠금 화면 카드를 누르면 Spotify가 열리게 하기 ([#65](https://github.com/oneulddu/Retrine/issues/65)) ([9099eae](https://github.com/oneulddu/Retrine/commit/9099eae87e121abf83b3e4fa6cf5b93bf3b0e14a))


### Performance

* 가려지거나 사라진 가사·배경·진행 막대 갱신 멈추기 ([b430906](https://github.com/oneulddu/Retrine/commit/b43090674fd4ec2387b3f2839a57e43ec99ca0c7))

## [1.0.1-beta.5](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.4...v1.0.1-beta.5) (2026-11-25)


### Fixes

* Pixie 삭제 실패 안내를 개수와 이유로 요약 ([ac8f44e](https://github.com/oneulddu/Retrine/commit/ac8f44e21a1461a1a754a718dd2cdceab83bd4db))
* Pixie로 받은 곡의 가사를 오프라인용으로 저장 ([967aec7](https://github.com/oneulddu/Retrine/commit/967aec7dc65b812e802f6cfff4fc61cd90a7dde2))
* Spotify 9.2.2를 Pixie 없이 지원 ([d7d70e2](https://github.com/oneulddu/Retrine/commit/d7d70e25a10e6020e21b2f552556dd803c700398))
* Spotify 9.2.2에서도 Pixie 다운로드 허용 ([5b07970](https://github.com/oneulddu/Retrine/commit/5b07970c0737d563507e17e5cfd5be89993b3091))
* Spotify 9.2.2에서도 크레딧 카드 숨기기 ([407e067](https://github.com/oneulddu/Retrine/commit/407e0677db1beeea76fa5d6d681dc502cc353c10))
* 가사 삭제 직후 다시 켜기와 재생 저장 공간 확보 보완 ([f2a642a](https://github.com/oneulddu/Retrine/commit/f2a642a896fcbda74406d28fac26c001de4daf39))
* 사용이 꺼진 Pixie 대상은 어떤 빌드에도 넘기지 않기 ([bc228b6](https://github.com/oneulddu/Retrine/commit/bc228b6b90d50acc7a42bb00f47ed79e75a4da27))
* 좁은 행의 둥근 재생 버튼과 미니 플레이어 영상 마스크 ([e250b11](https://github.com/oneulddu/Retrine/commit/e250b11cbacaba0d3b24a6ff2ba52988affff5ca))
* 카드를 모두 숨긴 플레이어 아래 빈 스크롤 없애기 ([d949236](https://github.com/oneulddu/Retrine/commit/d9492360e84fe7fca2c8f045316a1df8b14643ca))
* 플레이어 카드 머리글 숨기기와 Messages 링크 정리 ([bc6f172](https://github.com/oneulddu/Retrine/commit/bc6f1723baed4988185c0a7cde4c28c89492f494))
* 플레이어 하네스에 Pixie 가사 큐 대역 추가 ([4cf44ff](https://github.com/oneulddu/Retrine/commit/4cf44ff99b74e0e1cea7f03e76c829b31c067990))

## [1.0.1-beta.4](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.3...v1.0.1-beta.4) (2026-11-25)


### Fixes

* RTL에서 모드 설정 색상 견본 행 순서 수정 ([6c2910b](https://github.com/oneulddu/Retrine/commit/6c2910bb62a5311494b09bf15cf0e1df84233d73))
* 개발 빌드의 폰 드라이버 토큰을 키체인에 저장 ([96d42c8](https://github.com/oneulddu/Retrine/commit/96d42c8e1f7e0b1c0ed91146da8780b45ad51668))
* 발열 무시를 켠 Visualizer 대체 화면이 과열 때 사라지지 않게 ([d14c165](https://github.com/oneulddu/Retrine/commit/d14c16574ff577aca00f311945957e10805f7e00))
* 작은 보관함 헤더와 목록이 위로 밀려 올라가지 않게 ([015fe2a](https://github.com/oneulddu/Retrine/commit/015fe2ac87fd55c5284bb252ac192a1442b2992e))


### Performance

* Live Activity가 가사 조회 완료 기록을 따로 쌓지 않기 ([e38010c](https://github.com/oneulddu/Retrine/commit/e38010c20d215f3d71608fce02dd39d1b000ffc8))
* Visualizer가 그리는 빈도만큼만 화면 주사율 요청 ([3f89dc2](https://github.com/oneulddu/Retrine/commit/3f89dc2a2d3bd41689d34e5fd3e01f82216ead41))
* WireGuard 이미지 변경 때 준비 재검증을 하나로 합치기 ([4c3a186](https://github.com/oneulddu/Retrine/commit/4c3a18662fba3a42a736fbf5456f272873ce7eef))
* 화면 밖 앨범·아티스트 영상 헤더의 디코더 해제 ([10be11f](https://github.com/oneulddu/Retrine/commit/10be11f70a2253f637697cb4ab9ea4a2c7a26e4b))

## [1.0.1-beta.3](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.2...v1.0.1-beta.3) (2026-11-25)


### Fixes

* Pixie 화면 이동 충돌을 막고 지원 로그에서 기기 정보 빼기 ([182bb5d](https://github.com/oneulddu/Retrine/commit/182bb5d4e3e82d1c9e910011ebcc06c47d65584f))
* RTL 언어와 큰 글자 크기에서 설정·Sing·Recap·투어 배치 수정 ([8a7b1e5](https://github.com/oneulddu/Retrine/commit/8a7b1e592d67343d6fda070f78882432e15f2c37))
* Spotify 파일 이동에도 비공개 클래스를 찾고 9.2.0 로컬 재생 허용 ([a5dd8ab](https://github.com/oneulddu/Retrine/commit/a5dd8ab16307f97e648993acbc9e043cbe8625b0))
* 릴리스에서 진단 서버를 빼고 링크·로그·입력 검사 보강 ([22fb020](https://github.com/oneulddu/Retrine/commit/22fb020be76793ca9d3bd92e028998ed7d8f381f))
* 프로필 드로어에서 모드 설정 행이 사라지던 문제 수정 ([3e4c2b5](https://github.com/oneulddu/Retrine/commit/3e4c2b51ae0d667b06b03a9065ee4dfd8d0765d2))


### Performance

* Smooth 배경·가사 화면·이미지 렌더의 메모리 줄이기 ([f573dae](https://github.com/oneulddu/Retrine/commit/f573daec4e5abbce0838e9b1bc4e5e5792160544))
* 꺼진 기능의 시작 작업을 미루고 시작 안정성 보강 ([9ca8c94](https://github.com/oneulddu/Retrine/commit/9ca8c94185db14ea43799b367c2436bfcc270011))
* 누수와 무제한 캐시를 정리하고 번역 첫 읽기 대기 줄이기 ([ec83db9](https://github.com/oneulddu/Retrine/commit/ec83db954f86898ca0ba0d5adc4d697cc21e2c5e))

## [1.0.1-beta.2](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.1...v1.0.1-beta.2) (2026-11-24)


### Features

* Spotify 9.1.78·9.1.88 지원 종료 ([aa4ccdf](https://github.com/oneulddu/Retrine/commit/aa4ccdffff33c0d3e288b9001d2bac2bddf7a176))


### Fixes

* Spotify 내부 구조가 바뀌어도 충돌하지 않게 보호 ([42d7665](https://github.com/oneulddu/Retrine/commit/42d7665bf31a892468cd58ceccafb48c43f6ecc2))
* 라이트 모드에서 Retrine 알림과 시트가 밝게 뜨는 문제 수정 ([4073088](https://github.com/oneulddu/Retrine/commit/40730888c74a02e6031a52b4bacf8b6f61611644))
* 보안·개인정보 감사 P0 항목 수정 ([8f0129a](https://github.com/oneulddu/Retrine/commit/8f0129ade93a86e5a5f3c66da26f024c92861cc5))
* 재생 화면 제스처와 속도 표시의 해제된 참조 제거 ([bc959f6](https://github.com/oneulddu/Retrine/commit/bc959f6709b90179741fb01cfb3ff17b2bc6fc98))
* 진단 내보내기의 로그 접두사 범위 오류 수정 ([4eb6ca2](https://github.com/oneulddu/Retrine/commit/4eb6ca23e61131318f13d2cb99e700f7631254f7))


### Performance

* Sing의 CPU·ANE 모델 동시 상주 줄이기 ([929e2b3](https://github.com/oneulddu/Retrine/commit/929e2b3204a9983249faa30e392455860f121abd))
* WireGuard를 끄면 Go 런타임을 불러오지 않기 ([860724f](https://github.com/oneulddu/Retrine/commit/860724f65e3e99bd6d5b102aa7a8f0d366b68f78))
* 감상기록을 메모리에 다 올리지 않고 필요할 때 읽기 ([d11b307](https://github.com/oneulddu/Retrine/commit/d11b3078072d514f7576717253e2b3f555263c2a))
* 아티스트 블러·유체 배경·가사 화면의 GPU 메모리 줄이기 ([00e20ee](https://github.com/oneulddu/Retrine/commit/00e20ee7c2287149877e6e7b0bdaa726cae742b6))
* 잠금화면 미리보기 메모리 경고 대응과 시작 시 검색 줄이기 ([4dc6333](https://github.com/oneulddu/Retrine/commit/4dc633303fe93653ccc1333de18bfbe9ebe9c92c))
* 컨볼버 IR 로드와 무손실 엔진 버퍼 메모리 줄이기 ([2680c8f](https://github.com/oneulddu/Retrine/commit/2680c8fe45d786eb64c7b8375de55a86666504a4))


### Chores

* 다음 베타 버전을 1.0.1-beta.2로 고정 ([34b08a5](https://github.com/oneulddu/Retrine/commit/34b08a56a107b489206d21da9e7e6e4f955d8a88))

## [1.0.1-beta.1](https://github.com/oneulddu/Retrine/compare/v1.0.1-beta.0...v1.0.1-beta.1) (2026-11-24)


### Fixes

* WireGuard 유휴 연결 절단과 리스너 복구 회귀 수정 ([c4fa499](https://github.com/oneulddu/Retrine/commit/c4fa49985c63877628963bb564df00c420b59c70))
* 모션 위 가사 클립 교체와 할당 실패 처리 수정 ([b32ee6f](https://github.com/oneulddu/Retrine/commit/b32ee6f91163b2b426656843f2cfe55e81e9c3fc))
* 새 디자인 레이어 훅 스레드 가드와 비활성 Fluid 배경 수정 ([1e0b6ee](https://github.com/oneulddu/Retrine/commit/1e0b6eea4214db5f1342a74d2d218b401135778d))
* 폰트 가져오기·번역 저장소 잠금 해제 순서·정리 용량 표시 수정 ([b210914](https://github.com/oneulddu/Retrine/commit/b2109142418827c8a9d574844d34496ed73cfc52))


### Performance

* Smooth 셰이더가 전환 뒤 다음 그림만 읽게 하기 ([130493c](https://github.com/oneulddu/Retrine/commit/130493c67b25c661ecd26362239fee3dde72f816))
* WireGuard 준비 후 복구 타이머·직접 가사 세션·바이트 집계 줄이기 ([f906985](https://github.com/oneulddu/Retrine/commit/f9069859d2126228ad9f92b5ed6318cdf4be772c))
* 가사 조회·저장과 잠금화면·Live Activity·가사 화면 유휴 작업 줄이기 ([af4ac9e](https://github.com/oneulddu/Retrine/commit/af4ac9e793a06b878477fd9301f09b2dfeb9f468))
* 새 디자인 탭바·색 훅·금요일 링·다운로드 버튼 반복 작업 줄이기 ([f39299e](https://github.com/oneulddu/Retrine/commit/f39299eeac2e6c4d65188b3852daec0e40509170))
* 오디오 기능의 유휴 깨우기 줄이기 ([c560878](https://github.com/oneulddu/Retrine/commit/c560878f9549a5d61fe01e072ffe89c0b1c78d48))
* 잠금화면 배경·모션 클립·PiP·수면 타이머 반복 작업 줄이기 ([f1a4c25](https://github.com/oneulddu/Retrine/commit/f1a4c25ec033807fa5b64cfe482e5c2d5d549708))
* 카운터 저장·AutoMix·언어 인식기의 반복 비용 줄이기 ([3d6f4f2](https://github.com/oneulddu/Retrine/commit/3d6f4f2c4f5114c0b0b4d85b8788a2e5ccb54d5f))

## [1.0.1-beta.0](https://github.com/oneulddu/Retrine/compare/v1.0.0...v1.0.1-beta.0) (2026-11-24)


### Features

* 모든 곡 가사 가져오기와 로컬 파일 내장 가사 지원 ([a1bf798](https://github.com/oneulddu/Retrine/commit/a1bf798d9aa1264cccb1f11502c390edc2ea66af))
* 새 디자인 유리 재질·색조·터치 반응과 저장 표시 선택 추가 ([90fc689](https://github.com/oneulddu/Retrine/commit/90fc68905d7e59ba043c6b2acdb60de1b50a5ea6))
* 아티스트 Play를 길게 눌러 셔플 재생 ([9d2ebcf](https://github.com/oneulddu/Retrine/commit/9d2ebcf6be8085d84cb3db6726a5982672378c50))
* 앨범 트랙 번호를 디스크별로 표시 ([89b9c0c](https://github.com/oneulddu/Retrine/commit/89b9c0cac4e4db112a17567c7af1f0a514e11b4d))
* 플레이리스트 헤더 정보 표시 스위치 추가 ([f63e16c](https://github.com/oneulddu/Retrine/commit/f63e16c041ed78fd0bfd2ec1be25be5fb57da4c5))


### Fixes

* TTML 크기 제한·모션 임시 파일 정리·잠금화면 반복 비용 수정 ([1a57904](https://github.com/oneulddu/Retrine/commit/1a579042658d18ccb402b238fee3cc64cb3114bb))
* WireGuard 시작 실패 복구와 연결·다이얼 시간 제한 수정 ([cd8c0eb](https://github.com/oneulddu/Retrine/commit/cd8c0ebb8e439fbbf65d62a8f605dcbfd5996087))
* 레이어 훅·Connect·머리 제스처·폰트의 스레드 경쟁 수정 ([4d47d63](https://github.com/oneulddu/Retrine/commit/4d47d631e7191d78044128616f313e17d20eb0b6))
* 백업에서 WireGuard 설정 제외와 확장·SponsorBlock 메모리 안정성 수정 ([3d91c93](https://github.com/oneulddu/Retrine/commit/3d91c93487e1844948e9a0bea459a29c8dd10d03))
* 번역 저장소·WireGuard 리스너·광고 차단 재생·빌드 스크립트 안정성 수정 ([0bc46ef](https://github.com/oneulddu/Retrine/commit/0bc46ef9f4516157d0eed1edb848a61053c103fa))
* 새 디자인 숨은 플레이어 GPU 작업·유리·앨범 노트 수정 ([0493378](https://github.com/oneulddu/Retrine/commit/0493378e257382bb841e2eedf02040df860a2fd3))
* 새 디자인 저장 표시·가사 카드·가사 버튼 유리 안정성 수정 ([1c20299](https://github.com/oneulddu/Retrine/commit/1c202995b9fbbb47efb22806d3c10fa3996e6598))
* 설정·진단·공용 유틸의 감사 지적 수정 ([ce4c44a](https://github.com/oneulddu/Retrine/commit/ce4c44a9ae215d77a88aa40329b00f7abc17e227))
* 시작 정리가 실패하면 가져오기 임시 폴더 정리를 다시 시도 ([5ad1a8d](https://github.com/oneulddu/Retrine/commit/5ad1a8dfbbe12c68292baccf39526fda21d95706))
* 아티스트 월별 리스너를 정보 섹션 설정에서 첫 화면부터 숨김 ([0c24b60](https://github.com/oneulddu/Retrine/commit/0c24b608caed977949fc2071c697a99d9f9ded3d))
* 오디오 렌더링 경로의 버퍼 넘침·레이스·재귀 깊이 수정 ([e5b89a0](https://github.com/oneulddu/Retrine/commit/e5b89a0a272c472fa3f75c662d7f1aeaffb4bcc9))
* 지역 spclient 서버를 쓰는 계정에서도 요청 헤더 수집 ([79e5de2](https://github.com/oneulddu/Retrine/commit/79e5de226c4264f9a0c48181207a708f65b44339))
* 키 없는 가사 소스가 오프라인 저장을 막던 문제와 잠금화면 가사 안정성 수정 ([af3e2f2](https://github.com/oneulddu/Retrine/commit/af3e2f28b36222e38692a02141890357d366acc2))


### Performance

* 가사 배경·설정 화면·가사 줄 배치의 반복 비용 줄임 ([9c089df](https://github.com/oneulddu/Retrine/commit/9c089df16fe3aba17dfceaa18fde9c451121184b))
* 광고 차단 네트워크 훅의 청크별 경로 검사와 응답별 할당 제거 ([e00763e](https://github.com/oneulddu/Retrine/commit/e00763e050c333bb0581989946af38fe48aaf81f))


### Chores

* 다음 베타를 1.0.1로 지정 ([7667374](https://github.com/oneulddu/Retrine/commit/7667374b1b314ccb6720193983cfa563ffdfb082))

## [1.0.0](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.42...v1.0.0) (2026-11-23)


### Chores

* 1.0.0 정식 출시 ([76145ff](https://github.com/oneulddu/Retrine/commit/76145ffda12ec73fa29f07007aade03166c77980))

## [1.0.0-beta.42](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.41...v1.0.0-beta.42) (2026-11-23)


### Features

* SponsorBlock 종류별 동작·구간 표시·정시 건너뛰기 ([9a4d2db](https://github.com/oneulddu/Retrine/commit/9a4d2dba08f2e417d9d448192e5130ef9dc35fdb))
* 아티스트 페이지 이름을 가운데 정렬 ([e70abd0](https://github.com/oneulddu/Retrine/commit/e70abd0fc48aa5773d7a40d36b51b9a8652948be))
* 캐시 자동 정리(Spotify 캐시 한도·커버 클립 300MB) ([ac5b1fe](https://github.com/oneulddu/Retrine/commit/ac5b1fe8d77764d1e459fe50dcc4530b690681ad))


### Fixes

* Agent 입력 막대가 있어도 가사·대기열 버튼을 제 줄에 ([20e763f](https://github.com/oneulddu/Retrine/commit/20e763f5bf35d869c122103f801a48f0ee053efd))

## [1.0.0-beta.41](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.40...v1.0.0-beta.41) (2026-11-22)


### Features

* LiveContainer에서도 Pixie 다운로드·내보내기 사용 ([60cb38e](https://github.com/oneulddu/Retrine/commit/60cb38e877018c5297209584fc2f94b416b12089))


### Fixes

* Apple Music이 ' - Single'을 붙인 싱글의 움직이는 커버 찾기 ([0c2612e](https://github.com/oneulddu/Retrine/commit/0c2612e761e249fba829cd9ebe63eed9d82a0b77))
* 관성 스크롤 중 탭 페이지로 옮겨진 목록도 탭 막대를 줄임 ([ac5f9fb](https://github.com/oneulddu/Retrine/commit/ac5f9fbe2eead3f549114e41c465b2254218b40c))
* 별 모양 추가 버튼을 켜면 설정 미리보기에도 별 표시 ([d91e94d](https://github.com/oneulddu/Retrine/commit/d91e94da8e89c7e54251e8a494cf1c5a2dc7f799))
* 앨범 화면 곡 줄이 안 맞아도 움직이는 커버를 식별 코드로 찾기 ([fa7b57f](https://github.com/oneulddu/Retrine/commit/fa7b57f1e8e5d2cf55250be810bb4d7d5f20b8d0))
* 앨범 화면에서 곡을 눌러도 내보내기가 대기 중에 멈추지 않게 ([9754792](https://github.com/oneulddu/Retrine/commit/9754792884547ac07efc45ba7352b8ab7b79fe6f))
* 재연결된 트랙도 Pixie로 내보내기 ([be7bfda](https://github.com/oneulddu/Retrine/commit/be7bfda394232f31eeef8ff6bb97d8f19c4bbf6d))

## [1.0.0-beta.40](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.39...v1.0.0-beta.40) (2026-11-22)


### Fixes

* LiveContainer에서 Pixie가 재생을 막던 문제 ([f2ed4b5](https://github.com/oneulddu/Retrine/commit/f2ed4b5f44bff4943551a11bd9f7be0db23348b1))

## [1.0.0-beta.39](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.38...v1.0.0-beta.39) (2026-11-22)


### Fixes

* Apple Music이 ' - EP'를 붙인 앨범의 움직이는 커버 찾기 ([664b56c](https://github.com/oneulddu/Retrine/commit/664b56c70c8639f3a0b58651c04b0337217d0802))
* iPad 재설계 화면에서 상단 ⋯ 버튼을 뒤로가기와 같은 높이로 ([5d94f86](https://github.com/oneulddu/Retrine/commit/5d94f86e441a66fbb6e356a3b178c6934da48a4c))
* Spotify 9.2.0에서 Pixie 오디오 내보내기 복호화 키 캡처 복구 ([6748d16](https://github.com/oneulddu/Retrine/commit/6748d162ab65298492272373f6682295cdf6408e))
* 가사 스타일 설정에서 프리셋이 한 박자 늦게 들어오던 문제 ([61be643](https://github.com/oneulddu/Retrine/commit/61be6430849e96b41125c1e25199cb83483511cb))
* 라이브러리에 없는 앨범도 Pixie로 다운로드되게 ([2d6cb80](https://github.com/oneulddu/Retrine/commit/2d6cb8048551bee3a26c876a9a456139e3216e06))
* 별 모양 추가 버튼을 켜면 제목 옆에 별 표시 ([a7c1fae](https://github.com/oneulddu/Retrine/commit/a7c1faeb4ab3f88b28b014a9514d00ee9c2562b7))
* 앨범 곡 줄에서 재생 횟수가 좋아요 표시와 겹치던 문제 ([8dc539e](https://github.com/oneulddu/Retrine/commit/8dc539ed0c87ef12cba1486f0d569cadcc2937aa))
* 탭 막대 펼칠 때 검색 원이 줄 위로 떠서 튀던 문제 ([c0f930b](https://github.com/oneulddu/Retrine/commit/c0f930b0ce38e11408c46a5af26fc9bae70c2740))

## [1.0.0-beta.38](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.37...v1.0.0-beta.38) (2026-11-22)


### Features

* 가사 화면 120Hz를 끌 수 있는 옵션 추가 ([247dbeb](https://github.com/oneulddu/Retrine/commit/247dbeb779f2fc21e30f44e248e8a0ee9f281d6e))
* 움직이는 커버 아래 색과 상단 띠를 Music 앱에 가깝게 ([86d2aac](https://github.com/oneulddu/Retrine/commit/86d2aacdfb1e877877595e50768a0c85c4a80f35))


### Fixes

* iPad 탭 막대 아래 검은 띠와 잘린 탭 이름 수정 ([8384c0c](https://github.com/oneulddu/Retrine/commit/8384c0c37505bab782f18e30c1fe3addae11fa95))
* Premium 재생목록의 칩 줄이 곡 제목 위에 겹치던 문제 수정 ([6330524](https://github.com/oneulddu/Retrine/commit/63305246f2e3da47ae9f11b183fa5b7cdfe8931c))
* 가사 미리보기 탭이 커버 뷰어를 열던 문제 수정 ([b1fbf7a](https://github.com/oneulddu/Retrine/commit/b1fbf7a319a7cfbc09551741b42df4428720840f))
* 가사 화면의 번역·탭·여백 결함 수정 ([c5a523f](https://github.com/oneulddu/Retrine/commit/c5a523f38da910a13978b78d701ee9a1aadcb0d7))
* 대기열 커버·제목 설정·앨범 커버의 갱신 누락 수정 ([9e4998e](https://github.com/oneulddu/Retrine/commit/9e4998e114fa520d5c3f63f2b1378424559136ce))
* 앨범 카드 커버가 다운로드·더보기 캡슐에 가려지던 문제 수정 ([06a5d51](https://github.com/oneulddu/Retrine/commit/06a5d51271f68eadfaabe11dec97f6412d921623))
* 앨범·재생목록·검색·라이브러리 페이지 배치 결함 수정 ([7d4ff68](https://github.com/oneulddu/Retrine/commit/7d4ff685224f214d10927e61e23a8333baa1665b))
* 이름이 다르게 적힌 같은 음반의 움직이는 커버 찾기 ([a20f7cc](https://github.com/oneulddu/Retrine/commit/a20f7cc1a598863bfc25a97032f3addef7f311de))
* 접힌 라이브러리 헤더가 safe area 변경을 따라가게 ([de1452c](https://github.com/oneulddu/Retrine/commit/de1452cd8fd2631aee0c4be351d8401870e2d049))
* 탭 막대·미니 플레이어·고정 메뉴 결함 수정 ([12ae018](https://github.com/oneulddu/Retrine/commit/12ae018561e3b4f5a148ff7a7cd4ea141e9082ce))
* 탭 막대를 펼칠 때 검색 원이 막대 위에 떠 보이던 문제 수정 ([7fb2428](https://github.com/oneulddu/Retrine/commit/7fb2428f2f462d997366e99c515fcc82c59c1cb7))
* 팟캐스트 로딩 띠가 재생 바 위로 뜨던 문제 수정 ([0d50b65](https://github.com/oneulddu/Retrine/commit/0d50b65ba503e50f55a09fa2b27ce77512285cf2))
* 플레이어 가사 미리보기와 제목 줄이 24pt에 남던 문제 수정 ([4a50168](https://github.com/oneulddu/Retrine/commit/4a50168042fbb3db88bb448b70542aec5d8574fa))
* 플레이어 제목 줄이 여백 밖이나 안쪽으로 어긋나던 문제 수정 ([966b973](https://github.com/oneulddu/Retrine/commit/966b9731e7b7d74f63e63c5402291d29e092001a))
* 플레이어의 가사·대기열 전환에서 남던 어긋남 수정 ([646b8c0](https://github.com/oneulddu/Retrine/commit/646b8c033ecce379e7788053592bbdf464370cf6))
* 한국어 앨범 섹션 제목도 스위치로 숨김 ([befb87e](https://github.com/oneulddu/Retrine/commit/befb87e057d56b2e5c12dfd6a803a5012b64c344))
* 한국어 콘서트 섹션도 앨범 스위치로 숨김 ([1ee9347](https://github.com/oneulddu/Retrine/commit/1ee934788aed6e606c17968e6d21932c8d250ac6))


### Performance

* 기기가 뜨거울 때 장식 모션을 멈춤 ([c6431e8](https://github.com/oneulddu/Retrine/commit/c6431e88989d36b4029f3a288930e8923560d6ce))
* 보이지 않는 Spotify 진행 타이머를 멈추고 호출당 낭비를 정리 ([12b6a0f](https://github.com/oneulddu/Retrine/commit/12b6a0f6d3eeb230b22c22393f89239fc7246fbb))
* 플레이어 색 배경의 GPU 사용을 절반 아래로 줄임 ([571ec87](https://github.com/oneulddu/Retrine/commit/571ec8723f979a9b43826342ea8a9a3a00342b00))
* 화면이 안 바뀌는 동안의 갱신과 타이머를 줄임 ([db12c4d](https://github.com/oneulddu/Retrine/commit/db12c4d5d61cb9cfbb4cd91cb827f724a0395485))

## [1.0.0-beta.37](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.36...v1.0.0-beta.37) (2026-11-21)


### Features

* IPA 빌드 워크플로의 기본 번들 ID를 app.retrine.player로 변경 ([a032e84](https://github.com/oneulddu/Retrine/commit/a032e84081c12886829de1e3c02088dc4cd8bf9c))
* Pixie를 빌드 기본값으로 포함 ([3756c61](https://github.com/oneulddu/Retrine/commit/3756c61e60ca5dafc1b25be47fe6dbedd6e93a23))
* 탭 막대가 줄어들면 검색을 미니 플레이어 오른쪽 원에 표시 ([17039e2](https://github.com/oneulddu/Retrine/commit/17039e260fd668664b322f368d3ea93585557d0e))


### Fixes

* 곡 제목 간단히·번역을 미니 플레이어에도 적용 ([f8f1d35](https://github.com/oneulddu/Retrine/commit/f8f1d35708006e93b602ea29f8570cd0169168c8))
* 곡을 넘길 때 플레이어 커버·제목 줄·음량 바가 어긋나던 문제 수정 ([06d3ac9](https://github.com/oneulddu/Retrine/commit/06d3ac9236e89c99608f5e38af29779d590a83fe))
* 컴필레이션·사운드트랙의 Apple Music 움직이는 커버 찾기 ([03a393b](https://github.com/oneulddu/Retrine/commit/03a393b6fded2d64446b7d16881558a22bca00d6))
* 탭 막대를 펼칠 때 검색 아이콘이 유리에 덮여 흐려지던 문제 수정 ([a4d9292](https://github.com/oneulddu/Retrine/commit/a4d929240d647495314a84f45b5b2933c0227ec8))

## [1.0.0-beta.36](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.35...v1.0.0-beta.36) (2026-11-20)


### Features

* 가사 한 줄 기본 크기를 키우고 플레이어 설정에 크기 항목 추가 ([9af3c5e](https://github.com/oneulddu/Retrine/commit/9af3c5ebd8002718e9bd7fb33b6d0c9b556e6178))
* 가사 한 줄을 Spotify 가사 미리보기와 같은 모양으로 표시 ([c91abae](https://github.com/oneulddu/Retrine/commit/c91abae4436f9d289f741fc7692ba5d18f0be154))
* 가사 한 줄을 제목 위 컴팩트 배치로 바꾸고 커버를 키움 ([99479d1](https://github.com/oneulddu/Retrine/commit/99479d1204a5c96f397a16dab927ff29dbc2cfd1))
* 새 디자인에서 비디오로 전환 칩을 기본으로 숨김 ([d322721](https://github.com/oneulddu/Retrine/commit/d32272159994ce3c56e6f32d060337e179d91657))


### Fixes

* 가사 한 줄이 비디오로 전환 칩과 겹치지 않게 배치 ([d322721](https://github.com/oneulddu/Retrine/commit/d32272159994ce3c56e6f32d060337e179d91657))
* 비디오로 전환 칩이 떠도 가사 한 줄 표시 ([4da0ff8](https://github.com/oneulddu/Retrine/commit/4da0ff86d172f7eaeefe9fb2bc1b36804cce9d52))
* 업데이트 화면이 이전 버전 내용을 현재 빌드 것으로 보이던 문제 수정 ([1c6838f](https://github.com/oneulddu/Retrine/commit/1c6838f03854fd1d33b62b10d6e1b4fc795b2ab9)), closes [#26](https://github.com/oneulddu/Retrine/issues/26)
* 영상 커버에서 가사 한 줄을 제목 위에 표시 ([858419a](https://github.com/oneulddu/Retrine/commit/858419affccd145c1f154d3157283dfa49af5331))
* 재생 막대를 누를 때 렌즈 모양으로 그려지던 문제 수정 ([cdb6942](https://github.com/oneulddu/Retrine/commit/cdb6942139269a993885e3014f0089117f4090ed)), closes [#30](https://github.com/oneulddu/Retrine/issues/30)
* 재질로 그려진 비디오로 전환 칩을 가사 한 줄이 인식 ([5e6623e](https://github.com/oneulddu/Retrine/commit/5e6623e36a940589be68ead487011f6188febba9))

## [1.0.0-beta.35](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.34...v1.0.0-beta.35) (2026-11-20)


### Features

* 프로젝트 이름을 Retrine으로 바꾸기 ([397cf8d](https://github.com/oneulddu/Retrine/commit/397cf8dae077e0b78379a9ad1cb95566694bcae9))


### Fixes

* iPad 가로 플레이리스트 헤더 겹침 수정 ([00d61f6](https://github.com/oneulddu/Retrine/commit/00d61f636998986c6a19aab03138134eb5103cb8))
* iPad 가로 플레이어에서 음질 표시 유지 ([f7ade11](https://github.com/oneulddu/Retrine/commit/f7ade119041f276853c6e393958a703aa9a9e430))
* iPad 회전 후 홈 상단 버튼과 배경색이 어긋나는 문제 수정 ([aba6f33](https://github.com/oneulddu/Retrine/commit/aba6f33b959872b752e418ab806e2070a6229aa4)), closes [#28](https://github.com/oneulddu/Retrine/issues/28) [#24](https://github.com/oneulddu/Retrine/issues/24)
* iPad에서 플레이어 ⋯ 메뉴가 로드 중에 멈추는 문제 수정 ([9e3fb8d](https://github.com/oneulddu/Retrine/commit/9e3fb8dea033ddcae593005b4d63ac44a82d70a8)), closes [#28](https://github.com/oneulddu/Retrine/issues/28)
* Pixie 진단 알림이 메인 스레드를 기다리지 않게 ([a4c11da](https://github.com/oneulddu/Retrine/commit/a4c11dafa408c5bcad25eaf66e37b1ced33c90e1))
* Spotify 9.2에서 Premium 흉내를 계정 상태에 적용 ([d013606](https://github.com/oneulddu/Retrine/commit/d013606b1e49ae9ca7e35bb4143ceed1bb0d0d1f))
* 에피소드를 띄운 뒤 플레이어 하단 버튼이 안 눌리는 문제 수정 ([ab65b61](https://github.com/oneulddu/Retrine/commit/ab65b61286d2b05fab3a71328dd2a158bff68f3d))
* 투어가 재시작으로 끝나도 번들 ID 안내 띄우기 ([1400b41](https://github.com/oneulddu/Retrine/commit/1400b41cd23480e99f09c3c318a6a4157c4f1732))
* 팟캐스트 플레이어의 건너뛰기 겹침과 배속 표시 수정 ([3836a98](https://github.com/oneulddu/Retrine/commit/3836a983a606588f670fea8bc57af0e5431e373c)), closes [#28](https://github.com/oneulddu/Retrine/issues/28)
* 플레이어 ⋯ 메뉴의 중복 항목 정리 ([5e74305](https://github.com/oneulddu/Retrine/commit/5e74305dc7801fe3c3062f4892c2f0a6d1ac8177)), closes [#27](https://github.com/oneulddu/Retrine/issues/27)
* 플레이어 닫기 손잡이를 안전 영역 아래에 고정 ([3b34d5e](https://github.com/oneulddu/Retrine/commit/3b34d5e60a0f94cf5571ae1b88c5d52e061a80d6))
* 플레이어 음질 배지와 커버를 Apple Music 배치에 맞춤 ([c04affb](https://github.com/oneulddu/Retrine/commit/c04affbfaa44c2583b8372a53624069af7d83267)), closes [#27](https://github.com/oneulddu/Retrine/issues/27)
* 플레이어 제목 줄의 19 표시와 긴 제목 폭 조정 ([40f7da5](https://github.com/oneulddu/Retrine/commit/40f7da5352fee390a0faf40105a5625b77abb0d9)), closes [#27](https://github.com/oneulddu/Retrine/issues/27)

## [1.0.0-beta.34](https://github.com/oneulddu/Retrine/compare/v1.0.0-beta.33...v1.0.0-beta.34) (2026-11-19)


### Features

* 9.2.0 계정 속성 응답에 Pixie 오프라인 값 적용 ([b20edfb](https://github.com/oneulddu/Retrine/commit/b20edfbf85cb3474d8c5f6d120a851cecf7e9976))
* Pixie 1.4로 업데이트하고 Spotify 9.2.0 대상 추가 ([7f15eb9](https://github.com/oneulddu/Retrine/commit/7f15eb9e9dcf22d4f467a6059aa4269eb3f27b38))
* Spotify 9.2.0 지원과 WireGuard 9.2.0 허용 ([b641f5c](https://github.com/oneulddu/Retrine/commit/b641f5cb2e4a552896558a4b7c0f26cdc7da0553))
* Spotify 9.2.0에서 Pixie 동작 허용 ([abed844](https://github.com/oneulddu/Retrine/commit/abed84400d16910d4dbbd7a7be2773b62c673220))
* WireGuard 사용 중에도 가사가 나오게 ([526dbdb](https://github.com/oneulddu/Retrine/commit/526dbdb3eed8841af42d20ee233ba8e38bfaa947))
* 음량 바를 재생 바와 같은 모양으로 ([cbd0c17](https://github.com/oneulddu/Retrine/commit/cbd0c17b36dbf77cf8ce8bb9e03e6a7edf8ce95b))
* 플레이어를 Apple Music처럼 다듬기 ([087cb82](https://github.com/oneulddu/Retrine/commit/087cb826cb52957bbc975e08666fceeee6647ef0))


### Fixes

* iPad 창 크기 전환 뒤 플레이어·캡슐 결함 ([5fe760a](https://github.com/oneulddu/Retrine/commit/5fe760a3042df47c809e98c8dd8bbfc5beb36e3c))
* iPad 탭바 뒤 검은 사각형 없애기 ([01fec99](https://github.com/oneulddu/Retrine/commit/01fec9947c0baf53c47791075c55ea66054b63a2))
* Spotify 9.2.0 보관함 머리글·작은 보관함 유지 ([69c9d33](https://github.com/oneulddu/Retrine/commit/69c9d33f257da5eebc528e9f9e4c6dec1962d3f9))
* Spotify 9.2.0에서 광고 차단·팔로우·좋아요 훅 유지 ([6933b2e](https://github.com/oneulddu/Retrine/commit/6933b2e5fe61ffee1480baf8464df0fa539f5de5))
* 같은 가사 교체에서 카라오케 줄 유지 ([2b9b827](https://github.com/oneulddu/Retrine/commit/2b9b827383158d2673f746abfbeabe2f245c9946))
* 대기열 '다음 곡' 제목이 두 겹으로 보이던 문제 ([f1619e4](https://github.com/oneulddu/Retrine/commit/f1619e405ab9ffd1c96bee0161f2f981157f43f6))
* 설정 검색에서 고른 페이지가 열리지 않던 문제 ([de6869a](https://github.com/oneulddu/Retrine/commit/de6869a4d2ad405a9e0890cdc53f90a4ac77cf8d))
* 업데이트 확인과 GitHub 링크를 Retrine 저장소로 ([44096e9](https://github.com/oneulddu/Retrine/commit/44096e98eab8fe552f4be63c31682401cc8dd4bf))


### Performance

* 홈 선반을 숨기면 생기던 레이아웃 반복 없애기 ([127204d](https://github.com/oneulddu/Retrine/commit/127204d7513572c42862a7644de00b6db5628faf))

## [1.0.0-beta.33](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.32...v1.0.0-beta.33) (2026-11-17)


### Features

* 페이지와 바를 Apple Music에 맞추기 ([279347a](https://github.com/oneulddu/vitrine/commit/279347ae8a0568ac9687e5a89161e31387bfa365))
* 플레이어와 가사를 Apple Music에 맞추기 ([2a39f9d](https://github.com/oneulddu/vitrine/commit/2a39f9dfcc91d24aebdbcc754a6f22e884f69ca3))


### Fixes

* 확장만 빠진 IPA에 '앱 수정 사항 없이 설치됨' 경고 안 띄우기 ([a9c7ed2](https://github.com/oneulddu/vitrine/commit/a9c7ed27006ccd79584e35b28983da32c928db48))


### Performance

* 백그라운드 배터리 소모 줄이기 ([264e6e9](https://github.com/oneulddu/vitrine/commit/264e6e9ac5576b9b64ce34535c18f4855a2ab993))

## [1.0.0-beta.32](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.31...v1.0.0-beta.32) (2026-11-16)


### Features

* Eevee 광고 차단 보강 가져오기 ([7ef73bd](https://github.com/oneulddu/vitrine/commit/7ef73bdf69cb44eaddf4c6328ecd70ad23b70117))
* PetitLyrics 가사 소스 추가 ([75c9f59](https://github.com/oneulddu/vitrine/commit/75c9f592b37d29c59b6ab8e5284db5acd4b03ce4))
* SponsorBlock 팟캐스트 구간 건너뛰기 ([3d2dcf6](https://github.com/oneulddu/vitrine/commit/3d2dcf6e25c18e200847d6d5de630553ceb55726))
* 오프라인 기기 관리에 Eevee 개선 가져오기 ([776e2b3](https://github.com/oneulddu/vitrine/commit/776e2b3ef3b83fc0e809bd7101445dfdfd6f2de1))
* 플레이어 메뉴에서 오디오 효과 바로 열기 ([1ed5ade](https://github.com/oneulddu/vitrine/commit/1ed5ade32d1100e1f1aa0bd171d622b37d5c1191))


### Fixes

* Gemini 모델 오류 안내와 기본 모델 교체 ([a8be71c](https://github.com/oneulddu/vitrine/commit/a8be71cbf275161fb983e10c348055eebfede9b0))
* SF Symbol 사용자 지정 탭을 실제 심볼로 표시 ([935de52](https://github.com/oneulddu/vitrine/commit/935de52bb9ec15392253abf6b72a0b94e15c70bc))
* Spotify 음절 단위 가사 표시와 곡 전환 시 가사 시계 ([3e301ac](https://github.com/oneulddu/vitrine/commit/3e301acb3d76fae3156fe879c7a1098abd2950be))
* 인증 정보가 늦게 와도 Canvas와 잠금 화면 아트워크 시작 ([769f647](https://github.com/oneulddu/vitrine/commit/769f647736b22279bd31546b774417ba7c62b5ad))

## [1.0.0-beta.31](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.30...v1.0.0-beta.31) (2026-11-16)


### Features

* AI 가사 번역 프롬프트 수정 설정 ([b03e315](https://github.com/oneulddu/vitrine/commit/b03e3157c214a535161bb0fa06ca0878dad6c37d))
* 배포 IPA에 앱 내부 WireGuard 기본 포함 ([52850c2](https://github.com/oneulddu/vitrine/commit/52850c2bd4a6362b506c23adadee18ce1e8aadcb))


### Fixes

* iPad 가로 캡슐 미니 플레이어 반복 배치로 멈추는 문제 ([af76299](https://github.com/oneulddu/vitrine/commit/af762993cfc2c57a8ca1cc7009a40b6dce984331))
* iPad 두 칸 플레이어가 열릴 때 반복 배치하지 않게 ([2c6a558](https://github.com/oneulddu/vitrine/commit/2c6a5588bb7107743c4353ca710c3aab0f0e5395))

## [1.0.0-beta.30](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.29...v1.0.0-beta.30) (2026-11-14)


### Features

* iPad 두 칸 플레이어와 캡슐 미니 플레이어 추가 ([ee259c9](https://github.com/oneulddu/vitrine/commit/ee259c969835e81b6be869ed77b9b67b3d533691))
* iPad에서 앨범·플레이리스트 커버를 제목 옆에 표시 ([0dfc112](https://github.com/oneulddu/vitrine/commit/0dfc112e9433358f90226e36bb347d04f4c04224))
* 커버에서 페이지를 여는 확대 전환 추가 ([286f5f1](https://github.com/oneulddu/vitrine/commit/286f5f1fbeb05084c66e655d0d24dbcf13c9d57b))

## [1.0.0-beta.29](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.28...v1.0.0-beta.29) (2026-11-14)


### Features

* Vitrine 화면 언어 선택 추가 ([437fe01](https://github.com/oneulddu/vitrine/commit/437fe013b986fbabacee73ee4192b05408073669))
* 탭바 Apple 기호 아이콘 스위치 추가 ([99754fe](https://github.com/oneulddu/vitrine/commit/99754fefac573ba28dd980bd08b89ac001749c83))
* 플레이어 재생 출처 숨기기 설정 추가 ([68e9deb](https://github.com/oneulddu/vitrine/commit/68e9debad2d73401c7fda6b2ac62e1e7d1428fc3))
* 홈 DJ 대사 유지·금요일 링·바로가기 유리 분리 ([8d0d03e](https://github.com/oneulddu/vitrine/commit/8d0d03ef1afc922d08c9e2fb1d66c1d6bbfa6480))


### Fixes

* 저장된 번역·앨범 소개 창이 뜨지 않던 문제 수정 ([a119a2f](https://github.com/oneulddu/vitrine/commit/a119a2f58988df4065a4665d58495bba05f6594a))
* 플레이어를 연 뒤 음질 배지를 다시 배치 ([c403631](https://github.com/oneulddu/vitrine/commit/c4036319368b4b2746ae73b771ecc8696fe53e59))

## [1.0.0-beta.28](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.27...v1.0.0-beta.28) (2026-11-13)


### Features

* AI 콘텐츠 배지와 가사 첫 배치 강조 보정 ([959c99a](https://github.com/oneulddu/vitrine/commit/959c99aa80b93f9972f2457da0c94e23e8b4e445))
* Connect 기기 음량 막대와 음량 막대 진동 ([5de22f2](https://github.com/oneulddu/vitrine/commit/5de22f22c98b14b881ac63962be9830331a32329))
* vitrine 링크·공유 시트로 Spotify 링크 열기 ([0ac287d](https://github.com/oneulddu/vitrine/commit/0ac287d70b3a306cb4121cd8e3ee6d68272b8bd5))
* 가사 매칭 개선과 영화 OST 제목 재검색 ([012ffc0](https://github.com/oneulddu/vitrine/commit/012ffc011fd378eebecfcaf0e7f0230236780240))
* 가사 번역 영구 보관과 내보내기·가져오기 ([af47d31](https://github.com/oneulddu/vitrine/commit/af47d314b6a11be0976dd602ba0eee84dea295e0))
* 대기열에 최근 재생 기록 표시 ([fc1ecb5](https://github.com/oneulddu/vitrine/commit/fc1ecb5e6f424d59a13bd2a4e07bc1201d3c89cc))
* 미니 플레이어 다음 곡·커버 모양·커버 탭 설정 ([1514bbd](https://github.com/oneulddu/vitrine/commit/1514bbdbf8be7a6f917a06b58429d86adf97b9fd))
* 앱 전용 WireGuard·프록시 실험 기능(WIREGUARD=1 빌드) ([ad63926](https://github.com/oneulddu/vitrine/commit/ad6392688f2a8a3f16cf553a0cde7508a4ee0cde))
* 잠금 화면 가사에 아트워크 전체 어둡게 옵션 추가 ([77e084a](https://github.com/oneulddu/vitrine/commit/77e084ada8851bfb5037fc243d033cc5de6b9fa2))
* 탈옥 환경 오디오 후킹을 ElleKit 인라인 훅으로 설치 ([238cee3](https://github.com/oneulddu/vitrine/commit/238cee3f34341f5340754ba8bc55597b78d13f6b))
* 플레이리스트 추천 곡·스크롤 제목 숨기기 설정 ([ad4271a](https://github.com/oneulddu/vitrine/commit/ad4271a984e1776c263832b1d6a95ce062f6c005))
* 플레이어 음질 표시 배지 ([711276b](https://github.com/oneulddu/vitrine/commit/711276b1d9a617f5c95735399718cc31157d709c))
* 한국어 번역 보완과 IPA 확장 제거 옵션 ([a516c02](https://github.com/oneulddu/vitrine/commit/a516c028325dd45a98ef14acf70296f7583d7fc0))


### Fixes

* 동영상 전환 버튼 숨기기가 적용되지 않던 문제 ([741a4cd](https://github.com/oneulddu/vitrine/commit/741a4cdb4c03dbd1101b8e2d30dd17c104ac0460))
* 번역 제거 후 가사 화면이 바로 돌아오지 않던 문제 ([b496b72](https://github.com/oneulddu/vitrine/commit/b496b7261910728df1ff78877a4c9445b235f752))
* 햅틱 엔진 정지·오류 후 복구 ([452d3cb](https://github.com/oneulddu/vitrine/commit/452d3cbd2e4fa4b95671932b20c83357d09f5b4c))

## [1.0.0-beta.27](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.26...v1.0.0-beta.27) (2026-11-06)


### Features

* upstream 탭·플레이어·헤더·DJ 개선 반영 ([b7987a1](https://github.com/oneulddu/vitrine/commit/b7987a1b179a82d51245fbf920db302022149f14))
* 가사 줄 생성 시간 예산과 TTML 괄호 배킹 보컬 분리 ([4707841](https://github.com/oneulddu/vitrine/commit/47078417ce4a96effb715fed8306be2a5fcf124d))
* 곡 차단·공유 카드·가사 표시 개선 추가 ([4e27144](https://github.com/oneulddu/vitrine/commit/4e271446fbe6167f1e21ff486a82502f28be6beb))
* 로컬 음악 아티스트·앨범·폴더 페이지 추가 ([8275390](https://github.com/oneulddu/vitrine/commit/8275390686ac6c55dd02e27e077674d9144619ea))
* 청취 통계 비교 차트와 연간 리캡 스토리 추가 ([24a99db](https://github.com/oneulddu/vitrine/commit/24a99db2ffdb4897141a7b276245434482f47645))


### Fixes

* 느린 가사 서버 때문에 뒤 소스 가사로 굳지 않게 ([56b58f2](https://github.com/oneulddu/vitrine/commit/56b58f2b60ee3445c6791e83b44d3e7d1e23a97f))
* 잠금 화면 가사 줄마다 깜빡임과 예전 여백 수정 ([7bd164a](https://github.com/oneulddu/vitrine/commit/7bd164a885942bf877398c69b32f25eae214e3f5))
* 잠긴 화면에서 Live Activity 가사가 멈추지 않게 ([7b5c7ce](https://github.com/oneulddu/vitrine/commit/7b5c7ce086b98789e72313b998df1fb1a2209a45))

## [1.0.0-beta.26](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.25...v1.0.0-beta.26) (2026-10-31)


### Features

* AutoMix 전환을 플레이어에 표시 ([598d35b](https://github.com/oneulddu/vitrine/commit/598d35b76e65fc2e8976d56358fc2b4902361125))
* 앨범 아티스트 얼굴과 트랙 ⋯ 색 추가 ([287715c](https://github.com/oneulddu/vitrine/commit/287715c86c15d1465d85eddd75edba4a218d7715))
* 앨범·아티스트 페이지에 beta.6 표현 추가 ([c6f0d5f](https://github.com/oneulddu/vitrine/commit/c6f0d5f53d8563ae769c9b5f22578e23ea2da1b7))
* 플레이어 설정에 고정 미리보기와 선택지 추가 ([8adf7f5](https://github.com/oneulddu/vitrine/commit/8adf7f577d0ab885bd37baec6de86580ff085fec))


### Fixes

* 크로스페이드 진행 막대 표시의 메인 스레드 멈춤 수정 ([15ddc37](https://github.com/oneulddu/vitrine/commit/15ddc37d4e87a105c51c974a1b45f802e19bb22e))
* 폰에서 나온 앨범 얼굴과 커버 경계선 수정 ([2661fa3](https://github.com/oneulddu/vitrine/commit/2661fa3ab2be62cc1bfb7595bd8bda1aa51099c2))

## [1.0.0-beta.25](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.24...v1.0.0-beta.25) (2026-10-29)


### Features

* 번역을 켜면 Spotify 가사 미리보기 자리에 번역 줄 표시 ([8c2f405](https://github.com/oneulddu/vitrine/commit/8c2f405726fc0ddd44816329f57978182d144c14))
* 커버 아래 가사 줄에 번역 붙이기 ([fd7a149](https://github.com/oneulddu/vitrine/commit/fd7a149ece51cb9da1dad9a5d101000c334384c8))


### Fixes

* AI 번역이 일부 줄만 채우고 비던 문제 ([d1ceaa9](https://github.com/oneulddu/vitrine/commit/d1ceaa90334f9f5cd518b99cf4c05feea79f825b))
* 가사창을 연 채 곡을 넘기면 가사가 옆으로 밀리던 문제 ([e52c771](https://github.com/oneulddu/vitrine/commit/e52c771d636516cfd3b1fa299560f99d79ec339a))
* 잠금 화면 가사 폭·반짝임 고치고 앨범아트 위 배치 추가 ([4f74191](https://github.com/oneulddu/vitrine/commit/4f74191f6d387ebbc05c4824c0f4eea2c20c4d08))

## [1.0.0-beta.24](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.23...v1.0.0-beta.24) (2026-10-29)


### Features

* Liveprog CPU 제한·시작 시간 제한 추가 ([d3866e3](https://github.com/oneulddu/vitrine/commit/d3866e3f0a195b2a70f5c9ac54edb27d4867ad3c))
* 길게 눌러 빨리 듣기 켜기·속도 설정 추가 ([0e2659d](https://github.com/oneulddu/vitrine/commit/0e2659d03142a821b0af2c5a1022a3ec09b203e0))
* 로컬 파일 정보 찾기 추가 ([461a9bc](https://github.com/oneulddu/vitrine/commit/461a9bcf0e34d4edc6067e81fd1ba61af96a7e69))
* 로컬 파일로 오디오 가져오기 추가 ([8c66bc5](https://github.com/oneulddu/vitrine/commit/8c66bc5e3b05ddca10817c56b3bd4dbcd4b62efc))
* 받은 커버·아티스트 사진 지우기 추가 ([904c247](https://github.com/oneulddu/vitrine/commit/904c2479a9aafb5d7bc32c645f3d7c1b144f2873))
* 비주얼라이저에 Poster·Cut 가사 스타일 추가 ([d49a921](https://github.com/oneulddu/vitrine/commit/d49a921a86ac273e7fe7aed488435a4c865679ff))
* 음악 앱처럼 플레이어 닫기 추가 ([aba7566](https://github.com/oneulddu/vitrine/commit/aba7566e64c9b374c8d0aecce61ea63941c4d19c))
* 잠금 화면 가사 Messages·Vinyl 배치 추가 ([ca50ec3](https://github.com/oneulddu/vitrine/commit/ca50ec3defde91eff71e83b4eb09ea7e46e068ab))
* 최소화한 미니 플레이어에 아티스트 줄 추가 ([b5fa607](https://github.com/oneulddu/vitrine/commit/b5fa607c18517ab2c1f754673a9430121212ec88))
* 출력 기기별 효과 프리셋·헤드폰 형태 필터 추가 ([19ae25f](https://github.com/oneulddu/vitrine/commit/19ae25f95e75a70d8d6b25cf3d15fd9d746c0b89))
* 클립 없는 곡의 전체 화면 커버 추가 ([97d348e](https://github.com/oneulddu/vitrine/commit/97d348ef962d1d0688ef8fac316a2be38ce93976))
* 클립 없을 때 비주얼라이저·스타일 섞기 추가 ([06d76fb](https://github.com/oneulddu/vitrine/commit/06d76fbb38c3dea5db9e423395ecf2ab4f079166))
* 페이지 헤더 스크롤 흐림·둥근 재생 버튼 추가 ([9282b1e](https://github.com/oneulddu/vitrine/commit/9282b1e4483572d1dd14a166ebc966b3ad2458b1))
* 홈 필터에서 팟캐스트·오디오북 칩 숨기기 추가 ([1fcb58d](https://github.com/oneulddu/vitrine/commit/1fcb58d96d52d60777d95d65da23da33d0180f37))


### Fixes

* Poster·Cut 글자가 커버·제목과 겹치지 않게 함 ([c345291](https://github.com/oneulddu/vitrine/commit/c34529117721664bf30e3c7e2f655c1dcc80d843))
* Poster·Cut 줄이 보일 때 실기기에서도 커버를 숨김 ([6b4704b](https://github.com/oneulddu/vitrine/commit/6b4704be47bd038297943aee60072d0753fd5880))
* Sing이 미리 소리를 자르지 않고 꺼진 뒤 리버브를 멈추게 ([3f9e8c5](https://github.com/oneulddu/vitrine/commit/3f9e8c50895d4ae52c40a59ce002e48d8a2e18b9))
* 가사 끝까지 스크롤, 빠진 줄만 다시 번역, 언어 감지를 메인 밖으로 ([514182a](https://github.com/oneulddu/vitrine/commit/514182ab9bbb2675c7a17663e8d3af55db2d1b0e))
* 강조색 전환이 기존 컨트롤을 놓치지 않고 애니메이션마다 할당하지 않게 ([a4a429d](https://github.com/oneulddu/vitrine/commit/a4a429dc5b5e7eef0b95213f5428be413621f591))
* 곡 도중 번역 언어를 바꾸면 이전 언어 번역을 바로 떼기 ([f9b62d7](https://github.com/oneulddu/vitrine/commit/f9b62d791107e796691991f40588c09024bc4b11))
* 공용 protobuf 디코더에 필드 개수 한도 추가 ([6c6e97a](https://github.com/oneulddu/vitrine/commit/6c6e97a656158f6798aa9097e48f36ed179f1087))
* 기본 강조색의 커버 따라가기와 재생 바 글자 크기 변경 ([9f2aa61](https://github.com/oneulddu/vitrine/commit/9f2aa617be3413b2d8b339ac0ec8b8cfe831e80f))
* 늦은 AutoEq 다운로드가 새 EQ를 덮지 않고 저장 창이 새지 않게 ([0a63b8c](https://github.com/oneulddu/vitrine/commit/0a63b8ca7e6da7687f37c7488dadd8d960bdcd1c))
* 대기 중인 메뉴 요청이 모드 패널을 Spotify 시트로 삼키지 않게 ([33df863](https://github.com/oneulddu/vitrine/commit/33df8633d4867ebf36e80926e7f992eab3de1a0d))
* 로컬 곡 커버 갱신, 가사 가져오기·글꼴 등록을 메인 밖으로 ([484290b](https://github.com/oneulddu/vitrine/commit/484290b6d25fe0bf857590afb9c03a419667bb22))
* 미리 받기 판정을 공용 판독기로 읽고 검색 기록의 룩 식별자 갱신 ([e4e982d](https://github.com/oneulddu/vitrine/commit/e4e982d0aa659c2f9cb10e78e9310c447f24d79f))
* 번역 호출이 없던 파일의 화면 문구를 한국어로 연결 ([59e4a03](https://github.com/oneulddu/vitrine/commit/59e4a03732e9225121c8159bba0e6cfdd2f02acb))
* 보관함 RTL 구분선과 한 글자 플레이리스트 제작자 이름 ([bffe6ac](https://github.com/oneulddu/vitrine/commit/bffe6ac911d03403c8e83d2556190b720a30d1a0))
* 설정 미리보기 카드를 오른쪽→왼쪽 언어에서 좌우 반전 ([f0a128d](https://github.com/oneulddu/vitrine/commit/f0a128d22ae13e323fafd0767e375ed6272c0bfb))
* 설정의 지금 재시작이 듣던 곡 기록을 잃지 않게 ([1498ea8](https://github.com/oneulddu/vitrine/commit/1498ea8baa582a8ff3666a52ee0887657a42307d))
* 시각화가 가사 뒤에서 주사율을 낮추지 않고 남은 줄을 지우게 ([d118f87](https://github.com/oneulddu/vitrine/commit/d118f8747181e3f4d68cc58440406107a476a9a0))
* 시트가 늦게 떠도 메뉴 선택이 사라지지 않게 ([0775c19](https://github.com/oneulddu/vitrine/commit/0775c19f75f7b84df5d7271a662c517e12325fde))
* 실기기에서 음악 앱식 닫기가 켜지지 않던 문제 ([6bb9eab](https://github.com/oneulddu/vitrine/commit/6bb9eab3f7cc74d625c1a63adf480da3dfbe9992))
* 액션 줄 미러가 Spotify가 끈 버튼을 켜진 것처럼 쏘지 않게 ([254d88a](https://github.com/oneulddu/vitrine/commit/254d88a5701670f7268f80a38b895c191e82357c))
* 오프라인 가사 번역을 고른 언어와 맞을 때만 복원 ([dd2efb2](https://github.com/oneulddu/vitrine/commit/dd2efb2749bdd5788727ef17243319a29147b647))
* 오프라인 가사 저장소가 공급자 번역과 출처 링크를 보관 ([8c061bc](https://github.com/oneulddu/vitrine/commit/8c061bc5db664763661f8d2e62919d95a1df9fd7))
* 잠금화면·Live Activity가 저장된 번역을 맞게 따르고 낡은 클립을 버리게 ([66fa4ce](https://github.com/oneulddu/vitrine/commit/66fa4ce2de24a61c5a398e018709141ccc23b818))
* 재생 기록이 꺼진 동안 들은 시간을 기록하지 않게 ([1631abd](https://github.com/oneulddu/vitrine/commit/1631abdfdffc7848e18eb5d820c6eb2abe70fea1))
* 재생 바가 " • " 든 제목을 잘못 나누지 않게 ([9f0eb96](https://github.com/oneulddu/vitrine/commit/9f0eb967fe638afae773966e8332563e9645c252))
* 줄바꿈된 한자어 읽기를 줄마다 나눠 표시 ([7974b31](https://github.com/oneulddu/vitrine/commit/7974b318ec535dbe7665c36491043716548f97f5))
* 초대 링크의 pt를 지키고 광고 표시는 광고 숨기기에서만 처리 ([cb61765](https://github.com/oneulddu/vitrine/commit/cb61765e3240e1ffaf321d6fb88186a2161aa5e9))
* 키체인 삭제 실패를 성공으로 처리하지 않게 ([12f06c2](https://github.com/oneulddu/vitrine/commit/12f06c287e93bc3f57dd7ca1f125c912d8f7ca64))
* 한 곡 반복과 같은 곡 연속 재생을 따로 세기 ([a62652b](https://github.com/oneulddu/vitrine/commit/a62652b2ec23d109a2d75361257cc41abf2ac665))


### Performance

* PiP 가사 글꼴이 메인에서 Core Text 등록을 하지 않게 ([f476912](https://github.com/oneulddu/vitrine/commit/f47691262e160a84ea9dda205e196fa2dec27e5d))
* PiP 설정 미리보기를 메인 밖에서 그리고 최신 것만 표시 ([f3beacf](https://github.com/oneulddu/vitrine/commit/f3beacf86a5b2af67a35373a3d1211aa43ca60b2))
* 가사 소스 해석과 LRCLIB 고르기를 메인 스레드 밖으로 ([69adbd2](https://github.com/oneulddu/vitrine/commit/69adbd226203cb09ea7ac287c5ba7b2ae6a8474b))
* 글꼴 화면이 등록을 기다리지 않고 늦은 로컬 커버를 반영 ([6ce7e9c](https://github.com/oneulddu/vitrine/commit/6ce7e9cae1f8551ca7b48c2ad56dab241d2b6a3a))
* 설정 화면이 레이아웃마다 창 전체를 훑지 않게 ([06b9322](https://github.com/oneulddu/vitrine/commit/06b9322050589aeb993ec4d2838079b20d106f43))
* 앨범 행의 E 배지를 바뀔 때만 다시 그리기 ([93ee5d6](https://github.com/oneulddu/vitrine/commit/93ee5d67b864e4c5cc4454754cfaf1a1fde40452))
* 재생 바가 레이아웃마다 큐 전체를 다시 훑지 않게 ([fe9f14d](https://github.com/oneulddu/vitrine/commit/fe9f14d427220cd6c21bd1a20e25e02dd8eaafd6))

## [1.0.0-beta.23](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.22...v1.0.0-beta.23) (2026-10-28)


### Features

* QQ 단어 타이밍·Spotify 재생 수·설정 검색 등 추가 ([291e0f0](https://github.com/oneulddu/vitrine/commit/291e0f0370ad573f464d000914a01ac7fd184b72))
* 곡별 효과 기억·앨범 노트·아티스트 아트워크 등 추가 ([95cc67c](https://github.com/oneulddu/vitrine/commit/95cc67c131e913914d0af30e24abbe306fc07e1a))
* 미리 받기 조건·한글 발음·키보드 단축키 등 7가지 추가 ([c044265](https://github.com/oneulddu/vitrine/commit/c0442651147994d8996a353e7916804d3cbc8154))


### Fixes

* install.sh가 설치할 iPhone을 JSON과 PHONE_UDID로 고름 ([505957f](https://github.com/oneulddu/vitrine/commit/505957f7e5edbbccb362c804b462a1afa115dbfc))
* Sing 명령 상태 경합·모델 다운로드 취소 경쟁 수정, 비활성 워커 정지 ([1b8ddf8](https://github.com/oneulddu/vitrine/commit/1b8ddf8a509e10563acfff01c397fa94d94dcbee))
* 가사 요청 실패 로그에 자격 증명이 담긴 URL을 남기지 않게 ([a18f441](https://github.com/oneulddu/vitrine/commit/a18f441fddb3d81d4908e3943a97025da5553128))
* 가사 응답의 null·과대값·잘린 TTML에 견디고 캐시 오류 수정 ([476682f](https://github.com/oneulddu/vitrine/commit/476682f7216c1108535153790260d48b3398751a))
* 가사 측정 경합·AI 메뉴 곡 혼동 수정, Fluid 120Hz 제한 해제 ([4713459](https://github.com/oneulddu/vitrine/commit/471345903f8d49b841d96d1c6cb56c6835f7ae03))
* 같은 리포트를 두 번 열 때 새 내용이 덮여쓰이지 않게 ([5a5a018](https://github.com/oneulddu/vitrine/commit/5a5a018b7dc66722b325d496fd6f36a8f52afd7c))
* 곡이 바뀐 뒤 이전 곡 언어 메뉴가 현재 곡을 바꾸지 않게 ([e751358](https://github.com/oneulddu/vitrine/commit/e751358f0c6ca982cfadd580940e676b746ef45a))
* 글꼴 가져오기가 그사이 바뀐 글꼴 선택을 덮어쓰지 않게 ([eef1d59](https://github.com/oneulddu/vitrine/commit/eef1d593ebdc605cc2b02d3e1ab3081cdface68a))
* 네이티브 앨범 아트워크 탭·커버 없는 곡의 배경 바로잡기 ([da10186](https://github.com/oneulddu/vitrine/commit/da101869b5d5d1bd373e4dfef335e2bee5f96974))
* 드라이버 토큰이 로그·내보내기·진단에 새지 않게하고 한 번 교체 ([2c085ea](https://github.com/oneulddu/vitrine/commit/2c085ea74c3609b036444b3913dd9d8f40684e0b))
* 드라이버의 읽기 전용 pref가 로그 대기 기준점을 옮기지 않게 ([26b62c0](https://github.com/oneulddu/vitrine/commit/26b62c03935dc2af16e21a7a4e638f2c4ff5609a))
* 로컬 가사 뷰어가 빠른 곡 전환에서 가사를 두 벌 보여주지 않게 ([fdc1407](https://github.com/oneulddu/vitrine/commit/fdc1407310f1821f78537b33d1a5528cb71a2418))
* 로컬 곡 커버를 메인 밖에서 읽고 첫 읽기 실패를 복구 ([ca12a17](https://github.com/oneulddu/vitrine/commit/ca12a17de561dc65110a85537d96b4bd2bf6fb7c))
* 무료 글꼴 다운로드가 그사이 바뀐 글꼴 선택을 덮어쓰지 않게 ([14e9109](https://github.com/oneulddu/vitrine/commit/14e91091c12a9bdfd8f70bb64bd9363f1a4713a7))
* 비활성 메뉴 행 실행·아티스트 섹션 높이·한 글자 앨범 제목 수정 ([3bb343a](https://github.com/oneulddu/vitrine/commit/3bb343a6baa2de5ca3589a4e010a4fc056624d31))
* 설정 미리보기에서 Colours 배경이 단색으로 멈추지 않게 ([281c1cc](https://github.com/oneulddu/vitrine/commit/281c1cc50f15e88cd75a3a8025174fe2666def5d))
* 스타일 미리보기 라벨·같은 앨범 Halo 커버·다운로드 글리프·가사 탐색 고정 수정 ([330cfec](https://github.com/oneulddu/vitrine/commit/330cfec775d0565f879514e8927327f37d44051b))
* 시계 변경에 흔들리지 않는 청취 시간, 폰트·커버 가져오기를 메인 밖으로 ([d27302c](https://github.com/oneulddu/vitrine/commit/d27302ce0ab0b6ccbc32ba790502468e9adc8252))
* 오디오 출력 전환 중 DSP 동시 렌더·감쇠 누락·유닛 누수 수정 ([4516dfa](https://github.com/oneulddu/vitrine/commit/4516dfa6d2ecc8263e12b2dcca2bec430dbccc8c))
* 음절 단위 가사 단어가 줄 끝에서 갈리지 않게 ([dcfb0b8](https://github.com/oneulddu/vitrine/commit/dcfb0b8c8ef15308b66aec1be5c2939f869e966d))
* 일시정지한 새 곡을 잠금화면이 이전 곡으로 되돌리지 않게 ([4dabac9](https://github.com/oneulddu/vitrine/commit/4dabac99d4994bd41c0e0e1dc9273ac6cc517fc5))
* 잘못된 설정값 실행 크래시와 What's New·투어·리포트 오류 수정 ([ecdd00b](https://github.com/oneulddu/vitrine/commit/ecdd00be256b8d02c353fec15742fc877c1f3a60))
* 잠금화면 가사·아트워크의 낡은 상태와 번역 누락 바로잡기 ([3a17a7c](https://github.com/oneulddu/vitrine/commit/3a17a7ccd1eb2fd8fdc8438a7629d0d4a647edfc))
* 잠금화면 커버를 기본 아트워크 우선·교정 가능하게, URI 로딩은 병렬로 ([fad8d27](https://github.com/oneulddu/vitrine/commit/fad8d27e9a0bc254091894b01df79b988a98a5f1))
* 재사용된 홈 카드에 바로가기 타일 스타일이 되살아나지 않게 ([116a6f0](https://github.com/oneulddu/vitrine/commit/116a6f0bc20a552519e1e370d1f280ce70665357))
* 재생 통계가 늦게 도착한 곡 메타데이터를 기록 ([541a988](https://github.com/oneulddu/vitrine/commit/541a98879a205362b8caaaa4a5644b5da20d668e))
* 정수 출력 클리핑·Lossless 메인 파일 작업·꺼진 출력 제어 비용 수정 ([7e22e3e](https://github.com/oneulddu/vitrine/commit/7e22e3e9a3cb1f93f9e4fc4e45c804d391330c59))
* 청취 기록이 실패·강제 종료·가져오기 중에 사라지지 않게 ([8e49753](https://github.com/oneulddu/vitrine/commit/8e49753b79580f8867136c6f90f5fd90f82b53b7))
* 커버 아래 가사 줄이 Spotify 미리보기와 겹치지 않게 ([f262802](https://github.com/oneulddu/vitrine/commit/f262802ec1554824d05610c466e7c8405703a237))
* 탭 탐색 확인이 다음 곡·빠른 재생에서 다시 탐색하지 않게 ([436aadb](https://github.com/oneulddu/vitrine/commit/436aadbe41b0ffc494318e67b29a23a9b60f5100))
* 탭 하나일 때 최소화 막고 탭 아이콘·미리보기 갱신 바로잡기 ([44429ee](https://github.com/oneulddu/vitrine/commit/44429ee290ef032256d7d41d15cbbbab8467f198))
* 플레이어 사진 배경을 메인 밖에서 준비하고 늦은 가져오기가 새 선택을 덮지 않게 ([46db1c7](https://github.com/oneulddu/vitrine/commit/46db1c765e9564e9a65ddc3eedccdbbadb407bd3))
* 홈 모델이 없을 때 Top picks 오선택 반복과 ⋯ 레이아웃 진단 비용 제거 ([27e4fd3](https://github.com/oneulddu/vitrine/commit/27e4fd3c94c7780383463efd0692d6fef23c3640))


### Performance

* 가사 PiP·잠금화면이 저장된 번역을 메인 밖에서 읽게 ([46e6d80](https://github.com/oneulddu/vitrine/commit/46e6d805bacbdaa92e6e8271a35d1436f4a7ce35))
* 가사 단어 조립을 선형으로, 로컬 LRC 조회를 메인 밖으로, 실패 기록에 상한 ([4f766d6](https://github.com/oneulddu/vitrine/commit/4f766d6a3ab1120c0f214d7c01f1d03afe4b36f3))
* 가사 목소리 정렬을 선형으로, Spicy·Deezer 키체인을 한 번만 읽게 ([fcd4baa](https://github.com/oneulddu/vitrine/commit/fcd4baae17a4aa361a486193a548cb067459c906))
* 가사 상태가 그대로면 사진 배경을 다시 꾸미지 않게 ([167d37c](https://github.com/oneulddu/vitrine/commit/167d37c74eafaf91486d4f9adea487f63996e70a))
* 번역 서비스 키 표시가 매초 키체인을 조회하지 않게 ([41f2d50](https://github.com/oneulddu/vitrine/commit/41f2d50e388dd684255d3cf03a96d684204a0912))
* 앨범 재생 횟수가 곡마다 전체 기록을 다시 세지 않게 ([f1ef66d](https://github.com/oneulddu/vitrine/commit/f1ef66d83f5c3b648560012448c20c986bfef11b))
* 잠금화면 모션 캐시 작업을 메인 밖으로 옮기기 ([dde2575](https://github.com/oneulddu/vitrine/commit/dde257593a1ef1edcaefa28b9a46210a8ce90ed8))
* 저장된 번역 요약을 메인에서 매초 다시 세지 않게 ([230d147](https://github.com/oneulddu/vitrine/commit/230d14794fbb5a916bd6fd8e8742707d04556d78))

## [1.0.0-beta.22](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.21...v1.0.0-beta.22) (2026-10-25)


### Features

* a 20th Anniversary app icon to pick in Appearance ([#69](https://github.com/oneulddu/vitrine/issues/69)) ([bd88494](https://github.com/oneulddu/vitrine/commit/bd8849475541cf8b01ed164de5a92805be295b5b))
* a Full bleed covers switch for album and playlist pages ([#123](https://github.com/oneulddu/vitrine/issues/123)) ([aead201](https://github.com/oneulddu/vitrine/commit/aead201b043ee8a6ed70b08a0f6727e322dc6ef9))
* a switch shows the Top picks heading on the redesigned Home ([#129](https://github.com/oneulddu/vitrine/issues/129)) ([7b40843](https://github.com/oneulddu/vitrine/commit/7b40843cbdc6b06fdc2ee05f36eeb8e089881e19))
* Hide the controls can keep the title over the lyrics ([#133](https://github.com/oneulddu/vitrine/issues/133)) ([68c5aaf](https://github.com/oneulddu/vitrine/commit/68c5aafd5bb1896ea8cce51079ae7768d88d6c80))
* Hide upsells and Hide ads cover the flags new in 9.1.94 ([b2409e9](https://github.com/oneulddu/vitrine/commit/b2409e9e5c9143bbe412af698ab7fa99c21a3195))
* Labs shows only the flags this Spotify has, and adds the agent button ([e0791fb](https://github.com/oneulddu/vitrine/commit/e0791fb8ccd4b0b57f9350b5338745a4aebc89e4))
* lock screen lyrics can show the line's translation ([#130](https://github.com/oneulddu/vitrine/issues/130)) ([0dc24ae](https://github.com/oneulddu/vitrine/commit/0dc24aed7df91776c1f84037818b4bf5e83c098c))
* **lyrics:** bump Gemini to 3.8 Flash and add thinking and timeout settings ([#102](https://github.com/oneulddu/vitrine/issues/102)) ([067d3bf](https://github.com/oneulddu/vitrine/commit/067d3bfa61749c8c46de1f74a606ade217e79cf6))
* prompt to download missing languages with native sheet and Translate settings fallback ([#105](https://github.com/oneulddu/vitrine/issues/105)) ([11de324](https://github.com/oneulddu/vitrine/commit/11de3249b0f9d792d7253c0a84dfdad912070590))
* Spoof Premium adds shuffle settings, smart shuffle in Jams and Automix ([0482bf6](https://github.com/oneulddu/vitrine/commit/0482bf6d5fc57e709430633da112436f39af8598))
* Spoof Premium drops more of Free's limits, Hide upsells hides 4 more ([a93fd9e](https://github.com/oneulddu/vitrine/commit/a93fd9ef16cd316826511002c5f0511d8033e1dc))
* Spoof Premium shows the DJ in more countries (experiment) ([259074d](https://github.com/oneulddu/vitrine/commit/259074dbbf230c51bdf4ec6aa99fee87986881ee))
* Spoof Premium turns off the DJ's Premium-only flag, Labs adds auto mix ([d556d38](https://github.com/oneulddu/vitrine/commit/d556d3899a22749fca5d99a68070ca8942468601))
* switches to hide shuffle and repeat on the redesigned player ([#120](https://github.com/oneulddu/vitrine/issues/120)) ([14da2d2](https://github.com/oneulddu/vitrine/commit/14da2d286c390d179d964aaad6286fbad08180ea))
* the player footer uses the Music app's AirPlay and queue glyphs ([#125](https://github.com/oneulddu/vitrine/issues/125)) ([0524388](https://github.com/oneulddu/vitrine/commit/05243887151ceb3f9530533480fd078254618c9f))
* the redesigned Home title can stay at the top as Home scrolls ([#121](https://github.com/oneulddu/vitrine/issues/121)) ([ed3d94e](https://github.com/oneulddu/vitrine/commit/ed3d94ee1566c0a1a5e256b79ea5a6e3ee64f501))
* 가사에서 부르는 줄 바로 옆 줄은 선명하게 두고 두 줄부터 흐림 ([765ff56](https://github.com/oneulddu/vitrine/commit/765ff565838573475f512f4cf378cdf49d9ca51a))
* 앨범 버튼 줄 가운데 정렬과 다운로드·⋯ 유리 캡슐, 탭바 아이콘만 기본값 ([e86d350](https://github.com/oneulddu/vitrine/commit/e86d35074879bf329f74cff9cb1b2342282d9a32))
* 움직이는 아트워크 위 잠금화면 가사를 밝은 영상에서도 읽히게 개선 ([9f8c034](https://github.com/oneulddu/vitrine/commit/9f8c0347e7b49a0db02f00a45eab3fb06292a25b))
* 잠금화면 가사 레이아웃 선택, 긴 가사 넘침 방지, 움직이는 아트워크 어둡기를 여러 프레임 기준으로 ([ed7987f](https://github.com/oneulddu/vitrine/commit/ed7987f9b2068433a1454c54a3ba2e62a1cf6f27))
* 잠금화면 가사를 흐린 커버 배경과 왼쪽 정렬 레이아웃으로 변경 ([51978ca](https://github.com/oneulddu/vitrine/commit/51978ca6a737d4d3f42c6c760a07c2fd20afe2bc))


### Fixes

* an imported LRC file stays the song's lyrics with word timing preferred ([#119](https://github.com/oneulddu/vitrine/issues/119)) ([83ac863](https://github.com/oneulddu/vitrine/commit/83ac863ec107b5fa1da7013d1c193fadd7606b0c))
* crossfade and AutoMix reach the player under Spoof Premium ([#127](https://github.com/oneulddu/vitrine/issues/127)) ([674e6b6](https://github.com/oneulddu/vitrine/commit/674e6b691795d17fb349e6ce278f7e6bd1cc81b4))
* cut the work hooks do on every frame, layout pass and player report ([#96](https://github.com/oneulddu/vitrine/issues/96)) ([ae17609](https://github.com/oneulddu/vitrine/commit/ae17609936010764ba57da746dfb1745fc180059))
* Fluid keeps a dark cover's colors, and the lyrics blur is not gray ([#124](https://github.com/oneulddu/vitrine/issues/124)) ([9ceef37](https://github.com/oneulddu/vitrine/commit/9ceef370981b63e2566d635b1cd050bcb1f0b79c))
* Gemini 발음·설명 작업에 고른 타임아웃과 thinking 설정 적용, 잠금화면 가사 지연값 동시 접근 수정 ([8aa8b88](https://github.com/oneulddu/vitrine/commit/8aa8b88cba7d1ad12ccee0a0b359c268873a7005))
* keep Canvas in shared stories while the redesign hides it ([#131](https://github.com/oneulddu/vitrine/issues/131)) ([722e908](https://github.com/oneulddu/vitrine/commit/722e9083ba458b77537c4df022b265a56531d752))
* let Siri read the login in sideloaded builds ([#143](https://github.com/oneulddu/vitrine/issues/143)) ([44b285e](https://github.com/oneulddu/vitrine/commit/44b285e2697e1f3f3ac41c930d81cc1325b0082b))
* Make audio hook features work in LiveContainer ([#59](https://github.com/oneulddu/vitrine/issues/59)) ([81dd6f5](https://github.com/oneulddu/vitrine/commit/81dd6f52c247ba067433b9cda475953bc270096c))
* Sing 화면 소리 크기가 창 경계에서 빠지지 않게 수정 ([cbf1fe5](https://github.com/oneulddu/vitrine/commit/cbf1fe59c84ef0b07cac7ee8f0c477f3a6df603f))
* **speed:** recover from buffer starvation during high-speed playback ([#103](https://github.com/oneulddu/vitrine/issues/103)) ([0d75bf0](https://github.com/oneulddu/vitrine/commit/0d75bf0a2ae36ad0afc42c2291d0658afb7bad06))
* the animated cover is dimmed only where text sits ([#132](https://github.com/oneulddu/vitrine/issues/132)) ([99ed3a4](https://github.com/oneulddu/vitrine/commit/99ed3a4345599e4bca3342ff077a54f32a17d607))
* the player opens without a flash and closes onto its mini player ([#122](https://github.com/oneulddu/vitrine/issues/122)) ([e4baa5b](https://github.com/oneulddu/vitrine/commit/e4baa5be06a53a8ff631a3dd587ec7ec24df325b))
* 가사 소스가 null 길이·플래그에서 죽지 않게 ([78cb34b](https://github.com/oneulddu/vitrine/commit/78cb34ba09f813f01d5522744ed672b863d85b6a))
* 백그라운드에서 넘긴 곡의 가사가 돌아왔을 때 사라지지 않게 ([2600f6d](https://github.com/oneulddu/vitrine/commit/2600f6d52a4614481d39ecd8e2d6e17cd973ed04))
* 앨범 페이지가 나타날 때 ⋯가 맨 글자로 보이지 않게, RTL에서 캡슐을 왼쪽에 ([d0d26d6](https://github.com/oneulddu/vitrine/commit/d0d26d6bb6dda171fbac7e1ab62cf1626d013367))
* 앨범 하단 섹션이 높이를 계속 다시 재며 멈추지 않게 ([e586595](https://github.com/oneulddu/vitrine/commit/e586595d4bf7db471ccbfee323e884209b07f50d))
* 업스트림 이식 후 빌드·하네스 정리 ([4c3c33b](https://github.com/oneulddu/vitrine/commit/4c3c33b3173ed6abe48e3b12ec74685b7d67fff1))
* 잠금화면 가사 설정 변경 감지를 여러 스레드에서 동시에 받아도 안전하게 ([8ed9e38](https://github.com/oneulddu/vitrine/commit/8ed9e38f3e8cf5987c161be8fa5423223ee6c0bd))
* 차단 카운터가 요청 훅에서 설정을 쓰지 않게 ([821cfed](https://github.com/oneulddu/vitrine/commit/821cfed271f1ddef42cca67ce702e7840ad2e17f))
* 플레이어 배경 미리보기 연타 크래시와 볼륨 줄 깜빡임 수정 ([f6ed07c](https://github.com/oneulddu/vitrine/commit/f6ed07c75e9d8a434351d8bee76a4d7131045cc0))

## [1.0.0-beta.21](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.20...v1.0.0-beta.21) (2026-10-24)


### Features

* Add to Queue on an album page's menu with Spoof Premium ([#88](https://github.com/oneulddu/vitrine/issues/88)) ([9af97fd](https://github.com/oneulddu/vitrine/commit/9af97fd08705e4bd3c2230910a45b53910bd654e))
* AI 연결 진단과 번역 테스트를 분리하고 오류 정보 보호 ([2717239](https://github.com/oneulddu/vitrine/commit/2717239796b16b5b1db4800ead8df093dcc474db))
* Automatic in Lyrics Source, and a switch to prefer word-by-word timing ([b5984fa](https://github.com/oneulddu/vitrine/commit/b5984fa528b5782f9e33ddb9439d2c185c6af6df))
* Claude·Gemini 모델 목록을 여러 페이지까지 불러오기 ([98d4c6a](https://github.com/oneulddu/vitrine/commit/98d4c6aeaa5022055b2151f6e53fde2ae5f809db))
* Genius gives untimed lyrics for a track no other source has ([6cd4661](https://github.com/oneulddu/vitrine/commit/6cd4661c6603278d38eebbc342eaa4b3384e3e75))
* iPad에서 가사를 커버 옆에 배치하고 하드웨어 키보드 단축키 추가 ([aa59326](https://github.com/oneulddu/vitrine/commit/aa5932672e5f031f06864aee03d769dcdfb618c1))
* LRCLIB lyrics time each word when the record carries a Lyricsfile ([2f29c5a](https://github.com/oneulddu/vitrine/commit/2f29c5af10c756f782eb0372f8f9d290ed50cba8))
* pick the lyrics source for the playing song from the redesigned player's ⋯ ([fd8bf23](https://github.com/oneulddu/vitrine/commit/fd8bf23ecaff8bc7ab8da0401b2ce9f77bd17442))
* PiP 글꼴 설정에 고정 미리보기와 접근성 레이아웃 추가 ([7f622b4](https://github.com/oneulddu/vitrine/commit/7f622b4f1ac250433d15905bf8f032d52e1cc9fe))
* Search·Playlists 설정 페이지와 플레이리스트 전체 화면 커버 추가 ([2e39a19](https://github.com/oneulddu/vitrine/commit/2e39a1940af3dc27cf534d4591b632691576fb7c))
* split tabs as their own list ([81be885](https://github.com/oneulddu/vitrine/commit/81be885fc7b2caab3155dc9c372941fafe59f5f8))
* the songs liked by one artist get the redesigned playlist page ([e5f2215](https://github.com/oneulddu/vitrine/commit/e5f2215ae2a2d221ff02c21adec2e829d34a4545))
* Vitrine 앱 아이콘 색 변형 네 가지 추가 ([efe2224](https://github.com/oneulddu/vitrine/commit/efe22249868b586f5d1f4cb2f25245f15306829c))
* Workshop의 가사 스타일 행에 새 기능 표시 ([6b4bf05](https://github.com/oneulddu/vitrine/commit/6b4bf055ed051acced0f3d50c205b8a585a5c28a))
* 가사 번역 지시문에 자연스러운 문체와 줄별 의미 보존 기준 추가 ([490db1b](https://github.com/oneulddu/vitrine/commit/490db1bef4306c15bc7570522f2d74b506db32e4))
* 가사 번역을 줄 ID 형식으로 전환하고 응답 정합성 검증 ([56248b0](https://github.com/oneulddu/vitrine/commit/56248b069c82fabaf76033c3f7bff0258dc4bfef))
* 가사 스타일과 셰이더 룩을 Workshop·가사 페이지·플레이어 메뉴에서 선택 ([d6ca578](https://github.com/oneulddu/vitrine/commit/d6ca578b9aa44b5fa262ed140cb6b8eb634a7fd0))
* 가사 원문·발음·번역별 크기·굵기·밝기 설정 추가 ([0e293bd](https://github.com/oneulddu/vitrine/commit/0e293bde49312871e93f487ad0a1d86bbad9c2af))
* 설정 검색에서 한글 초성으로 항목 찾기 ([4f18cda](https://github.com/oneulddu/vitrine/commit/4f18cdafc0b8516676efc349bcea5fb50bf3c45e))
* 설정에 새 기능 표시와 그림으로 고르는 앱 아이콘 추가 ([328f7ca](https://github.com/oneulddu/vitrine/commit/328f7ca64e1e24d3f58e5ea71bd047644ad0a835))
* 앨범 표지를 전체 화면으로 보고 트랙별 재생 횟수 표시 ([4331fa9](https://github.com/oneulddu/vitrine/commit/4331fa9114d227124b5ea27f1eb28963a6512116))
* 청취 통계를 주·월·연 단위로 넘겨 보고 연속 기록을 카드로 표시 ([05b8aa8](https://github.com/oneulddu/vitrine/commit/05b8aa8a189f8545e54c111b81060dea7bf9906c))
* 키체인 비우기, 기기 내 번역기 스위치, 원문 반복 번역 숨기기 ([93a4f6c](https://github.com/oneulddu/vitrine/commit/93a4f6c961e73280a49bd7c3058ab707c1707093))
* 플레이어 배경에 가사를 그리는 비주얼라이저 스타일 추가 ([accf6b3](https://github.com/oneulddu/vitrine/commit/accf6b3f97a38d721d9c6caec61663298840c6e3))
* 플레이어 버튼·재생 시간·트랙 행·미니 플레이어에 Music 앱식 터치 반응 추가 ([0d8d72d](https://github.com/oneulddu/vitrine/commit/0d8d72df530c3a7e50cf624c2ba0bad5f5703c27))
* 플레이어에 Music 앱식 상단 손잡이·커버 아래 가사 한 줄·다음 재생 목록 추가 ([2771002](https://github.com/oneulddu/vitrine/commit/2771002b540daefb01ec34a9090f111573b98126))
* 화면 녹화를 붙여 문제를 신고하고 내 신고를 다시 열어 덧붙이기 ([9487dae](https://github.com/oneulddu/vitrine/commit/9487dae13ea7251f98ffcaeb3253f5734658466c))


### Fixes

* a held word's glow in the redesigned lyrics is no longer cut at the word's edge once it is sung ([1115fff](https://github.com/oneulddu/vitrine/commit/1115fff859a37374e0a2da784412f8522a8a0061))
* a hostile or unusual Lyricsfile no longer crashes Spotify or loses its word timing ([cb17b35](https://github.com/oneulddu/vitrine/commit/cb17b35734a0761e1706e446a4fcdf77ab44d01b))
* a lyrics source picked as "Not synced" stays picked ([c2f2707](https://github.com/oneulddu/vitrine/commit/c2f27071acf372d52b599eda4cb4181332e5bce5))
* a lyrics source picked while the song's walk runs stays picked ([a8096eb](https://github.com/oneulddu/vitrine/commit/a8096eb68a64d11ac62df0f1ca94632b3317dc01))
* a Lyricsfile nested past 16 levels or over 256 KB is refused before it is parsed ([875cb27](https://github.com/oneulddu/vitrine/commit/875cb27d1c5f6d90a1a7ffad0a453375b48be27f))
* a Lyricsfile whose end_ms is null keeps its word timing ([374be33](https://github.com/oneulddu/vitrine/commit/374be33c9afced650d756dae3ce70eb18156a15b))
* a null "instrumental" in a Genius reply does not crash the song match ([84b1a78](https://github.com/oneulddu/vitrine/commit/84b1a78e800a84380fad558ba27ea93e9ffdeefb))
* a walk preferring word timing logs once that it asks on ([1e3f9b9](https://github.com/oneulddu/vitrine/commit/1e3f9b928c1b8482c8325c1ac13dd21d876c60ef))
* a walk run while the picked source's request failed answers as the order's ([3e35729](https://github.com/oneulddu/vitrine/commit/3e35729efa173028bf8e96540643e3b52027445d))
* an LRCLIB record's words count only once its Lyricsfile reads ([b609e25](https://github.com/oneulddu/vitrine/commit/b609e25ef67547f057c2a828686a28c84ff782ca))
* Apple Music's animated cover keeps its shape in the redesigned player ([#57](https://github.com/oneulddu/vitrine/issues/57), [#40](https://github.com/oneulddu/vitrine/issues/40)) ([aca00b6](https://github.com/oneulddu/vitrine/commit/aca00b60ceea730852ff005e5014e708355bebee))
* Automatic keeps lines for at most 40 picked songs ([e57c352](https://github.com/oneulddu/vitrine/commit/e57c35246816984f26670fcf489b504a3745039b))
* Automatic puts back what the track showed before its pick, or asks again ([7ca0e1c](https://github.com/oneulddu/vitrine/commit/7ca0e1c55fb9ba5703e9b025dd7f547a880e9abe))
* Follow the cover repaints shuffle and repeat on the next cover ([4ad0f0d](https://github.com/oneulddu/vitrine/commit/4ad0f0de7c389bc773d3da2277a2f75d5ea72a00))
* Genius is not asked for a track Spotify has its own lyrics for ([e496a7d](https://github.com/oneulddu/vitrine/commit/e496a7dcc682d051c32b7fc884cb68ebcb908e83))
* Genius is not asked once another source has lyrics ([a5b488b](https://github.com/oneulddu/vitrine/commit/a5b488bdece70247c91c509c799e17e1dc8bbd7b))
* Genius picked from the player's ⋯ is asked for a track Spotify has lyrics for ([6ba5614](https://github.com/oneulddu/vitrine/commit/6ba5614a76d89fe1e4763ca63340c455c1cf45a3))
* LRCLIB reads a Lyricsfile off the main queue ([38d412b](https://github.com/oneulddu/vitrine/commit/38d412bb09be8346c8aa367162e690142acb54a2))
* LRCLIB reads a Lyricsfile only when the record says it times words ([ba2d8d2](https://github.com/oneulddu/vitrine/commit/ba2d8d2239212f339a1d0125e8c2e32ae8b12fa9))
* LRCLIB's search answers only with a record that is the track ([dc3d67c](https://github.com/oneulddu/vitrine/commit/dc3d67c1e6ec6182a5d7af23278ddb0e0fce4f38))
* LRCLIB's search keeps a record whose artists are joined by a word ([82c07ef](https://github.com/oneulddu/vitrine/commit/82c07efa1517bc382124637330707d7e50cee7f8))
* LRCLIB's search no longer crashes on a null LRC when the track's length is unknown ([d702d4e](https://github.com/oneulddu/vitrine/commit/d702d4e37d70ec6ff7ffd2b31c513e2e6f7cb658))
* Lyrics Source opens a panel that lists each source as it answers ([ca25ffd](https://github.com/oneulddu/vitrine/commit/ca25ffdce7c8e9456cdb6d3e6605ee3f8da301a2))
* NetEase, KuGou and Musixmatch no longer end a joined word before its pieces are sung ([a2dffdf](https://github.com/oneulddu/vitrine/commit/a2dffdfc60b5ea4c047658aa130a01f404f68b80))
* Sing이 원곡 보컬 대신 작은 음량으로 시작 ([d99aff1](https://github.com/oneulddu/vitrine/commit/d99aff14f5af0d15533b6a13d22daf3d7b18fa68))
* Spotify's own lyrics count again for a track whose picked source did not answer ([02a8de0](https://github.com/oneulddu/vitrine/commit/02a8de0def3059102b3f76502bcc6f3b1584ce6d))
* the Genius match keeps a lead named before "feat." and skips titles with no words ([944030e](https://github.com/oneulddu/vitrine/commit/944030e7e9cd7a6485de008af541cfe3fb698ffd))
* the genius-lyrics and lyrics harnesses link with the Genius match ([7763999](https://github.com/oneulddu/vitrine/commit/7763999dfdc58a0e052a85d20e3c5c8fb1087fe5))
* the lyrics harness links with the source pick ([5dbc6bf](https://github.com/oneulddu/vitrine/commit/5dbc6bff3a533a51715e83e42aafc560644b6b29))
* the lyrics harness runs the Gemini item through its handler ([56b746d](https://github.com/oneulddu/vitrine/commit/56b746d5bd667ababd47a123dd4579cbb2c51252))
* the lyrics source menu asks again after a failed request ([3a3bfc6](https://github.com/oneulddu/vitrine/commit/3a3bfc6f8469f2f3284dade6d24ec82c6c5588f9))
* the lyrics source menu goes back to Automatic when the picked source has nothing ([b3ec3d0](https://github.com/oneulddu/vitrine/commit/b3ec3d0b10f77613ccbcf4556b24aa8cf912a7ca))
* the Lyrics Source submenu lists the sources at once and fits without scrolling ([ae2f6ea](https://github.com/oneulddu/vitrine/commit/ae2f6ea1f4f5d8ad6e1a90cf01de0dbcf4cddd8b))
* the now playing bar in the tab bar's row lets touches on its old place through to the page ([cfc9710](https://github.com/oneulddu/vitrine/commit/cfc9710dee7358b5f873208de315309000c3ace6))
* the player's foot takes black when the poster's last rows do not draw ([1fdb3d9](https://github.com/oneulddu/vitrine/commit/1fdb3d9c0f5ffd1e807d7967d78128b5df76b5a8))
* the redesigned player's footer glyphs take taps over their whole height ([9cd3df4](https://github.com/oneulddu/vitrine/commit/9cd3df42e8a74bdaead460373d984ebe58cfd5e7))
* the redesigned player's volume slider takes the progress bar's thumbless style ([06c161a](https://github.com/oneulddu/vitrine/commit/06c161adca0b144b4144888d67ea3faca8899682))
* the volume slider keeps its thumbless style when MPVolumeView makes a new slider ([9a17156](https://github.com/oneulddu/vitrine/commit/9a17156252f38d0cdf6a998bf2406fd5f32d2530))
* the volume slider's speaker glyphs line up with its track ([#86](https://github.com/oneulddu/vitrine/issues/86)) ([9b7f51f](https://github.com/oneulddu/vitrine/commit/9b7f51f7990b1a96d8d719979d36343dbe80bdaf))
* 가사 소스 선택과 자동 전환이 이전 응답에 덮이지 않게 수정 ([6be1a5f](https://github.com/oneulddu/vitrine/commit/6be1a5f26dca80387f74394a6cd8804583daba0f))
* 가사가 열려 있는 동안 화면이 꺼지지 않도록 기본값 변경 ([f61f91b](https://github.com/oneulddu/vitrine/commit/f61f91b90ba6ef9f6b99f07207a38e6b31cdd94f))
* 업스트림 가사 소스 반영 후 빌드·하네스 정리 ([6966a73](https://github.com/oneulddu/vitrine/commit/6966a732ca382ab0dfa758461e967910b513201f))
* 업스트림 가사 소스 선택·탭 분리 목록 한국어 문자열 추가 ([a2c4435](https://github.com/oneulddu/vitrine/commit/a2c4435ad9ddd6391a06c5e6813c40963572b3e0))
* 잠금화면과 PiP 표지 로딩 실패를 한 번 재시도 ([2b6e00e](https://github.com/oneulddu/vitrine/commit/2b6e00e7766cd1c786ecc5cb31d0d41d998472e3))
* 표지를 기다리는 시간을 줄여 페이지를 더 빨리 표시 ([1a51cd2](https://github.com/oneulddu/vitrine/commit/1a51cd2349d211b7facf61fe523f098d306d1208))

## [1.0.0-beta.20](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.19...v1.0.0-beta.20) (2026-10-22)


### Features

* PiP 번역과 글꼴 설정을 추가하고 이동 동작 개선 ([49a1ad1](https://github.com/oneulddu/vitrine/commit/49a1ad1e7d688f871b7693ae4ae166b35e9b11a9))


### Fixes

* Tailscale AI 연결 정책과 오류 진단 보완 ([7468c66](https://github.com/oneulddu/vitrine/commit/7468c66718bf7d4a28ca8e815700d2c9a2c1be68))
* 잠금화면 표지 자리표시자와 늦은 갱신 수정 ([76f221d](https://github.com/oneulddu/vitrine/commit/76f221d08fd85fbd6dbe1694a6dc08ebf7ccd3e9))

## [1.0.0-beta.19](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.18...v1.0.0-beta.19) (2026-10-22)


### Features

* 선택한 곡 다운로드와 자동 좋아요 옵션 추가 ([38da0c5](https://github.com/oneulddu/vitrine/commit/38da0c533c6befe86381cb2d6adbc62b21d5ba65))
* 잠금화면 아트워크 안정화와 가사 배경 및 PiP 메뉴 개선 ([0798ef4](https://github.com/oneulddu/vitrine/commit/0798ef49f27128b304883f7eeb689bba56285ca0))

## [1.0.0-beta.18](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.17...v1.0.0-beta.18) (2026-10-21)


### Features

* Pixie 다운로드 매니저와 한국어 현지화 통합 ([d987209](https://github.com/oneulddu/vitrine/commit/d9872092acaef184415a55a094560a5d1fc6cf90))

## [1.0.0-beta.17](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.16...v1.0.0-beta.17) (2026-10-20)


### Features

* Mod Settings에 설정 검색 추가 ([3f527a9](https://github.com/oneulddu/vitrine/commit/3f527a93ae2d07b0a5c9f4b8332c8371af530471))
* PiP 가사 첫 버전 추가 ([ac2f9e1](https://github.com/oneulddu/vitrine/commit/ac2f9e1a28c52a40f79b251e5013c4b52997a281))
* PiP 가사 프레임에 최소 글자 크기와 말줄임, PNG 확인 명령 추가 ([004150d](https://github.com/oneulddu/vitrine/commit/004150d5aeb7d9c1e5511bcb15959c1a26f736ae))
* 오프라인 감상용 가사 저장 추가 ([9b9ec1c](https://github.com/oneulddu/vitrine/commit/9b9ec1c936a87affad8c35b09876a445d3f796e5))
* 잠금화면 가사 번역 표시와 자동 번역 추가 ([81f573b](https://github.com/oneulddu/vitrine/commit/81f573ba1cab3bf09fba73da643f47fda9302704))
* 커버 안 정사각형 애니메이션과 검정·내 사진 플레이어 배경 추가 ([5983a34](https://github.com/oneulddu/vitrine/commit/5983a34974eee30318851eb9f738f0b92a598879))


### Fixes

* PiP 가사 건너뛰기 완료 시점과 간주 표시 수정 ([0a1117e](https://github.com/oneulddu/vitrine/commit/0a1117ed68529ce3e5b88c3d22f2d69f9207989f))
* PiP 시작 시 첫 프레임을 다시 시도 ([77baa0e](https://github.com/oneulddu/vitrine/commit/77baa0eaddd5c59a942444a45c5d7d18a7f1df86))
* 백그라운드 디스플레이 링크와 NetEase 응답 크래시, 세션·옵저버 누수 수정 ([d0be8f3](https://github.com/oneulddu/vitrine/commit/d0be8f3520d17895171aacf76278c41605d5afba))


### Performance

* 메인 스레드 plist 쓰기와 반복 설정 읽기, 정규식·규칙 재생성 줄이기 ([86f6ad1](https://github.com/oneulddu/vitrine/commit/86f6ad13af2555ae144be8764049a1ee062f9277))
* 일시정지 중 가사 화면 갱신 빈도 낮추기 ([5a53f18](https://github.com/oneulddu/vitrine/commit/5a53f18f5171c41fbcfd28ad06e41f770894c67c))

## [1.0.0-beta.16](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.15...v1.0.0-beta.16) (2026-10-17)


### Features

* AI 번역 서비스별 설정 페이지와 모델 목록 선택 추가 ([b8a09b0](https://github.com/oneulddu/vitrine/commit/b8a09b0bcfc79411c9a7b035f4a64622933a287c))
* Mod Settings 구성과 안내 문구 정리 ([ce963bb](https://github.com/oneulddu/vitrine/commit/ce963bb5837e027f77f468797e35cb3dbb811ca5))
* 가사 제공자 묻는 방식 선택과 동시 요청 추가 ([74772b5](https://github.com/oneulddu/vitrine/commit/74772b564e2cf9a310c506f0fc2b34a3f57fe2f2))

## [1.0.0-beta.15](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.14...v1.0.0-beta.15) (2026-10-16)


### Features

* AI DJ player in the redesign ([#36](https://github.com/oneulddu/vitrine/issues/36)) ([7c3067f](https://github.com/oneulddu/vitrine/commit/7c3067f65b8b11f56fcf4a0e12f3a70b8f0a9947))
* the landscape lyrics stay up for a song without lines, with its cover at the screen's height ([8797991](https://github.com/oneulddu/vitrine/commit/8797991c8a03af612cb693ccfbac3c3a8432a492))
* 가사 자동 번역과 번역 서비스 우선순위 추가 ([43e1459](https://github.com/oneulddu/vitrine/commit/43e145998d59569d5b1c545b7c784712c06ebb0b))
* 가사 출처·번역·싱크·수동 검색을 추가 ([4d03bbb](https://github.com/oneulddu/vitrine/commit/4d03bbb2985b8213c9f59e07667f532f3bf5b2db))
* 번역 진행 상태와 재시도 및 연결 확인 추가 ([e4cccb8](https://github.com/oneulddu/vitrine/commit/e4cccb80f392d52e20ffb7523070ab7a09b6698b))
* 오디오 프리셋 파일 공유와 무료 서체 다운로드를 추가 ([7637284](https://github.com/oneulddu/vitrine/commit/763728426d2d1bf97f38b7f6271dcbf0d131c432))
* 자동 번역과 가사 제어 사용성 개선 ([7f7a4bf](https://github.com/oneulddu/vitrine/commit/7f7a4bf9bfb18f5e5e2250aa730257e1f9b5ab43))
* 자동 번역과 가사 제어 사용성 개선 ([7f7a4bf](https://github.com/oneulddu/vitrine/commit/7f7a4bf9bfb18f5e5e2250aa730257e1f9b5ab43))
* 키 없이 쓰는 Bing 번역을 가사 번역에 추가 ([a682daa](https://github.com/oneulddu/vitrine/commit/a682daa3b0bee5c8c2a6f2f0f0552c4f0376902b))
* 플레이어 Fluid 배경에 GPU로 그리는 스무스 스타일을 추가 ([e530432](https://github.com/oneulddu/vitrine/commit/e530432ff50cf2d9d503ea47221b3f39a5c0825a))
* 후리가나, 곡 언어별 규칙, AI 발음·맥락 설명을 추가 ([152b672](https://github.com/oneulddu/vitrine/commit/152b672fa3aef6e3202a4c4231c903e73ef37003))


### Fixes

* 가사 소스와 제목 번역 및 AI 결과 갱신 오류 수정 ([e1ea293](https://github.com/oneulddu/vitrine/commit/e1ea29326129f612d86166432d08e13843928785))
* 감상 기록 내보내기 제한 오류를 현지화 ([6b75ecf](https://github.com/oneulddu/vitrine/commit/6b75ecf04ec00be7670611f3fdf09045daf89d77))
* 번역 서비스 전환과 곡별 번역 삭제를 지원 ([f97ddbc](https://github.com/oneulddu/vitrine/commit/f97ddbc30484f87659b5d0a871a11a8fada4e461))
* 테일스케일 HTTP 번역 서버 주소를 허용 ([0c76461](https://github.com/oneulddu/vitrine/commit/0c76461c06e4c7734cda991df001af60c37cdd5d))

## [1.0.0-beta.14](https://github.com/oneulddu/vitrine/compare/v1.0.0-beta.13...v1.0.0-beta.14) (2026-10-14)


### Features

* a headphone correction can follow its output ([9ca3200](https://github.com/oneulddu/vitrine/commit/9ca3200e55f4062d21251a36b8f02a44460e78cd))
* a held word's letters rise in a wave in the redesign's lyrics ([5294cb4](https://github.com/oneulddu/vitrine/commit/5294cb414f7d0ba71f6441d9bded79839eb27b53))
* a Reverb slider joins speed and pitch in the player's ⋯ menu ([5816a93](https://github.com/oneulddu/vitrine/commit/5816a9323acbb98beef72965c676d14bf7d4f1b1))
* a setting that waits on a switch stays grayed out under it, and a tap on it nudges the switch ([145f6fd](https://github.com/oneulddu/vitrine/commit/145f6fd3d6343e78fe5051d204d1a000c904b177))
* a swiped close of the redesigned player also finishes faster ([210dc7e](https://github.com/oneulddu/vitrine/commit/210dc7e7e6faf42ec2701a4dab7067e7453476d4))
* a tab you added lights up on the glass bar while its page is up, and a second tap goes back to it ([f9bf609](https://github.com/oneulddu/vitrine/commit/f9bf6098ca5688576cd10b992a22eb33448fd2ef))
* a tap around the redesigned player's progress bar seeks the way a drag does ([43182d6](https://github.com/oneulddu/vitrine/commit/43182d620f7b02a9f6c4538c6ac01b7ad4a487c0))
* a Visualizer background draws the song as calm hills behind the player ([0c08884](https://github.com/oneulddu/vitrine/commit/0c08884f98220eda6140ed8ba63194f28450092a))
* a What's new sheet on the first launch after an update, and again from the Mod page ([c21cbcc](https://github.com/oneulddu/vitrine/commit/c21cbcc6dd0cecfda462f7dad3c1590537fbde5e))
* Accent color offers a preset menu and a saved custom color ([d36d7c6](https://github.com/oneulddu/vitrine/commit/d36d7c63e37d74e25627129e26cc6858b71fbb97))
* Accent color offers Apple Music red under either look ([ab7796c](https://github.com/oneulddu/vitrine/commit/ab7796c7756f092276af20ec9d0dea1f53be4cb3))
* Add a tab opens a sheet with a name, link and icon picker ([8c8a08e](https://github.com/oneulddu/vitrine/commit/8c8a08e245f8ed6ac4baac3668f14416a04d5144))
* AirPods gestures get a Chime on activation switch and Apple's names ([3f9d5b5](https://github.com/oneulddu/vitrine/commit/3f9d5b55840ae2d64c83903ed5f97e22cca30a62))
* AirPods gestures learn your nod and shake to like or skip ([00f37f5](https://github.com/oneulddu/vitrine/commit/00f37f5c3c64424c4fd6db93f3c6fbd68505a8ef))
* AirPods gestures teach each selected action with a live head preview ([2158656](https://github.com/oneulddu/vitrine/commit/21586567e05fda99d2c169810c7552ac0737155b))
* Albums & artists has a switch for each section the redesign hides on album and artist pages ([1919208](https://github.com/oneulddu/vitrine/commit/191920801da080e606e9ed05617bd6642d817d50))
* Albums & artists offers cover, logo and download options ([5e3151b](https://github.com/oneulddu/vitrine/commit/5e3151bb9723c325842120a5b7c2b4d789373cf2))
* an album's track rows drop the artist line that repeats the album's ([7f6ed3d](https://github.com/oneulddu/vitrine/commit/7f6ed3de7ce20bd67221439f0c097e36e4e2492c))
* an untested option keeps Spotify's Apple Watch app in the build ([9becfa3](https://github.com/oneulddu/vitrine/commit/9becfa31f43dbaf1b14f6701a8ed7d7b11cf862a))
* Animated artwork blends into the field and switches from the more menu ([d44e3fd](https://github.com/oneulddu/vitrine/commit/d44e3fda83c44d151b5825c082eaa6be1dbdb835))
* animated artwork has an ordered list of sources, like the lyrics ([fa58ad4](https://github.com/oneulddu/vitrine/commit/fa58ad499f1fded810723feca095ceb90a03c729))
* animated player artwork follows playback and gives way to Spotify's video ([a2b6293](https://github.com/oneulddu/vitrine/commit/a2b62937d2946d920fcdbd71287a4d310d2005e9))
* Appearance is a page of its own ([a08a787](https://github.com/oneulddu/vitrine/commit/a08a787287b48c39c6cf877de2da1ed35154c7a1))
* Appearance lets you choose the app icon from a menu ([72dddcc](https://github.com/oneulddu/vitrine/commit/72dddccb64d322f7cf195128a938476505dc3d00))
* Apple Intelligence translates each batch knowing the lines before it ([eef2591](https://github.com/oneulddu/vitrine/commit/eef25912738fe2f47f1589686701816a5cc8f06c))
* Audio effects has presets and AutoEq headphone corrections ([f1cc608](https://github.com/oneulddu/vitrine/commit/f1cc608346f146f805aa2177f93d9d77954b219b))
* AutoMix blends songs with Spotify's own Automix and crossfade ([#41](https://github.com/oneulddu/vitrine/issues/41)) ([be40239](https://github.com/oneulddu/vitrine/commit/be40239e481477a81d3ff140470572ebc4ca088e))
* below iOS 26 the Lock screen page says that Full-screen artwork needs iOS 26 ([7984aef](https://github.com/oneulddu/vitrine/commit/7984aef472b3397c39843f96c5e65c6d133b0399))
* BiniLyrics finds the exact recording by its ISRC ([15a36f8](https://github.com/oneulddu/vitrine/commit/15a36f8ee1712fd253cde7a117af5bf891a958b9))
* Workshop, Visualizer and Listening stats gain local features and optimizations ([4c004f3](https://github.com/oneulddu/vitrine/commit/4c004f3cb28e8e171d0ea117b172676bee65034b))
* Connect finds speakers on the Wi-Fi without the multicast entitlement ([e6de8df](https://github.com/oneulddu/vitrine/commit/e6de8df1fc31fd92714b4257823fe8c059db201f))
* Control Center and lock screen controls run Like, Karaoke and the timer ([a6ae152](https://github.com/oneulddu/vitrine/commit/a6ae15204594d5899ed66300a9effa123de1d33b))
* Edit info changes a local file's title, artist, album and cover ([d9d6e0f](https://github.com/oneulddu/vitrine/commit/d9d6e0f3add0c216b180fa55d3533e6e52e24aa5))
* every lyrics source is on by default, in a set order ([8c727dd](https://github.com/oneulddu/vitrine/commit/8c727ddd62d8b24406ab53808d0106a032e80547))
* Fluid artwork gets Speed, Warp, Blur, Saturation and Brightness sliders ([4e00fd0](https://github.com/oneulddu/vitrine/commit/4e00fd025a5f4c4be889d5eb4ac7f9d253ca6eb3))
* Follow the cover paints the player's lit controls in the cover's color ([345b6ae](https://github.com/oneulddu/vitrine/commit/345b6aec078c5c7d7d020f15f0b38a3d109712c6))
* Font imports a custom font file from Files ([2472954](https://github.com/oneulddu/vitrine/commit/2472954dbf08aada1ab4a9c045c0790365cf973c))
* Font offers iOS families and imports a whole family from Files ([1ee10bf](https://github.com/oneulddu/vitrine/commit/1ee10bf5dd72a22eff92a844fb37940a9f01ce7e))
* Hide controls automatically leaves only the lyrics ([e145ea5](https://github.com/oneulddu/vitrine/commit/e145ea5e8ba12aea2f8186d262b962c185dfa5b7))
* holding either side of the cover plays faster until your finger lifts ([9e62178](https://github.com/oneulddu/vitrine/commit/9e62178d71f20b2e2df3467f05033155e8b97663))
* import LRC files for local and Spotify tracks under either look ([82cd8d1](https://github.com/oneulddu/vitrine/commit/82cd8d1e26899ed485b87a5ba8304c7dda622a15))
* Import reads settings exported by the earlier tweak under their own names ([d76eec6](https://github.com/oneulddu/vitrine/commit/d76eec66491e1970563faee8bd3a6521048afff6))
* iOS Music Haptics keeps playing in the background and on the lock screen ([7991028](https://github.com/oneulddu/vitrine/commit/79910289e0c4c0f14500ab091cc108807360b00c))
* K-pop with a verse in Korean gets the translate menu, and any song can ([a74efe4](https://github.com/oneulddu/vitrine/commit/a74efe48e2d09094ccd5b4d85b361da2203fcedb))
* Karaoke can ignore memory warnings ([e471bac](https://github.com/oneulddu/vitrine/commit/e471bac2ac6ab41ec44125eefda0d50599daf196))
* Karaoke can use a light voice model for older iPhones ([a663fcf](https://github.com/oneulddu/vitrine/commit/a663fcf8389677abc4e4a5c32361f498ed2071f8))
* Karaoke prepares the Neural Engine in the background after an update ([e6d9dc4](https://github.com/oneulddu/vitrine/commit/e6d9dc410aa0c8b7e69ede09ef03e4bc9bf427a8))
* Karaoke runs on any iPhone with iOS 18 that has enough free memory when the model loads ([37abd95](https://github.com/oneulddu/vitrine/commit/37abd95adfff6c720a1c3fab7ffc5313565abf05))
* Karaoke turns a song's vocals down from the lyrics or its own page ([f2b936d](https://github.com/oneulddu/vitrine/commit/f2b936d529865ad9574cfa79823f0d82d7bb8a04))
* Karaoke uses one voice model on the Neural Engine and CPU ([b8a50bb](https://github.com/oneulddu/vitrine/commit/b8a50bb8e3d80e8b177fb91832c82dc84ed1ed6a))
* Karaoke's settings can hide the mic on the lyrics ([b424aa6](https://github.com/oneulddu/vitrine/commit/b424aa642de5470da030638358fa4929ce953f5c))
* Karaoke's status says if it runs on the Neural Engine or the CPU ([c265e82](https://github.com/oneulddu/vitrine/commit/c265e82d25e82eff801faf60d3699f5c2dc29d05))
* links you copy or share lose Spotify's tracking ([300c260](https://github.com/oneulddu/vitrine/commit/300c260986794c14e5d2feb0e5623a1f67e17a04))
* Listening stats shows your top tracks, artists and albums over time ([2db666e](https://github.com/oneulddu/vitrine/commit/2db666e274c65248229aaf89047ad38202bb3dcb))
* Live Activity has a small layout on Apple Watch and CarPlay from iOS 18 ([b302e22](https://github.com/oneulddu/vitrine/commit/b302e22f21036c4b45ad5af8cd495c2a882f535e))
* local files get lyrics in the redesigned player ([6ef6b05](https://github.com/oneulddu/vitrine/commit/6ef6b054f64cd1171ef8850a93a9ad1a5efdb70d))
* Lossless files plays your own FLACs in place of Spotify's stream ([6db05b2](https://github.com/oneulddu/vitrine/commit/6db05b212213137344f88f4ea5dc243fd941d73d))
* Lyrics for every track is on by default ([f4fe287](https://github.com/oneulddu/vitrine/commit/f4fe287559a868b4d004eb5042e2054a57a1b4dd))
* lyrics take Musixmatch's community translations, whichever source the lines came from ([88e885b](https://github.com/oneulddu/vitrine/commit/88e885bd1b20cb2e8309d73e1438e962e2954b34))
* Lyrics Timing delays lines for Bluetooth headphones ([c8f92cb](https://github.com/oneulddu/vitrine/commit/c8f92cb5004b2a00e1002a6002a2c19e70b20e8f))
* lyrics translate into any language with your own Gemini key ([3655791](https://github.com/oneulddu/vitrine/commit/3655791803e0a02c4dbcee15a5d3ec5e397ebf28))
* lyrics translate on the iPhone, with Apple's Translate or Apple Intelligence ([86065ee](https://github.com/oneulddu/vitrine/commit/86065ee4c13981178f67149c6c5a8ce598057c1f))
* Mod Settings groups its rows by purpose with Redesigned UI first ([4bc6e4b](https://github.com/oneulddu/vitrine/commit/4bc6e4b6b3e590b0f7f13287b21c371b5160910a))
* Mod Settings lays its pages out in cards like system Settings ([bd6e585](https://github.com/oneulddu/vitrine/commit/bd6e585abc937896e6e6bcf680d6f90ec141bca6))
* Mod Settings says until when the install is signed ([8ca06b9](https://github.com/oneulddu/vitrine/commit/8ca06b958d34471b1916bffcc6d5d68c20fe445a))
* Mod Settings warns about another tweak or an incompatible Spotify version ([bf22f0f](https://github.com/oneulddu/vitrine/commit/bf22f0f3a360ec642c58fbd3b37caa0fc3a3b597))
* Mod Settings' main page has new groups and icons ([31db7ae](https://github.com/oneulddu/vitrine/commit/31db7aedc342899697ae8946d5ce5550831aaf9c))
* Mod Settings와 설정 화면에 한국어 현지화를 추가 ([24a6c06](https://github.com/oneulddu/vitrine/commit/24a6c06c016396fa4527eac76fa3a019277f97cb))
* Music Haptics and In the Background are separate switches with setup guidance ([a32da48](https://github.com/oneulddu/vitrine/commit/a32da48826a13d21e60bd9b0eef801a6be3a198e))
* Music Haptics plays generated taps and iOS's exact recording ([abcbaed](https://github.com/oneulddu/vitrine/commit/abcbaed93889910cab4ed8a9f388843118c49645))
* one font applies throughout the app under either look ([b006850](https://github.com/oneulddu/vitrine/commit/b006850848d4532bfddffc97b3c21cc9282763ac))
* Pitch follows speed plays a song faster and higher together ([5c6d4c9](https://github.com/oneulddu/vitrine/commit/5c6d4c9246a5cf439234d58e55673fd036c5ce36))
* Plain checkmark shows a saved song's tick without its circle ([873a4e4](https://github.com/oneulddu/vitrine/commit/873a4e4fdbb883a7cd9a784cb5c42025ec8c5b8b))
* QQ Music and KuGou provide lyrics for Chinese and other Asian songs ([5cee1d6](https://github.com/oneulddu/vitrine/commit/5cee1d6f7ef9ff6b77269e34f973c1ad5ea1dc17))
* Romanized lyrics shows lines in other alphabets again in Latin letters ([079dccf](https://github.com/oneulddu/vitrine/commit/079dccf56f5a07e227572bec0b0d54d99dffa7f4))
* save on someone else's playlist turns into download once it is saved ([aef453e](https://github.com/oneulddu/vitrine/commit/aef453e8424b68ad7d43421d465d74c60c07c98c))
* Share diagnostics, and the ad counts say what each hook checked ([bad3c46](https://github.com/oneulddu/vitrine/commit/bad3c4610a37145b32a37c8e4774e93c4b2261b5))
* Siri, Shortcuts and the Action button run Like, Karaoke and playback ([3cfbd33](https://github.com/oneulddu/vitrine/commit/3cfbd33de37fddd05f0814e386214cdce0e720c6))
* Spatial voice has Distance, Room, Back in front and Instruments width ([f2330a0](https://github.com/oneulddu/vitrine/commit/f2330a0a2d2b549e104c1c0444f89881ffec6cdd))
* Spatial voice keeps the singer in front as your head turns ([0ba2d5d](https://github.com/oneulddu/vitrine/commit/0ba2d5d3ea5fa6177840ab01e3332582b9ae074b))
* Spicy Lyrics returns timed lines and translations with your own key ([6bd497d](https://github.com/oneulddu/vitrine/commit/6bd497dfa5b6a62e408a0568d6f80e78ccdc1807))
* Spicy Lyrics supports publishable keys, pronunciations and linked credits ([67f7431](https://github.com/oneulddu/vitrine/commit/67f74313c165009aa089bf2c4e990c61a189d3cd))
* Split tabs sets chosen tabs apart at the right end of the bar ([06d5f8b](https://github.com/oneulddu/vitrine/commit/06d5f8b9402f41fbdc84190834d832095b6f7d07))
* Spotify 9.1.88 is supported, and 9.1.90 likely works ([f1fb6f7](https://github.com/oneulddu/vitrine/commit/f1fb6f7798d920135f4a5456cd1e2e023c6fb7c0))
* Spotify 9.1.88 likely works, and its glass switch is pinned to the default ([f2fb18c](https://github.com/oneulddu/vitrine/commit/f2fb18ccf21d22b51e3cb042a4d31d6bc8e066c1))
* Spotify 9.1.90 is supported ([9c73973](https://github.com/oneulddu/vitrine/commit/9c7397316b1b9e98518fb03b2b4cec37170681bc))
* Spotify's own sleep timer follows the fade-out choice ([f28d381](https://github.com/oneulddu/vitrine/commit/f28d3817c9826c9718364a0508b39be0f4e9b48d))
* Spotify's sound can be turned down by a gain of the mod's own ([c53ee7c](https://github.com/oneulddu/vitrine/commit/c53ee7c50f754d3268ca79000992755c81a53aa2))
* Switch to video can be hidden from the player, under either look ([3b39089](https://github.com/oneulddu/vitrine/commit/3b390896e602e276bcb3be9eb2cff55b2a98733d))
* the ad, upsell and Premium switches return with their license credit ([d8553be](https://github.com/oneulddu/vitrine/commit/d8553beaccc7f9b2f58689053b75d33ef8533956))
* the glass welcome tour offers the redesign below iOS 26 with a warning ([21d433d](https://github.com/oneulddu/vitrine/commit/21d433d5f200dbc869ed790cfa8f3437d63f23bb))
* the Karaoke page shows the song, its state and live vocal levels ([3010e92](https://github.com/oneulddu/vitrine/commit/3010e922b7f9e257a02b233b0bd684ede333fd20))
* the links in a Genius line meaning can be tapped ([#31](https://github.com/oneulddu/vitrine/issues/31)) ([39704a2](https://github.com/oneulddu/vitrine/commit/39704a20228752b6583e66552f3c68b659b7d196))
* the Live Activity carries the cover's color, progress and translated lyrics ([c60198e](https://github.com/oneulddu/vitrine/commit/c60198ec755a9bc65fcec7644ef191ff14632f87))
* the Live Activity page shows a preview of the card and has more options ([71c4ac6](https://github.com/oneulddu/vitrine/commit/71c4ac6798dc4cb3aed9b701239bc14a35444b5c))
* the Live Activity shows the cover, and its lyrics get a Translations switch and a Text size of their own ([cee7b96](https://github.com/oneulddu/vitrine/commit/cee7b963d9853b9fbec433019cff271bf0f327b8))
* the lock screen accepts Canvas in its own shape and from later reports ([95ba579](https://github.com/oneulddu/vitrine/commit/95ba579f5a81519836279a134813ac8812f55609))
* the lock screen animates every song even without moving artwork ([90ec0dc](https://github.com/oneulddu/vitrine/commit/90ec0dcc6c99347a555a93cd2c1867d4b9852931))
* the lock screen can show the lyrics over the moving artwork ([1aef54b](https://github.com/oneulddu/vitrine/commit/1aef54bf72e9c11aef477365bb780bbbd840a63d))
* the lock screen lyrics switch is on the Lock screen page too ([7f4a8cf](https://github.com/oneulddu/vitrine/commit/7f4a8cf089c653450b1a711282415f3ee350bc39))
* the lock screen plays Canvas or an animated album cover ([ffe92a9](https://github.com/oneulddu/vitrine/commit/ffe92a948f8ee8a05d93cf00c068477a21c714d6))
* the lock screen shows each lyrics line as still or animated artwork ([cd5b5d9](https://github.com/oneulddu/vitrine/commit/cd5b5d9bd311a2e5e448158c91c96882af23e2ee))
* the lock screen's star switches between moving artwork and lyrics ([720017e](https://github.com/oneulddu/vitrine/commit/720017e5439e97898086945b2244e26f7e042dc6)), closes [#33](https://github.com/oneulddu/vitrine/issues/33)
* the lyric meanings sheet is a card that can be pulled down in landscape lyrics ([1ac0eaf](https://github.com/oneulddu/vitrine/commit/1ac0eaf5fd9dc7afb6c6924d53bdbd244fb4c95e))
* the lyrics credit comes after the last line ([f4e0a1c](https://github.com/oneulddu/vitrine/commit/f4e0a1c9bcc9cf45fa4ea6c827c9b443adc1ec71))
* the Lyrics page previews its styles and opens their sliders in glass ([17e27c3](https://github.com/oneulddu/vitrine/commit/17e27c3ae6dfd317d6e3cc10f7b671bb5368eeb3))
* the mini player shows the title over the artists, as the Music app does ([1457e19](https://github.com/oneulddu/vitrine/commit/1457e19a6250fbf05f3b8a936a0c72be107b0413))
* the Now playing page has the Low Data Mode switch for animated artwork ([678e730](https://github.com/oneulddu/vitrine/commit/678e730e047186cef9ed512d01382944269a0285))
* the owner's and the artist's picture sit beside their names on playlist and album pages ([91a314a](https://github.com/oneulddu/vitrine/commit/91a314a67af40f73c3ea05acc33626ea58dc5310))
* the pages fade to half black under the redesign's tab bar and now playing bar ([0eb5bf1](https://github.com/oneulddu/vitrine/commit/0eb5bf14ebdaeab1a61ab392f6d4c6ce8016866d))
* the Player page previews backgrounds and changes them in one tap ([5fd267c](https://github.com/oneulddu/vitrine/commit/5fd267cd30313cc9c51d65844ed91e83d1c06e3f))
* the Player preview remembers the last song while nothing plays ([044d513](https://github.com/oneulddu/vitrine/commit/044d51369c11a2e5c0268276d958b2d34cbe9732))
* the player's and pinned pages' more button opens the system menu ([8464e29](https://github.com/oneulddu/vitrine/commit/8464e29634b39e3f9e945c89954c7611fcd713fb))
* the player's header buttons wear glass circles that press under a finger ([d5c3067](https://github.com/oneulddu/vitrine/commit/d5c30674768ec35ddcf30267462755eaf59a34cc))
* the player's lyrics turn with the phone onto a landscape screen ([e1c821a](https://github.com/oneulddu/vitrine/commit/e1c821a11e52ddf4c1053cf985251fdbd7fdaaae))
* the redesign's Albums & artists page splits into Albums and Artists ([b46ac4c](https://github.com/oneulddu/vitrine/commit/b46ac4c4a113829b6c32ba92f6b3e1201777ce2c))
* the redesign's Artists page hides Artist pick, Release countdown and About ([0a5e765](https://github.com/oneulddu/vitrine/commit/0a5e765e7fcf884654bc48cfa713ab1ec30f2edc))
* the redesign's mini player can hide its like button ([0c472c4](https://github.com/oneulddu/vitrine/commit/0c472c4558e72cdaa44f2d0b3b2b9b9ab079ef36))
* the redesigned album page plays animated covers ([1bb2e71](https://github.com/oneulddu/vitrine/commit/1bb2e7132ea1eaa33861fe70d9eacdc2f71c7c06))
* the redesigned artist page shows logos from Apple Music ([2e1e252](https://github.com/oneulddu/vitrine/commit/2e1e25242ba46aaa734546ebc213e31002a107b7))
* the redesigned Home gets large cards, tinted shortcuts and its own settings page ([f9f672a](https://github.com/oneulddu/vitrine/commit/f9f672a08729921cdb8948bf2258663c5e3ffb5e))
* the redesigned player also opens for Spotify Free accounts ([01eeba1](https://github.com/oneulddu/vitrine/commit/01eeba1c803c9759647c070fb79749c6ed3333f6))
* the redesigned player collapses into the now playing bar faster ([7a51053](https://github.com/oneulddu/vitrine/commit/7a51053c3edb888cde26fa495edc127ff480b547))
* the redesigned player has a volume slider under its controls ([16bb8aa](https://github.com/oneulddu/vitrine/commit/16bb8aac682d8bed8b8c980c3ce5bbe37bcf2b51))
* the redesigned player offers Fluid and Animated backgrounds ([882765d](https://github.com/oneulddu/vitrine/commit/882765da6bacb77ebc827fb5482321310bc715f0))
* the redesigned player shows the lyrics preview as Spotify's lyrics setting has it ([40c9146](https://github.com/oneulddu/vitrine/commit/40c914663fe32260e386ee335502815bec053e3c))
* the redesigned player's lyrics fill the screen while left alone ([60335bb](https://github.com/oneulddu/vitrine/commit/60335bb9244c58024425d3c036f912b8fa521e13))
* the redesigned playlist, album and artist pages come in whole ([8667f4d](https://github.com/oneulddu/vitrine/commit/8667f4ddc130fd3c5516c92af1cc7a217569823e))
* the sleep timer fades out by your choice and can stop at album end ([32f0f13](https://github.com/oneulddu/vitrine/commit/32f0f13798c738a948bed5a38fa9849554ee0357))
* the sung word glows in the redesign's lyrics, more the longer it is held ([bd38aa8](https://github.com/oneulddu/vitrine/commit/bd38aa8be5094cc0c3a920811e56c24ef7bf98ea))
* the tab bar and now playing card minimize together and return at a tap ([521fa9e](https://github.com/oneulddu/vitrine/commit/521fa9ed72db904ea605222facc44bfb3abb72f4))
* the Tab bar page previews the bar and edits your added tabs ([59b045d](https://github.com/oneulddu/vitrine/commit/59b045d014c826e7f1ac393550546ffc0511cb9e))
* the tour ends with an Easy to miss card ([739d14f](https://github.com/oneulddu/vitrine/commit/739d14f21e0945dbac5fd8f10f2d083c524183cb))
* the tour offers one No ads switch ([02aaada](https://github.com/oneulddu/vitrine/commit/02aaadab9a804c007219baa2a8c88ddc79fbb56a))
* the Visualizer glows in the cover's colors with the kick at its centre ([4c28e09](https://github.com/oneulddu/vitrine/commit/4c28e0978ec94dff97ef1ce87e72e6bbdb1e3fc1))
* Top picks draws Home's first shelf large ([f5ddc29](https://github.com/oneulddu/vitrine/commit/f5ddc29d042c5dda865a4cd84fb037adf814a0a4))
* translations are saved, and Apple Intelligence shows each batch as it comes ([d59b64e](https://github.com/oneulddu/vitrine/commit/d59b64edd0b84a35dafe539472a8c31c899ff300))
* Updates offers Vitrine releases and lets release builds include betas ([b9b1f5f](https://github.com/oneulddu/vitrine/commit/b9b1f5fe3ccadbdcbb8405adeec9e40245ddbea8))
* Vibrations previews each tap on rings that ripple ([32e5e25](https://github.com/oneulddu/vitrine/commit/32e5e25e2e10134132d85bb398a7919391fe5ef3))
* Vitrine has its own app icon ([5d86e6e](https://github.com/oneulddu/vitrine/commit/5d86e6e82a61b6aa8ff83178d483277efd105c02))
* Vitrine offers to delete what the earlier tweak left in Spotify's storage ([c9e0d21](https://github.com/oneulddu/vitrine/commit/c9e0d2113d0f3d880f7b21ec667d3b3fc5bf2bc3))
* Vitrine says when the redesign runs without the IPA's app changes ([bbb9931](https://github.com/oneulddu/vitrine/commit/bbb9931b0d75f4613ec561594d45ae7b7727dd19))


### Fixes

* a local file's own cover replaces the placeholder in the player ([3d55b1b](https://github.com/oneulddu/vitrine/commit/3d55b1b89bae9c2d3d585466d3e64d59dbfcd745))
* a long settings value no longer runs off the left of the screen ([c3b0975](https://github.com/oneulddu/vitrine/commit/c3b097558c561237647ce5f3f33c965a17a71b85))
* a paused cover keeps its size while the redesigned player opens and closes ([c44cb24](https://github.com/oneulddu/vitrine/commit/c44cb24de9ab944245fcf78807b2683fa27c5d7d))
* a redesigned playlist, album or artist page takes the cover's main color ([e0f721e](https://github.com/oneulddu/vitrine/commit/e0f721eaf57c46c45e4960bdb0d6aa4a670e8e43))
* a scrub of the native player's progress bar no longer closes the player ([ec835d3](https://github.com/oneulddu/vitrine/commit/ec835d3ff7a82c6eb725c5ba4d51219f50ff8298))
* a scrub of the redesigned player's progress bar no longer closes the player ([821541b](https://github.com/oneulddu/vitrine/commit/821541b4fec7193cf1d167f3ac93647a55819c6c))
* a settings section whose rows all hide takes its heading and note with it ([1239d0a](https://github.com/oneulddu/vitrine/commit/1239d0ab3fdadec072dc2b390151fd7541665587))
* a stuck Live Activity update no longer freezes the card ([1215958](https://github.com/oneulddu/vitrine/commit/12159583b3098b2dabf3a7ec84d9ab35d4599da2))
* a tapped lyrics line glides into place at once, and lines scrolled by hand keep their room ([d66f514](https://github.com/oneulddu/vitrine/commit/d66f514e943bc41923c5f828da6dcc8da2e61969))
* a wider chosen font no longer breaks words mid-line ([0a395e6](https://github.com/oneulddu/vitrine/commit/0a395e6276b60f7002add1ed7af3f9620b6ccbea)), closes [#14](https://github.com/oneulddu/vitrine/issues/14)
* Add to Liked Songs in the ⋯ menu shows a heart, not a white square ([74ca9ec](https://github.com/oneulddu/vitrine/commit/74ca9ec1bc7469cacb1995b888ac7c744bd9cda5))
* AirPods gestures stop listening on Cancel and hide Forget until learned ([083bbaa](https://github.com/oneulddu/vitrine/commit/083bbaa0b5f3c439bab2cd00ccbeef9c96e59e34))
* album cards and the playlist recommendations heading sit on the field ([6010e39](https://github.com/oneulddu/vitrine/commit/6010e3910c635524bcec8b09945bca9ef2b3c12b))
* album pages show the whole cover, not one cut at the sides ([64a0e00](https://github.com/oneulddu/vitrine/commit/64a0e0086da385f6a279ffda0d23913c9990e146))
* an album's animated cover starts at once on a second visit, even after a relaunch ([5b066fd](https://github.com/oneulddu/vitrine/commit/5b066fd614a616af67b58f26b5486a55d62eb584))
* an Apple Intelligence translation keeps its finished batches ([59fea3d](https://github.com/oneulddu/vitrine/commit/59fea3d1c504f38d16c154920846b08d822911f1))
* an artist logo fades across from its name ([f40c245](https://github.com/oneulddu/vitrine/commit/f40c24504d7f10a68756766a0054092d2db4a082))
* an artist page's pinned title bar shows the page's color, not a black band ([#28](https://github.com/oneulddu/vitrine/issues/28)) ([cc44038](https://github.com/oneulddu/vitrine/commit/cc440384feaa26d2cff98b1f06f9e237551fc32b))
* an artist's About photo shows whole, and the liked heart has no black disc ([f2f09f2](https://github.com/oneulddu/vitrine/commit/f2f09f2d00bc72d2fb6aabd96ce49b590a3bd2e2))
* an artist's meaning bubble stays on screen beside a second singer's line ([4123378](https://github.com/oneulddu/vitrine/commit/41233783d51f30275a94ccf156b10aadb0418798))
* an IPA build makes the flag table again when the Spotify version changes ([cdbbea9](https://github.com/oneulddu/vitrine/commit/cdbbea99748c43e55980b09d061ae1086dab853a))
* Animated artwork crosses over with the cover and holds Fluid still ([ba2c8b0](https://github.com/oneulddu/vitrine/commit/ba2c8b037af9842cf7191524d221a0b8d37c70fb))
* Apple Intelligence translates whole songs, each line in its place ([b66ce15](https://github.com/oneulddu/vitrine/commit/b66ce15f2be0b4c73c42441e863fb129237bb8af))
* Apple Intelligence translations finish, and Translate on iPhone tries twice ([2685a35](https://github.com/oneulddu/vitrine/commit/2685a35c062b3b4f686538da9130e9d0b02b4066))
* Apple Music lookups back off and match albums without edition suffixes ([6c9ac32](https://github.com/oneulddu/vitrine/commit/6c9ac32b13a0e9d67fc4981d62dc11c719ad5e81))
* Apple Music's tall animated covers fill the redesigned player ([#40](https://github.com/oneulddu/vitrine/issues/40)) ([b34944f](https://github.com/oneulddu/vitrine/commit/b34944fe33ef74e9b65f1b2b4f6e3daffef52c14))
* background Music Haptics finds songs outside the US catalog and cannot hang Spotify at launch ([f70d37e](https://github.com/oneulddu/vitrine/commit/f70d37ed864708f7c02e9a251b8f2caf4fe0bb2a))
* BiniLyrics lyrics keep Apple's translations and pronunciations ([408cbac](https://github.com/oneulddu/vitrine/commit/408cbac10b00e792e1719421606c61c09de6512d))
* changing the speed no longer makes the scrubber and lyrics jump ([2bcd974](https://github.com/oneulddu/vitrine/commit/2bcd974bd70281248acce886aed9c8fa13fc3c4d))
* deleting saved translations and Translate any song act at once ([a276e5d](https://github.com/oneulddu/vitrine/commit/a276e5d13b7b07c6fa813e0fe205d07dc6ba44be))
* each of Spotify's output units keeps its own mixer, clock and format ([8ce79fa](https://github.com/oneulddu/vitrine/commit/8ce79faa275db946861e9650e56d777ed39f3e50))
* flag overrides do less work on the main thread at launch ([eca0e47](https://github.com/oneulddu/vitrine/commit/eca0e476c7a3450f891d5862737ff86213b2faaa))
* Gemini fills partial translations and explains failures ([353785f](https://github.com/oneulddu/vitrine/commit/353785fbb52005a9fcdfae209ee1cd2848b1d7e9))
* Hide ads blocks the ad requests that Spotify's core sends ([34681b5](https://github.com/oneulddu/vitrine/commit/34681b548434cc312b4c1ac9b773ef38b277c69d))
* Hide ads drops the ad card under the native player ([036283a](https://github.com/oneulddu/vitrine/commit/036283a6f65078866c89454f3d65fd72ff84ece1)), closes [#10](https://github.com/oneulddu/vitrine/issues/10)
* Hide ads no longer blocks player routes whose names contain "ad" ([524d845](https://github.com/oneulddu/vitrine/commit/524d8454f0e6f70943716da6f1a50c1f496ad59f))
* Hide ads sets more of Spotify's ad flags ([85a24d0](https://github.com/oneulddu/vitrine/commit/85a24d0f9d1f86087a885cd2dc4b0dbde2e3ca5d))
* Home's large title scrolls away instead of covering the feed ([14861fd](https://github.com/oneulddu/vitrine/commit/14861fded58592d979bb72a5348a123cfb4dae48))
* Home's large top shelf no longer scrolls inside its own cell ([008e0ff](https://github.com/oneulddu/vitrine/commit/008e0ffd35f9cb5dc4ae2b78e56f606f202c90a6))
* immersive lyrics restore controls promptly and wait for slow sources ([e96b763](https://github.com/oneulddu/vitrine/commit/e96b76324923430fe22b90bc285b812cfa9a12ac))
* immersive lyrics wait for sheets and keep their clock and Karaoke mic ([eaa205f](https://github.com/oneulddu/vitrine/commit/eaa205f689f5ed25ef43e74337c542f9699c8d5d))
* Karaoke no longer bakes silence into the song when Spotify is slow to load it ([b151823](https://github.com/oneulddu/vitrine/commit/b1518231105f2cb0454091012fb8006ab2609bd4))
* Karaoke stays in step through seeks, crossfade, the end of the queue, calls and headphones ([9beeb05](https://github.com/oneulddu/vitrine/commit/9beeb054968bd1b71800eddd3554b36943d5a214))
* Live Activity buttons and AirPods route changes cannot hang Spotify at launch ([abe8256](https://github.com/oneulddu/vitrine/commit/abe82564591d9faf887b061ce1e745c95e01cf9d))
* lock screen Lyrics applies without a restart and keeps up with the lines ([ec75e5e](https://github.com/oneulddu/vitrine/commit/ec75e5e155480f2c3a0efac61835edcfc9a49987))
* lock screen lyrics keep moving while the screen is off ([2888e4e](https://github.com/oneulddu/vitrine/commit/2888e4e23a99584d0e3a590e72b7a8585e0bd1cf))
* long Thai lyrics lines wrap between their words ([2898c0f](https://github.com/oneulddu/vitrine/commit/2898c0f4a941189f6186f5ded34b6a2ee0cf4602))
* Lossless puts the streaming quality back only once Spotify has loaded its settings ([e4cc34b](https://github.com/oneulddu/vitrine/commit/e4cc34b6e284f6e464c9281b88e6606d03a29144))
* lyrics and the scrubber stay with the sound at other speeds ([1240ba1](https://github.com/oneulddu/vitrine/commit/1240ba1f5908e9afcdd3adb9c6833dadd758f5fc))
* lyrics fade out above the credit and the mic instead of running under them ([701b4a1](https://github.com/oneulddu/vitrine/commit/701b4a1049add726c7d03419801ab6622617ffb8))
* lyrics follow track changes while Spotify is in the background ([d859e5a](https://github.com/oneulddu/vitrine/commit/d859e5a2a3fba99d2825e44c38b41a21bbf9a804))
* Lyrics groups translation and line meanings apart from Display ([40e137a](https://github.com/oneulddu/vitrine/commit/40e137a0b9036aa12ad35180292060d8af29a363))
* lyrics opened again after a scroll show the line being sung ([72de07e](https://github.com/oneulddu/vitrine/commit/72de07ee76a0fe96a3802563be601127ab5df6eb))
* lyrics over moving artwork falls back to the right look ([1533974](https://github.com/oneulddu/vitrine/commit/15339746952406e10121b032f9c8d64bf80c3064))
* lyrics read as whole lines and their source stays legible ([da11176](https://github.com/oneulddu/vitrine/commit/da1117635490f12ec80217fc6f2cb32274e34186))
* Mix's transition cards stay under the lyrics, and the lyrics button wakes up on return ([3c9fe4e](https://github.com/oneulddu/vitrine/commit/3c9fe4ee89d04c6400f57ebc130d32f08f923b1e))
* Music Haptics plays again when iOS does not play the song in the background ([72b7f78](https://github.com/oneulddu/vitrine/commit/72b7f789e2da92fc7f81c7aa2456a9f5eef9ced9))
* Music Haptics says where it is paused ([3c62384](https://github.com/oneulddu/vitrine/commit/3c623848a5213045bff3da416d086f26d7bca9df))
* player artwork retries failed clips, respects motion settings and stays readable ([8694230](https://github.com/oneulddu/vitrine/commit/869423035933bc4625abf56aef212420c574b21b))
* Popular's last track fades out under See more and no longer shows through it ([5f0b03c](https://github.com/oneulddu/vitrine/commit/5f0b03c75a00d3b5006fff73104776f7f36c1607))
* releases no longer attach a .deb that misses the redesign's app changes ([effe661](https://github.com/oneulddu/vitrine/commit/effe661f4ff6e5e179d43e7ce992719f81945831))
* settings text grows with Dynamic Type and accent controls keep their contrast ([4ec81a0](https://github.com/oneulddu/vitrine/commit/4ec81a0069a8c23d38ea7a41fc373418c60fdd2d))
* settings use compact Spotify text with tiles and values only where needed ([76164b5](https://github.com/oneulddu/vitrine/commit/76164b570d4d4b8cadb62ca3b0e8ba5cf3141d7a))
* Show source says that Spicy Lyrics is always credited ([836a378](https://github.com/oneulddu/vitrine/commit/836a378b5f2afb51d245d041b8d0076d05116aca))
* shuffle and repeat work in radio and autoplay with Spoof Premium on ([49e4622](https://github.com/oneulddu/vitrine/commit/49e462268c755ef1f287fce73244241c6f02f4f7))
* speed and pitch does not pull Spotify's mixer twice after a failed render ([f0df3a8](https://github.com/oneulddu/vitrine/commit/f0df3a811f1d1f3f461665f1099cf65cdb488826))
* Speed and pitch makes its unit again when the output's format changes while it runs ([0d46ab7](https://github.com/oneulddu/vitrine/commit/0d46ab75ee8029bc834c41a8f76fe5af7bd5c8af))
* Speed and pitch stays out of the sleep timer and other sheets the player opens ([dde2ff5](https://github.com/oneulddu/vitrine/commit/dde2ff513544de81c3bc6530e53ca76e3dc87001))
* Speed, Pitch & Reverb opens sliders from the player's ⋯ again ([9ca0541](https://github.com/oneulddu/vitrine/commit/9ca0541e7252fd2470b2ed1b76070fa9b20d8207))
* Spoof Premium turns off the player core's ad-state fetching ([0603f40](https://github.com/oneulddu/vitrine/commit/0603f40c263b7a0704efe4e6425aaef64d480af6))
* Spotify 9.1.90's own glass tab bar stays off in both looks ([72b5acf](https://github.com/oneulddu/vitrine/commit/72b5acf3875c9bb1b1942d4550229879a65e4be8))
* Spotify no longer freezes after launch when EeveeSpotify is injected with its own lyrics on ([a07186b](https://github.com/oneulddu/vitrine/commit/a07186be91d23727caf8e310bd74542178f94838))
* Spotify no longer hangs at launch on a settings write ([8dbfb07](https://github.com/oneulddu/vitrine/commit/8dbfb07425cb9e2820924cde523b470e2f22a8e9))
* synced lyrics whose lines go back in time are read in time order ([ffd703e](https://github.com/oneulddu/vitrine/commit/ffd703ebc360bfb4b428b7d76cabcd7a1ffc4c97))
* tabs you add to the tab bar open their page again on Spotify 9.1.88 and later ([7421865](https://github.com/oneulddu/vitrine/commit/7421865deb7e507e59bd5648d5e4bc190d14ddc6))
* the album header no longer jumps when Play turns to Pause ([#25](https://github.com/oneulddu/vitrine/issues/25)) ([53e9922](https://github.com/oneulddu/vitrine/commit/53e9922ffccd218fea8e0540bfe1e27b7cf51088))
* the app changes warning names what the install lacks, and its settings say so too ([84ad4be](https://github.com/oneulddu/vitrine/commit/84ad4be502fc0f899b5cd61e4324025470118c51))
* the chosen font reaches all of Spotify's text, not just titles ([e9a9181](https://github.com/oneulddu/vitrine/commit/e9a918119463f058e62e6d23b0ee7a74a3ae8530)), closes [#14](https://github.com/oneulddu/vitrine/issues/14)
* the Connect relay asks the network a quarter as often and stops logging every answer ([6afe5ca](https://github.com/oneulddu/vitrine/commit/6afe5ca5c3b0bfbb830aefcb83d79acb3c82c004))
* the cover no longer covers the animated artwork after a relaunch ([52d602b](https://github.com/oneulddu/vitrine/commit/52d602b10a750b9172e53a9fdf0dc6d1580440dc)), closes [#19](https://github.com/oneulddu/vitrine/issues/19)
* the Gemini key prompt explains sharing and the meanings sheet uses glass ([aa056fd](https://github.com/oneulddu/vitrine/commit/aa056fdc1445f00c6e209c741640bf40b4127904))
* the large Home cards' covers reach the card's edges, square at the footer ([d74d05e](https://github.com/oneulddu/vitrine/commit/d74d05e49ed9a3cfb729698e22963aea9cf0bdb1))
* the light voice model loads with less free memory, and a model switch or removal leaves nothing behind ([a193d67](https://github.com/oneulddu/vitrine/commit/a193d6720f3ba9f310a1e9543b64248fdf58b140))
* the Live Activity asks ActivityKit only when it has something to send ([e79dd12](https://github.com/oneulddu/vitrine/commit/e79dd1249f1743969cea961a1d9af3a5dbfff249))
* the Live Activity ends when Spotify is swiped away, and a launch ends one left over ([8157d51](https://github.com/oneulddu/vitrine/commit/8157d51383fd0e56f0ce854b1b54f4b003953e78))
* the Live Activity follows a song that ends by itself while the iPhone is locked ([70780b2](https://github.com/oneulddu/vitrine/commit/70780b2636f1842bf440fd3090634810f0c0fe64))
* the Live Activity gets past refused updates and iOS's 8-hour limit ([7e7e4b8](https://github.com/oneulddu/vitrine/commit/7e7e4b8ed56617894481a0538507a33681d19687))
* the Live Activity names its controls for VoiceOver and gives the chips more room ([2299d9f](https://github.com/oneulddu/vitrine/commit/2299d9f8514a810e9a66074b800cab0e4272ddec))
* the Lock screen widget page keeps only the like and dislike buttons' flag ([90ce63c](https://github.com/oneulddu/vitrine/commit/90ce63cbac020f7bbfffaff2e62bc8c91e1dcdc2))
* the lock screen's lyrics go over the cover instead of the moving artwork while the iPhone is hot ([64e342b](https://github.com/oneulddu/vitrine/commit/64e342b4512b649c959a8c8bc7ecd4ade1997a78))
* the lock screen's progress bar no longer jumps back when lock screen lyrics let a line go ([57c099f](https://github.com/oneulddu/vitrine/commit/57c099feb443883302c342de572d4c4193dfeb4b))
* the lyrics and the scrubber start the next song when its audio does ([815ed20](https://github.com/oneulddu/vitrine/commit/815ed2005437b111bfbe5cac00ae7c51f68707c8))
* the minimized bar keeps tab names whole and restores both bars at a tap ([e6141da](https://github.com/oneulddu/vitrine/commit/e6141dad8c0be375644dc1a1cfbb0322d0963816))
* the Mod Settings row stays in the drawer and settings list ([396bf8f](https://github.com/oneulddu/vitrine/commit/396bf8fef20b90affa5c0063fcf9fe3a34cbb982))
* the native player's cover fills the room a hidden lyric preview left ([84af91e](https://github.com/oneulddu/vitrine/commit/84af91e99248c6d712312240740ee8aff5c5223b))
* the new Home look on large iPhones, its menu and test builds ([012679f](https://github.com/oneulddu/vitrine/commit/012679f144607622a93f9061a0c03f2ecdff970f))
* the now playing bar's glass stays on the track in a Jam, and the Jam strip gets its own pane ([33289e3](https://github.com/oneulddu/vitrine/commit/33289e326ae88ef55d5f2eebef56ce4c0326e83e))
* the pinned ⋯ moves with the page on a swipe back ([#35](https://github.com/oneulddu/vitrine/issues/35)) ([75b3e01](https://github.com/oneulddu/vitrine/commit/75b3e01af9833de5c297a85a503fdc8ca4e851fa))
* the player closes over one tab bar, and the card moves into the row faster ([d709508](https://github.com/oneulddu/vitrine/commit/d7095083ae5864c865d087a5b7bd02d821f1e0bf))
* the player opens and closes with its morph again on Spotify 9.1.88 and later ([5dfca94](https://github.com/oneulddu/vitrine/commit/5dfca94b1510a837f49809d24aa8ceee002172c2))
* the Player preview loads the playing track's clip when the player has none ([1bbbd66](https://github.com/oneulddu/vitrine/commit/1bbbd66115e24123fccc65c41101e45dd2fafd64))
* the player's device glyph stays centered and takes only its own touches ([c86b8cc](https://github.com/oneulddu/vitrine/commit/c86b8ccfe490491efad317120df868f2693443d6))
* the player's more menu opens on a finger's touch and runs each pick at once ([ef03e25](https://github.com/oneulddu/vitrine/commit/ef03e254777f1fdf9b02386d38c19e5964c64ba7))
* the playlist ⋯ sheet reads Mix off the curation row on screen ([7cafcb5](https://github.com/oneulddu/vitrine/commit/7cafcb5f48adf1488b0db4b42251996d06ad4a96))
* the profile avatar shows on the redesigned Home on Spotify 9.1.90 ([6ab5718](https://github.com/oneulddu/vitrine/commit/6ab5718e3eb78ebf63f75a791e9daca6bf79ac52))
* the profile avatar sits at the trailing edge of Library and Search on Spotify 9.1.90 ([e0a28fe](https://github.com/oneulddu/vitrine/commit/e0a28fee428bda50d5e14844ec862fcc3896b3e8))
* the redesign has no dark band at the bottom on Spotify 9.1.90 ([f37c4a6](https://github.com/oneulddu/vitrine/commit/f37c4a6cac13226e97be5307d19f78e10e35a8e6))
* the redesigned Home has no double gap where it drops a section ([c294690](https://github.com/oneulddu/vitrine/commit/c2946905ff14ff9f3de14d91d28af6bcd58e15c2))
* the redesigned Home keeps its colors while a Top picks cover loads again ([9eafa6b](https://github.com/oneulddu/vitrine/commit/9eafa6b6d95797632eea17376965d14606a28f77))
* the redesigned Home keeps Top picks through a filter change and uses fewer hooks ([3cbb09b](https://github.com/oneulddu/vitrine/commit/3cbb09b4285d0217e0998918dfc2c5d87d1caf6f))
* the redesigned Home's filter pill and avatar scroll away with the title ([9c8b1ad](https://github.com/oneulddu/vitrine/commit/9c8b1ad72c2adab3da98b6e10974b08009805d25))
* the redesigned Home's large shelf keeps its footer, and its hooks stay off other screens ([eb79dca](https://github.com/oneulddu/vitrine/commit/eb79dca3c3141a66e43f90f7eafd41a5e9c62d97))
* the redesigned Home's title fades even when a shelf is taller than the page ([bb87a61](https://github.com/oneulddu/vitrine/commit/bb87a61f4ca31ec6846969418d8b914b5be5d7ee))
* the redesigned pages' Play button is as wide as "Shuffle Play" ([3bb8cd5](https://github.com/oneulddu/vitrine/commit/3bb8cd5ac8ce152a7a700a54477a51ce47ddf223))
* the redesigned player shrinks into the now playing bar on close, not above it ([#27](https://github.com/oneulddu/vitrine/issues/27)) ([06aa1cf](https://github.com/oneulddu/vitrine/commit/06aa1cf08d6ad21b682645934c33b19747f4b11f))
* the redesigned player's cover fills the room the lyric preview left ([9b4d122](https://github.com/oneulddu/vitrine/commit/9b4d1225293eed539ff74195bb1ac81994a7cabe))
* the redesigned player's cover is full size and centered on a song with lyrics ([d188502](https://github.com/oneulddu/vitrine/commit/d18850278e47aa714ff4b39579d8f01378dcaf4f)), closes [#21](https://github.com/oneulddu/vitrine/issues/21)
* the redesigned player's footer hides the "From &lt;friend&gt;" chip ([24be95e](https://github.com/oneulddu/vitrine/commit/24be95ea9d42da80febf906500964300452cf0c5))
* the redesigned player's header is no longer blurred ([4184748](https://github.com/oneulddu/vitrine/commit/4184748928d2e000d027922d193f9afa3e5d4753))
* the redesigned player's volume row never covers the controls ([#32](https://github.com/oneulddu/vitrine/issues/32)) ([9b614c1](https://github.com/oneulddu/vitrine/commit/9b614c1d7ae4b78582acfd9683d84f1ff89a583a))
* the translate menu is offered only for songs in another language ([e276aa2](https://github.com/oneulddu/vitrine/commit/e276aa2c10a4f085e4d3fcb95f61b600585c45cc))
* the translate menu shows for K-pop with little or romanized Korean ([f16f182](https://github.com/oneulddu/vitrine/commit/f16f1827550202a0470325db01562f3963c9a5f2))
* the translate menu tells songs in another language by their lines ([46cf87e](https://github.com/oneulddu/vitrine/commit/46cf87ea83cdd960fe59ff28855ae5978242dee2))
* the Translation language choice Any says it means the iPhone's language ([500e023](https://github.com/oneulddu/vitrine/commit/500e023a61439ea2adbea5c6dfb737a9a944edde))
* the tweak compiles with Xcode 26 again ([cd8b70f](https://github.com/oneulddu/vitrine/commit/cd8b70fab5220379c3a882b4340d46fe984be7b3))
* the welcome tour and the mod's sheets stay dark in light mode ([d58cca4](https://github.com/oneulddu/vitrine/commit/d58cca4658fcadfdaaa4ceeb9a4eb1afe5244c24))
* Top picks cards have no empty band under their text ([22bcc7f](https://github.com/oneulddu/vitrine/commit/22bcc7ff9852de72aaac521beea132ec90ae837f))
* Top picks finds the Cards from shelf before it is on screen ([#42](https://github.com/oneulddu/vitrine/issues/42)) ([7c53f20](https://github.com/oneulddu/vitrine/commit/7c53f20402b1a2785e93668cba821516657b47cc))
* Top picks stays through a pull to refresh and a scroll back up ([#42](https://github.com/oneulddu/vitrine/issues/42)) ([836f9a5](https://github.com/oneulddu/vitrine/commit/836f9a523171e683a8f2b3bed20e4574a28e0a5e))
* Translate with Gemini gets through when Gemini is busy ([48b03e5](https://github.com/oneulddu/vitrine/commit/48b03e57645724decd28d970766260927b1e2b63))
* with Karaoke on, lyrics stay with the sound at other speeds ([19a418c](https://github.com/oneulddu/vitrine/commit/19a418cf29ee07046da1561f567a27d73ba5e63a))
* with Reduce Motion on, layout changes crossfade and a paused cover dims ([e7a2482](https://github.com/oneulddu/vitrine/commit/e7a24827b2f471ca336d63e3e6017fd63d7be8b3))

## [1.0.0-beta.13](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.12...v1.0.0-beta.13) (2026-10-12)


### Features

* Karaoke can use a light voice model for older iPhones ([a663fcf](https://github.com/My-Name-Is-Jeff/vitrine/commit/a663fcf8389677abc4e4a5c32361f498ed2071f8))
* Mod Settings' main page has new groups and icons ([31db7ae](https://github.com/My-Name-Is-Jeff/vitrine/commit/31db7aedc342899697ae8946d5ce5550831aaf9c))
* the links in a Genius line meaning can be tapped ([#31](https://github.com/My-Name-Is-Jeff/vitrine/issues/31)) ([39704a2](https://github.com/My-Name-Is-Jeff/vitrine/commit/39704a20228752b6583e66552f3c68b659b7d196))
* the lock screen can show the lyrics over the moving artwork ([1aef54b](https://github.com/My-Name-Is-Jeff/vitrine/commit/1aef54bf72e9c11aef477365bb780bbbd840a63d))
* the lock screen's star switches between moving artwork and lyrics ([720017e](https://github.com/My-Name-Is-Jeff/vitrine/commit/720017e5439e97898086945b2244e26f7e042dc6)), closes [#33](https://github.com/My-Name-Is-Jeff/vitrine/issues/33)
* the redesign's mini player can hide its like button ([0c472c4](https://github.com/My-Name-Is-Jeff/vitrine/commit/0c472c4558e72cdaa44f2d0b3b2b9b9ab079ef36))
* the redesigned Home gets large cards, tinted shortcuts and its own settings page ([f9f672a](https://github.com/My-Name-Is-Jeff/vitrine/commit/f9f672a08729921cdb8948bf2258663c5e3ffb5e))
* the Visualizer glows in the cover's colors with the kick at its centre ([4c28e09](https://github.com/My-Name-Is-Jeff/vitrine/commit/4c28e0978ec94dff97ef1ce87e72e6bbdb1e3fc1))


### Fixes

* lyrics over moving artwork falls back to the right look ([1533974](https://github.com/My-Name-Is-Jeff/vitrine/commit/15339746952406e10121b032f9c8d64bf80c3064))
* the large Home cards' covers reach the card's edges, square at the footer ([d74d05e](https://github.com/My-Name-Is-Jeff/vitrine/commit/d74d05e49ed9a3cfb729698e22963aea9cf0bdb1))
* the light voice model loads with less free memory, and a model switch or removal leaves nothing behind ([a193d67](https://github.com/My-Name-Is-Jeff/vitrine/commit/a193d6720f3ba9f310a1e9543b64248fdf58b140))
* the new Home look on large iPhones, its menu and test builds ([012679f](https://github.com/My-Name-Is-Jeff/vitrine/commit/012679f144607622a93f9061a0c03f2ecdff970f))
* the redesigned Home keeps Top picks through a filter change and uses fewer hooks ([3cbb09b](https://github.com/My-Name-Is-Jeff/vitrine/commit/3cbb09b4285d0217e0998918dfc2c5d87d1caf6f))
* the redesigned Home's large shelf keeps its footer, and its hooks stay off other screens ([eb79dca](https://github.com/My-Name-Is-Jeff/vitrine/commit/eb79dca3c3141a66e43f90f7eafd41a5e9c62d97))
* the redesigned Home's title fades even when a shelf is taller than the page ([bb87a61](https://github.com/My-Name-Is-Jeff/vitrine/commit/bb87a61f4ca31ec6846969418d8b914b5be5d7ee))
* the redesigned player's volume row never covers the controls ([#32](https://github.com/My-Name-Is-Jeff/vitrine/issues/32)) ([9b614c1](https://github.com/My-Name-Is-Jeff/vitrine/commit/9b614c1d7ae4b78582acfd9683d84f1ff89a583a))

## [1.0.0-beta.12](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.11...v1.0.0-beta.12) (2026-10-11)


### Features

* a swiped close of the redesigned player also finishes faster ([210dc7e](https://github.com/My-Name-Is-Jeff/vitrine/commit/210dc7e7e6faf42ec2701a4dab7067e7453476d4))
* AirPods gestures get a Chime on activation switch and Apple's names ([3f9d5b5](https://github.com/My-Name-Is-Jeff/vitrine/commit/3f9d5b55840ae2d64c83903ed5f97e22cca30a62))
* Hide controls automatically leaves only the lyrics ([e145ea5](https://github.com/My-Name-Is-Jeff/vitrine/commit/e145ea5e8ba12aea2f8186d262b962c185dfa5b7))
* Lossless files plays your own FLACs in place of Spotify's stream ([6db05b2](https://github.com/My-Name-Is-Jeff/vitrine/commit/6db05b212213137344f88f4ea5dc243fd941d73d))
* Lyrics for every track is on by default ([f4fe287](https://github.com/My-Name-Is-Jeff/vitrine/commit/f4fe287559a868b4d004eb5042e2054a57a1b4dd))
* the redesign's Albums & artists page splits into Albums and Artists ([b46ac4c](https://github.com/My-Name-Is-Jeff/vitrine/commit/b46ac4c4a113829b6c32ba92f6b3e1201777ce2c))
* the redesign's Artists page hides Artist pick, Release countdown and About ([0a5e765](https://github.com/My-Name-Is-Jeff/vitrine/commit/0a5e765e7fcf884654bc48cfa713ab1ec30f2edc))
* the redesigned player collapses into the now playing bar faster ([7a51053](https://github.com/My-Name-Is-Jeff/vitrine/commit/7a51053c3edb888cde26fa495edc127ff480b547))
* the tour ends with an Easy to miss card ([739d14f](https://github.com/My-Name-Is-Jeff/vitrine/commit/739d14f21e0945dbac5fd8f10f2d083c524183cb))
* the tour offers one No ads switch ([02aaada](https://github.com/My-Name-Is-Jeff/vitrine/commit/02aaadab9a804c007219baa2a8c88ddc79fbb56a))


### Fixes

* Add to Liked Songs in the ⋯ menu shows a heart, not a white square ([74ca9ec](https://github.com/My-Name-Is-Jeff/vitrine/commit/74ca9ec1bc7469cacb1995b888ac7c744bd9cda5))
* album pages show the whole cover, not one cut at the sides ([64a0e00](https://github.com/My-Name-Is-Jeff/vitrine/commit/64a0e0086da385f6a279ffda0d23913c9990e146))
* an artist page's pinned title bar shows the page's color, not a black band ([#28](https://github.com/My-Name-Is-Jeff/vitrine/issues/28)) ([cc44038](https://github.com/My-Name-Is-Jeff/vitrine/commit/cc440384feaa26d2cff98b1f06f9e237551fc32b))
* Home's large top shelf no longer scrolls inside its own cell ([008e0ff](https://github.com/My-Name-Is-Jeff/vitrine/commit/008e0ffd35f9cb5dc4ae2b78e56f606f202c90a6))
* Live Activity buttons and AirPods route changes cannot hang Spotify at launch ([abe8256](https://github.com/My-Name-Is-Jeff/vitrine/commit/abe82564591d9faf887b061ce1e745c95e01cf9d))
* lock screen lyrics keep moving while the screen is off ([2888e4e](https://github.com/My-Name-Is-Jeff/vitrine/commit/2888e4e23a99584d0e3a590e72b7a8585e0bd1cf))
* Music Haptics plays again when iOS does not play the song in the background ([72b7f78](https://github.com/My-Name-Is-Jeff/vitrine/commit/72b7f789e2da92fc7f81c7aa2456a9f5eef9ced9))
* the album header no longer jumps when Play turns to Pause ([#25](https://github.com/My-Name-Is-Jeff/vitrine/issues/25)) ([53e9922](https://github.com/My-Name-Is-Jeff/vitrine/commit/53e9922ffccd218fea8e0540bfe1e27b7cf51088))
* the redesigned player shrinks into the now playing bar on close, not above it ([#27](https://github.com/My-Name-Is-Jeff/vitrine/issues/27)) ([06aa1cf](https://github.com/My-Name-Is-Jeff/vitrine/commit/06aa1cf08d6ad21b682645934c33b19747f4b11f))

## [1.0.0-beta.11](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.10...v1.0.0-beta.11) (2026-10-10)


### Features

* Follow the cover paints the player's lit controls in the cover's color ([345b6ae](https://github.com/My-Name-Is-Jeff/vitrine/commit/345b6aec078c5c7d7d020f15f0b38a3d109712c6))
* Karaoke can ignore memory warnings ([e471bac](https://github.com/My-Name-Is-Jeff/vitrine/commit/e471bac2ac6ab41ec44125eefda0d50599daf196))
* Plain checkmark shows a saved song's tick without its circle ([873a4e4](https://github.com/My-Name-Is-Jeff/vitrine/commit/873a4e4fdbb883a7cd9a784cb5c42025ec8c5b8b))
* the redesigned player has a volume slider under its controls ([16bb8aa](https://github.com/My-Name-Is-Jeff/vitrine/commit/16bb8aac682d8bed8b8c980c3ce5bbe37bcf2b51))
* the redesigned player shows the lyrics preview as Spotify's lyrics setting has it ([40c9146](https://github.com/My-Name-Is-Jeff/vitrine/commit/40c914663fe32260e386ee335502815bec053e3c))
* Top picks draws Home's first shelf large ([f5ddc29](https://github.com/My-Name-Is-Jeff/vitrine/commit/f5ddc29d042c5dda865a4cd84fb037adf814a0a4))


### Fixes

* Hide ads drops the ad card under the native player ([036283a](https://github.com/My-Name-Is-Jeff/vitrine/commit/036283a6f65078866c89454f3d65fd72ff84ece1)), closes [#10](https://github.com/My-Name-Is-Jeff/vitrine/issues/10)
* tabs you add to the tab bar open their page again on Spotify 9.1.88 and later ([7421865](https://github.com/My-Name-Is-Jeff/vitrine/commit/7421865deb7e507e59bd5648d5e4bc190d14ddc6))
* the player opens and closes with its morph again on Spotify 9.1.88 and later ([5dfca94](https://github.com/My-Name-Is-Jeff/vitrine/commit/5dfca94b1510a837f49809d24aa8ceee002172c2))
* the redesigned Home has no double gap where it drops a section ([c294690](https://github.com/My-Name-Is-Jeff/vitrine/commit/c2946905ff14ff9f3de14d91d28af6bcd58e15c2))
* the redesigned pages' Play button is as wide as "Shuffle Play" ([3bb8cd5](https://github.com/My-Name-Is-Jeff/vitrine/commit/3bb8cd5ac8ce152a7a700a54477a51ce47ddf223))
* the redesigned player's cover is full size and centered on a song with lyrics ([d188502](https://github.com/My-Name-Is-Jeff/vitrine/commit/d18850278e47aa714ff4b39579d8f01378dcaf4f)), closes [#21](https://github.com/My-Name-Is-Jeff/vitrine/issues/21)
* the redesigned player's header is no longer blurred ([4184748](https://github.com/My-Name-Is-Jeff/vitrine/commit/4184748928d2e000d027922d193f9afa3e5d4753))
* Top picks cards have no empty band under their text ([22bcc7f](https://github.com/My-Name-Is-Jeff/vitrine/commit/22bcc7ff9852de72aaac521beea132ec90ae837f))

## [1.0.0-beta.10](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.9...v1.0.0-beta.10) (2026-10-10)


### Features

* Spatial voice has Distance, Room, Back in front and Instruments width ([f2330a0](https://github.com/My-Name-Is-Jeff/vitrine/commit/f2330a0a2d2b549e104c1c0444f89881ffec6cdd))
* the lyrics credit comes after the last line ([f4e0a1c](https://github.com/My-Name-Is-Jeff/vitrine/commit/f4e0a1c9bcc9cf45fa4ea6c827c9b443adc1ec71))


### Fixes

* a wider chosen font no longer breaks words mid-line ([0a395e6](https://github.com/My-Name-Is-Jeff/vitrine/commit/0a395e6276b60f7002add1ed7af3f9620b6ccbea)), closes [#14](https://github.com/My-Name-Is-Jeff/vitrine/issues/14)
* Hide ads blocks the ad requests that Spotify's core sends ([34681b5](https://github.com/My-Name-Is-Jeff/vitrine/commit/34681b548434cc312b4c1ac9b773ef38b277c69d))
* lyrics and the scrubber stay with the sound at other speeds ([1240ba1](https://github.com/My-Name-Is-Jeff/vitrine/commit/1240ba1f5908e9afcdd3adb9c6833dadd758f5fc))
* lyrics opened again after a scroll show the line being sung ([72de07e](https://github.com/My-Name-Is-Jeff/vitrine/commit/72de07ee76a0fe96a3802563be601127ab5df6eb))
* Music Haptics says where it is paused ([3c62384](https://github.com/My-Name-Is-Jeff/vitrine/commit/3c623848a5213045bff3da416d086f26d7bca9df))
* Show source says that Spicy Lyrics is always credited ([836a378](https://github.com/My-Name-Is-Jeff/vitrine/commit/836a378b5f2afb51d245d041b8d0076d05116aca))
* the chosen font reaches all of Spotify's text, not just titles ([e9a9181](https://github.com/My-Name-Is-Jeff/vitrine/commit/e9a918119463f058e62e6d23b0ee7a74a3ae8530)), closes [#14](https://github.com/My-Name-Is-Jeff/vitrine/issues/14)
* the cover no longer covers the animated artwork after a relaunch ([52d602b](https://github.com/My-Name-Is-Jeff/vitrine/commit/52d602b10a750b9172e53a9fdf0dc6d1580440dc)), closes [#19](https://github.com/My-Name-Is-Jeff/vitrine/issues/19)
* the redesign has no dark band at the bottom on Spotify 9.1.90 ([f37c4a6](https://github.com/My-Name-Is-Jeff/vitrine/commit/f37c4a6cac13226e97be5307d19f78e10e35a8e6))
* with Karaoke on, lyrics stay with the sound at other speeds ([19a418c](https://github.com/My-Name-Is-Jeff/vitrine/commit/19a418cf29ee07046da1561f567a27d73ba5e63a))

## [1.0.0-beta.9](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.8...v1.0.0-beta.9) (2026-10-10)


### Features

* Share diagnostics, and the ad counts say what each hook checked ([bad3c46](https://github.com/My-Name-Is-Jeff/vitrine/commit/bad3c4610a37145b32a37c8e4774e93c4b2261b5))


### Fixes

* Hide ads no longer blocks player routes whose names contain "ad" ([524d845](https://github.com/My-Name-Is-Jeff/vitrine/commit/524d8454f0e6f70943716da6f1a50c1f496ad59f))
* Spoof Premium turns off the player core's ad-state fetching ([0603f40](https://github.com/My-Name-Is-Jeff/vitrine/commit/0603f40c263b7a0704efe4e6425aaef64d480af6))
* the profile avatar sits at the trailing edge of Library and Search on Spotify 9.1.90 ([e0a28fe](https://github.com/My-Name-Is-Jeff/vitrine/commit/e0a28fee428bda50d5e14844ec862fcc3896b3e8))

## [1.0.0-beta.8](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.7...v1.0.0-beta.8) (2026-10-09)


### Features

* K-pop with a verse in Korean gets the translate menu, and any song can ([a74efe4](https://github.com/My-Name-Is-Jeff/vitrine/commit/a74efe48e2d09094ccd5b4d85b361da2203fcedb))
* Karaoke's settings can hide the mic on the lyrics ([b424aa6](https://github.com/My-Name-Is-Jeff/vitrine/commit/b424aa642de5470da030638358fa4929ce953f5c))
* Spotify 9.1.88 is supported, and 9.1.90 likely works ([f1fb6f7](https://github.com/My-Name-Is-Jeff/vitrine/commit/f1fb6f7798d920135f4a5456cd1e2e023c6fb7c0))


### Fixes

* Apple Intelligence translates whole songs, each line in its place ([b66ce15](https://github.com/My-Name-Is-Jeff/vitrine/commit/b66ce15f2be0b4c73c42441e863fb129237bb8af))
* changing the speed no longer makes the scrubber and lyrics jump ([2bcd974](https://github.com/My-Name-Is-Jeff/vitrine/commit/2bcd974bd70281248acce886aed9c8fa13fc3c4d))
* deleting saved translations and Translate any song act at once ([a276e5d](https://github.com/My-Name-Is-Jeff/vitrine/commit/a276e5d13b7b07c6fa813e0fe205d07dc6ba44be))
* Hide ads sets more of Spotify's ad flags ([85a24d0](https://github.com/My-Name-Is-Jeff/vitrine/commit/85a24d0f9d1f86087a885cd2dc4b0dbde2e3ca5d))
* shuffle and repeat work in radio and autoplay with Spoof Premium on ([49e4622](https://github.com/My-Name-Is-Jeff/vitrine/commit/49e462268c755ef1f287fce73244241c6f02f4f7))
* Speed, Pitch & Reverb opens sliders from the player's ⋯ again ([9ca0541](https://github.com/My-Name-Is-Jeff/vitrine/commit/9ca0541e7252fd2470b2ed1b76070fa9b20d8207))
* Spotify 9.1.90's own glass tab bar stays off in both looks ([72b5acf](https://github.com/My-Name-Is-Jeff/vitrine/commit/72b5acf3875c9bb1b1942d4550229879a65e4be8))
* the app changes warning names what the install lacks, and its settings say so too ([84ad4be](https://github.com/My-Name-Is-Jeff/vitrine/commit/84ad4be502fc0f899b5cd61e4324025470118c51))
* the profile avatar shows on the redesigned Home on Spotify 9.1.90 ([6ab5718](https://github.com/My-Name-Is-Jeff/vitrine/commit/6ab5718e3eb78ebf63f75a791e9daca6bf79ac52))
* the translate menu shows for K-pop with little or romanized Korean ([f16f182](https://github.com/My-Name-Is-Jeff/vitrine/commit/f16f1827550202a0470325db01562f3963c9a5f2))
* the translate menu tells songs in another language by their lines ([46cf87e](https://github.com/My-Name-Is-Jeff/vitrine/commit/46cf87ea83cdd960fe59ff28855ae5978242dee2))
* Translate with Gemini gets through when Gemini is busy ([48b03e5](https://github.com/My-Name-Is-Jeff/vitrine/commit/48b03e57645724decd28d970766260927b1e2b63))

## [1.0.0-beta.7](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.6...v1.0.0-beta.7) (2026-10-08)


### Fixes

* the tweak compiles with Xcode 26 again ([cd8b70f](https://github.com/My-Name-Is-Jeff/vitrine/commit/cd8b70fab5220379c3a882b4340d46fe984be7b3))

## [1.0.0-beta.6](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.5...v1.0.0-beta.6) (2026-10-08)


### Features

* Apple Intelligence translates each batch knowing the lines before it ([eef2591](https://github.com/My-Name-Is-Jeff/vitrine/commit/eef25912738fe2f47f1589686701816a5cc8f06c))
* BiniLyrics finds the exact recording by its ISRC ([15a36f8](https://github.com/My-Name-Is-Jeff/vitrine/commit/15a36f8ee1712fd253cde7a117af5bf891a958b9))
* Karaoke runs on any iPhone with iOS 18 that has enough free memory when the model loads ([37abd95](https://github.com/My-Name-Is-Jeff/vitrine/commit/37abd95adfff6c720a1c3fab7ffc5313565abf05))
* lyrics translate on the iPhone, with Apple's Translate or Apple Intelligence ([86065ee](https://github.com/My-Name-Is-Jeff/vitrine/commit/86065ee4c13981178f67149c6c5a8ce598057c1f))
* translations are saved, and Apple Intelligence shows each batch as it comes ([d59b64e](https://github.com/My-Name-Is-Jeff/vitrine/commit/d59b64edd0b84a35dafe539472a8c31c899ff300))


### Fixes

* an Apple Intelligence translation keeps its finished batches ([59fea3d](https://github.com/My-Name-Is-Jeff/vitrine/commit/59fea3d1c504f38d16c154920846b08d822911f1))
* an artist's meaning bubble stays on screen beside a second singer's line ([4123378](https://github.com/My-Name-Is-Jeff/vitrine/commit/41233783d51f30275a94ccf156b10aadb0418798))
* Apple Intelligence translations finish, and Translate on iPhone tries twice ([2685a35](https://github.com/My-Name-Is-Jeff/vitrine/commit/2685a35c062b3b4f686538da9130e9d0b02b4066))
* BiniLyrics lyrics keep Apple's translations and pronunciations ([408cbac](https://github.com/My-Name-Is-Jeff/vitrine/commit/408cbac10b00e792e1719421606c61c09de6512d))
* the translate menu is offered only for songs in another language ([e276aa2](https://github.com/My-Name-Is-Jeff/vitrine/commit/e276aa2c10a4f085e4d3fcb95f61b600585c45cc))
* the Translation language choice Any says it means the iPhone's language ([500e023](https://github.com/My-Name-Is-Jeff/vitrine/commit/500e023a61439ea2adbea5c6dfb737a9a944edde))

## [1.0.0-beta.5](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.4...v1.0.0-beta.5) (2026-10-08)


### Features

* Spotify 9.1.88 likely works, and its glass switch is pinned to the default ([f2fb18c](https://github.com/My-Name-Is-Jeff/vitrine/commit/f2fb18ccf21d22b51e3cb042a4d31d6bc8e066c1))


### Fixes

* an IPA build makes the flag table again when the Spotify version changes ([cdbbea9](https://github.com/My-Name-Is-Jeff/vitrine/commit/cdbbea99748c43e55980b09d061ae1086dab853a))

## [1.0.0-beta.4](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.3...v1.0.0-beta.4) (2026-10-08)


### Fixes

* an artist's About photo shows whole, and the liked heart has no black disc ([f2f09f2](https://github.com/My-Name-Is-Jeff/vitrine/commit/f2f09f2d00bc72d2fb6aabd96ce49b590a3bd2e2))

## [1.0.0-beta.3](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.2...v1.0.0-beta.3) (2026-10-08)


### Features

* an untested option keeps Spotify's Apple Watch app in the build ([9becfa3](https://github.com/My-Name-Is-Jeff/vitrine/commit/9becfa31f43dbaf1b14f6701a8ed7d7b11cf862a))
* Fluid artwork gets Speed, Warp, Blur, Saturation and Brightness sliders ([4e00fd0](https://github.com/My-Name-Is-Jeff/vitrine/commit/4e00fd025a5f4c4be889d5eb4ac7f9d253ca6eb3))
* Karaoke prepares the Neural Engine in the background after an update ([e6d9dc4](https://github.com/My-Name-Is-Jeff/vitrine/commit/e6d9dc410aa0c8b7e69ede09ef03e4bc9bf427a8))
* Karaoke's status says if it runs on the Neural Engine or the CPU ([c265e82](https://github.com/My-Name-Is-Jeff/vitrine/commit/c265e82d25e82eff801faf60d3699f5c2dc29d05))
* the lock screen lyrics switch is on the Lock screen page too ([7f4a8cf](https://github.com/My-Name-Is-Jeff/vitrine/commit/7f4a8cf089c653450b1a711282415f3ee350bc39))
* the mini player shows the title over the artists, as the Music app does ([1457e19](https://github.com/My-Name-Is-Jeff/vitrine/commit/1457e19a6250fbf05f3b8a936a0c72be107b0413))
* Vitrine says when the redesign runs without the IPA's app changes ([bbb9931](https://github.com/My-Name-Is-Jeff/vitrine/commit/bbb9931b0d75f4613ec561594d45ae7b7727dd19))


### Fixes

* an album's animated cover starts at once on a second visit, even after a relaunch ([5b066fd](https://github.com/My-Name-Is-Jeff/vitrine/commit/5b066fd614a616af67b58f26b5486a55d62eb584))
* background Music Haptics finds songs outside the US catalog and cannot hang Spotify at launch ([f70d37e](https://github.com/My-Name-Is-Jeff/vitrine/commit/f70d37ed864708f7c02e9a251b8f2caf4fe0bb2a))
* Home's large title scrolls away instead of covering the feed ([14861fd](https://github.com/My-Name-Is-Jeff/vitrine/commit/14861fded58592d979bb72a5348a123cfb4dae48))
* Karaoke no longer bakes silence into the song when Spotify is slow to load it ([b151823](https://github.com/My-Name-Is-Jeff/vitrine/commit/b1518231105f2cb0454091012fb8006ab2609bd4))
* Karaoke stays in step through seeks, crossfade, the end of the queue, calls and headphones ([9beeb05](https://github.com/My-Name-Is-Jeff/vitrine/commit/9beeb054968bd1b71800eddd3554b36943d5a214))
* lock screen Lyrics applies without a restart and keeps up with the lines ([ec75e5e](https://github.com/My-Name-Is-Jeff/vitrine/commit/ec75e5e155480f2c3a0efac61835edcfc9a49987))
* Mix's transition cards stay under the lyrics, and the lyrics button wakes up on return ([3c9fe4e](https://github.com/My-Name-Is-Jeff/vitrine/commit/3c9fe4ee89d04c6400f57ebc130d32f08f923b1e))
* Popular's last track fades out under See more and no longer shows through it ([5f0b03c](https://github.com/My-Name-Is-Jeff/vitrine/commit/5f0b03c75a00d3b5006fff73104776f7f36c1607))
* releases no longer attach a .deb that misses the redesign's app changes ([effe661](https://github.com/My-Name-Is-Jeff/vitrine/commit/effe661f4ff6e5e179d43e7ce992719f81945831))
* the Connect relay asks the network a quarter as often and stops logging every answer ([6afe5ca](https://github.com/My-Name-Is-Jeff/vitrine/commit/6afe5ca5c3b0bfbb830aefcb83d79acb3c82c004))
* the Live Activity asks ActivityKit only when it has something to send ([e79dd12](https://github.com/My-Name-Is-Jeff/vitrine/commit/e79dd1249f1743969cea961a1d9af3a5dbfff249))
* the lyrics and the scrubber start the next song when its audio does ([815ed20](https://github.com/My-Name-Is-Jeff/vitrine/commit/815ed2005437b111bfbe5cac00ae7c51f68707c8))
* with Reduce Motion on, layout changes crossfade and a paused cover dims ([e7a2482](https://github.com/My-Name-Is-Jeff/vitrine/commit/e7a24827b2f471ca336d63e3e6017fd63d7be8b3))

## [1.0.0-beta.2](https://github.com/My-Name-Is-Jeff/vitrine/compare/v1.0.0-beta.1...v1.0.0-beta.2) (2026-10-07)


### Features

* Vitrine offers to delete what the earlier tweak left in Spotify's storage ([c9e0d21](https://github.com/My-Name-Is-Jeff/vitrine/commit/c9e0d2113d0f3d880f7b21ec667d3b3fc5bf2bc3))


### Fixes

* the player closes over one tab bar, and the card moves into the row faster ([d709508](https://github.com/My-Name-Is-Jeff/vitrine/commit/d7095083ae5864c865d087a5b7bd02d821f1e0bf))
* the welcome tour and the mod's sheets stay dark in light mode ([d58cca4](https://github.com/My-Name-Is-Jeff/vitrine/commit/d58cca4658fcadfdaaa4ceeb9a4eb1afe5244c24))

## [1.0.0-beta.1](https://github.com/My-Name-Is-Jeff/vitrine/compare/v0.21.1...v1.0.0-beta.1) (2026-10-07)


### Features

* a headphone correction can follow its output ([9ca3200](https://github.com/My-Name-Is-Jeff/vitrine/commit/9ca3200e55f4062d21251a36b8f02a44460e78cd))
* a held word's letters rise in a wave in the redesign's lyrics ([5294cb4](https://github.com/My-Name-Is-Jeff/vitrine/commit/5294cb414f7d0ba71f6441d9bded79839eb27b53))
* a Reverb slider joins speed and pitch in the player's ⋯ menu ([5816a93](https://github.com/My-Name-Is-Jeff/vitrine/commit/5816a9323acbb98beef72965c676d14bf7d4f1b1))
* a setting that waits on a switch stays grayed out under it, and a tap on it nudges the switch ([145f6fd](https://github.com/My-Name-Is-Jeff/vitrine/commit/145f6fd3d6343e78fe5051d204d1a000c904b177))
* a tab you added lights up on the glass bar while its page is up, and a second tap goes back to it ([f9bf609](https://github.com/My-Name-Is-Jeff/vitrine/commit/f9bf6098ca5688576cd10b992a22eb33448fd2ef))
* a tap around the redesigned player's progress bar seeks the way a drag does ([43182d6](https://github.com/My-Name-Is-Jeff/vitrine/commit/43182d620f7b02a9f6c4538c6ac01b7ad4a487c0))
* a Visualizer background draws the song as calm hills behind the player ([0c08884](https://github.com/My-Name-Is-Jeff/vitrine/commit/0c08884f98220eda6140ed8ba63194f28450092a))
* a What's new sheet on the first launch after an update, and again from the Mod page ([c21cbcc](https://github.com/My-Name-Is-Jeff/vitrine/commit/c21cbcc6dd0cecfda462f7dad3c1590537fbde5e))
* Accent color offers a preset menu and a saved custom color ([d36d7c6](https://github.com/My-Name-Is-Jeff/vitrine/commit/d36d7c63e37d74e25627129e26cc6858b71fbb97))
* Accent color offers Apple Music red under either look ([ab7796c](https://github.com/My-Name-Is-Jeff/vitrine/commit/ab7796c7756f092276af20ec9d0dea1f53be4cb3))
* Add a tab opens a sheet with a name, link and icon picker ([8c8a08e](https://github.com/My-Name-Is-Jeff/vitrine/commit/8c8a08e245f8ed6ac4baac3668f14416a04d5144))
* AirPods gestures learn your nod and shake to like or skip ([00f37f5](https://github.com/My-Name-Is-Jeff/vitrine/commit/00f37f5c3c64424c4fd6db93f3c6fbd68505a8ef))
* AirPods gestures teach each selected action with a live head preview ([2158656](https://github.com/My-Name-Is-Jeff/vitrine/commit/21586567e05fda99d2c169810c7552ac0737155b))
* Albums & artists has a switch for each section the redesign hides on album and artist pages ([1919208](https://github.com/My-Name-Is-Jeff/vitrine/commit/191920801da080e606e9ed05617bd6642d817d50))
* Albums & artists offers cover, logo and download options ([5e3151b](https://github.com/My-Name-Is-Jeff/vitrine/commit/5e3151bb9723c325842120a5b7c2b4d789373cf2))
* an album's track rows drop the artist line that repeats the album's ([7f6ed3d](https://github.com/My-Name-Is-Jeff/vitrine/commit/7f6ed3de7ce20bd67221439f0c097e36e4e2492c))
* Animated artwork blends into the field and switches from the more menu ([d44e3fd](https://github.com/My-Name-Is-Jeff/vitrine/commit/d44e3fda83c44d151b5825c082eaa6be1dbdb835))
* animated artwork has an ordered list of sources, like the lyrics ([fa58ad4](https://github.com/My-Name-Is-Jeff/vitrine/commit/fa58ad499f1fded810723feca095ceb90a03c729))
* animated player artwork follows playback and gives way to Spotify's video ([a2b6293](https://github.com/My-Name-Is-Jeff/vitrine/commit/a2b62937d2946d920fcdbd71287a4d310d2005e9))
* Appearance is a page of its own ([a08a787](https://github.com/My-Name-Is-Jeff/vitrine/commit/a08a787287b48c39c6cf877de2da1ed35154c7a1))
* Appearance lets you choose the app icon from a menu ([72dddcc](https://github.com/My-Name-Is-Jeff/vitrine/commit/72dddccb64d322f7cf195128a938476505dc3d00))
* Audio effects has presets and AutoEq headphone corrections ([f1cc608](https://github.com/My-Name-Is-Jeff/vitrine/commit/f1cc608346f146f805aa2177f93d9d77954b219b))
* below iOS 26 the Lock screen page says that Full-screen artwork needs iOS 26 ([7984aef](https://github.com/My-Name-Is-Jeff/vitrine/commit/7984aef472b3397c39843f96c5e65c6d133b0399))
* Connect finds speakers on the Wi-Fi without the multicast entitlement ([e6de8df](https://github.com/My-Name-Is-Jeff/vitrine/commit/e6de8df1fc31fd92714b4257823fe8c059db201f))
* Control Center and lock screen controls run Like, Karaoke and the timer ([a6ae152](https://github.com/My-Name-Is-Jeff/vitrine/commit/a6ae15204594d5899ed66300a9effa123de1d33b))
* Edit info changes a local file's title, artist, album and cover ([d9d6e0f](https://github.com/My-Name-Is-Jeff/vitrine/commit/d9d6e0f3add0c216b180fa55d3533e6e52e24aa5))
* every lyrics source is on by default, in a set order ([8c727dd](https://github.com/My-Name-Is-Jeff/vitrine/commit/8c727ddd62d8b24406ab53808d0106a032e80547))
* Font imports a custom font file from Files ([2472954](https://github.com/My-Name-Is-Jeff/vitrine/commit/2472954dbf08aada1ab4a9c045c0790365cf973c))
* Font offers iOS families and imports a whole family from Files ([1ee10bf](https://github.com/My-Name-Is-Jeff/vitrine/commit/1ee10bf5dd72a22eff92a844fb37940a9f01ce7e))
* holding either side of the cover plays faster until your finger lifts ([9e62178](https://github.com/My-Name-Is-Jeff/vitrine/commit/9e62178d71f20b2e2df3467f05033155e8b97663))
* import LRC files for local and Spotify tracks under either look ([82cd8d1](https://github.com/My-Name-Is-Jeff/vitrine/commit/82cd8d1e26899ed485b87a5ba8304c7dda622a15))
* Import reads settings exported by the earlier tweak under their own names ([d76eec6](https://github.com/My-Name-Is-Jeff/vitrine/commit/d76eec66491e1970563faee8bd3a6521048afff6))
* iOS Music Haptics keeps playing in the background and on the lock screen ([7991028](https://github.com/My-Name-Is-Jeff/vitrine/commit/79910289e0c4c0f14500ab091cc108807360b00c))
* Karaoke turns a song's vocals down from the lyrics or its own page ([f2b936d](https://github.com/My-Name-Is-Jeff/vitrine/commit/f2b936d529865ad9574cfa79823f0d82d7bb8a04))
* Karaoke uses one voice model on the Neural Engine and CPU ([b8a50bb](https://github.com/My-Name-Is-Jeff/vitrine/commit/b8a50bb8e3d80e8b177fb91832c82dc84ed1ed6a))
* links you copy or share lose Spotify's tracking ([300c260](https://github.com/My-Name-Is-Jeff/vitrine/commit/300c260986794c14e5d2feb0e5623a1f67e17a04))
* Listening stats shows your top tracks, artists and albums over time ([2db666e](https://github.com/My-Name-Is-Jeff/vitrine/commit/2db666e274c65248229aaf89047ad38202bb3dcb))
* Live Activity has a small layout on Apple Watch and CarPlay from iOS 18 ([b302e22](https://github.com/My-Name-Is-Jeff/vitrine/commit/b302e22f21036c4b45ad5af8cd495c2a882f535e))
* local files get lyrics in the redesigned player ([6ef6b05](https://github.com/My-Name-Is-Jeff/vitrine/commit/6ef6b054f64cd1171ef8850a93a9ad1a5efdb70d))
* lyrics take Musixmatch's community translations, whichever source the lines came from ([88e885b](https://github.com/My-Name-Is-Jeff/vitrine/commit/88e885bd1b20cb2e8309d73e1438e962e2954b34))
* Lyrics Timing delays lines for Bluetooth headphones ([c8f92cb](https://github.com/My-Name-Is-Jeff/vitrine/commit/c8f92cb5004b2a00e1002a6002a2c19e70b20e8f))
* lyrics translate into any language with your own Gemini key ([3655791](https://github.com/My-Name-Is-Jeff/vitrine/commit/3655791803e0a02c4dbcee15a5d3ec5e397ebf28))
* Mod Settings groups its rows by purpose with Redesigned UI first ([4bc6e4b](https://github.com/My-Name-Is-Jeff/vitrine/commit/4bc6e4b6b3e590b0f7f13287b21c371b5160910a))
* Mod Settings lays its pages out in cards like system Settings ([bd6e585](https://github.com/My-Name-Is-Jeff/vitrine/commit/bd6e585abc937896e6e6bcf680d6f90ec141bca6))
* Mod Settings says until when the install is signed ([8ca06b9](https://github.com/My-Name-Is-Jeff/vitrine/commit/8ca06b958d34471b1916bffcc6d5d68c20fe445a))
* Mod Settings warns about another tweak or an incompatible Spotify version ([bf22f0f](https://github.com/My-Name-Is-Jeff/vitrine/commit/bf22f0f3a360ec642c58fbd3b37caa0fc3a3b597))
* Music Haptics and In the Background are separate switches with setup guidance ([a32da48](https://github.com/My-Name-Is-Jeff/vitrine/commit/a32da48826a13d21e60bd9b0eef801a6be3a198e))
* Music Haptics plays generated taps and iOS's exact recording ([abcbaed](https://github.com/My-Name-Is-Jeff/vitrine/commit/abcbaed93889910cab4ed8a9f388843118c49645))
* one font applies throughout the app under either look ([b006850](https://github.com/My-Name-Is-Jeff/vitrine/commit/b006850848d4532bfddffc97b3c21cc9282763ac))
* Pitch follows speed plays a song faster and higher together ([5c6d4c9](https://github.com/My-Name-Is-Jeff/vitrine/commit/5c6d4c9246a5cf439234d58e55673fd036c5ce36))
* QQ Music and KuGou provide lyrics for Chinese and other Asian songs ([5cee1d6](https://github.com/My-Name-Is-Jeff/vitrine/commit/5cee1d6f7ef9ff6b77269e34f973c1ad5ea1dc17))
* Romanized lyrics shows lines in other alphabets again in Latin letters ([079dccf](https://github.com/My-Name-Is-Jeff/vitrine/commit/079dccf56f5a07e227572bec0b0d54d99dffa7f4))
* save on someone else's playlist turns into download once it is saved ([aef453e](https://github.com/My-Name-Is-Jeff/vitrine/commit/aef453e8424b68ad7d43421d465d74c60c07c98c))
* Siri, Shortcuts and the Action button run Like, Karaoke and playback ([3cfbd33](https://github.com/My-Name-Is-Jeff/vitrine/commit/3cfbd33de37fddd05f0814e386214cdce0e720c6))
* Spatial voice keeps the singer in front as your head turns ([0ba2d5d](https://github.com/My-Name-Is-Jeff/vitrine/commit/0ba2d5d3ea5fa6177840ab01e3332582b9ae074b))
* Spicy Lyrics returns timed lines and translations with your own key ([6bd497d](https://github.com/My-Name-Is-Jeff/vitrine/commit/6bd497dfa5b6a62e408a0568d6f80e78ccdc1807))
* Spicy Lyrics supports publishable keys, pronunciations and linked credits ([67f7431](https://github.com/My-Name-Is-Jeff/vitrine/commit/67f74313c165009aa089bf2c4e990c61a189d3cd))
* Split tabs sets chosen tabs apart at the right end of the bar ([06d5f8b](https://github.com/My-Name-Is-Jeff/vitrine/commit/06d5f8b9402f41fbdc84190834d832095b6f7d07))
* Spotify's own sleep timer follows the fade-out choice ([f28d381](https://github.com/My-Name-Is-Jeff/vitrine/commit/f28d3817c9826c9718364a0508b39be0f4e9b48d))
* Spotify's sound can be turned down by a gain of the mod's own ([c53ee7c](https://github.com/My-Name-Is-Jeff/vitrine/commit/c53ee7c50f754d3268ca79000992755c81a53aa2))
* Switch to video can be hidden from the player, under either look ([3b39089](https://github.com/My-Name-Is-Jeff/vitrine/commit/3b390896e602e276bcb3be9eb2cff55b2a98733d))
* the ad, upsell and Premium switches return with their license credit ([d8553be](https://github.com/My-Name-Is-Jeff/vitrine/commit/d8553beaccc7f9b2f58689053b75d33ef8533956))
* the glass welcome tour offers the redesign below iOS 26 with a warning ([21d433d](https://github.com/My-Name-Is-Jeff/vitrine/commit/21d433d5f200dbc869ed790cfa8f3437d63f23bb))
* the Karaoke page shows the song, its state and live vocal levels ([3010e92](https://github.com/My-Name-Is-Jeff/vitrine/commit/3010e922b7f9e257a02b233b0bd684ede333fd20))
* the Live Activity carries the cover's color, progress and translated lyrics ([c60198e](https://github.com/My-Name-Is-Jeff/vitrine/commit/c60198ec755a9bc65fcec7644ef191ff14632f87))
* the Live Activity page shows a preview of the card and has more options ([71c4ac6](https://github.com/My-Name-Is-Jeff/vitrine/commit/71c4ac6798dc4cb3aed9b701239bc14a35444b5c))
* the Live Activity shows the cover, and its lyrics get a Translations switch and a Text size of their own ([cee7b96](https://github.com/My-Name-Is-Jeff/vitrine/commit/cee7b963d9853b9fbec433019cff271bf0f327b8))
* the lock screen accepts Canvas in its own shape and from later reports ([95ba579](https://github.com/My-Name-Is-Jeff/vitrine/commit/95ba579f5a81519836279a134813ac8812f55609))
* the lock screen animates every song even without moving artwork ([90ec0dc](https://github.com/My-Name-Is-Jeff/vitrine/commit/90ec0dcc6c99347a555a93cd2c1867d4b9852931))
* the lock screen plays Canvas or an animated album cover ([ffe92a9](https://github.com/My-Name-Is-Jeff/vitrine/commit/ffe92a948f8ee8a05d93cf00c068477a21c714d6))
* the lock screen shows each lyrics line as still or animated artwork ([cd5b5d9](https://github.com/My-Name-Is-Jeff/vitrine/commit/cd5b5d9bd311a2e5e448158c91c96882af23e2ee))
* the lyric meanings sheet is a card that can be pulled down in landscape lyrics ([1ac0eaf](https://github.com/My-Name-Is-Jeff/vitrine/commit/1ac0eaf5fd9dc7afb6c6924d53bdbd244fb4c95e))
* the Lyrics page previews its styles and opens their sliders in glass ([17e27c3](https://github.com/My-Name-Is-Jeff/vitrine/commit/17e27c3ae6dfd317d6e3cc10f7b671bb5368eeb3))
* the Now playing page has the Low Data Mode switch for animated artwork ([678e730](https://github.com/My-Name-Is-Jeff/vitrine/commit/678e730e047186cef9ed512d01382944269a0285))
* the owner's and the artist's picture sit beside their names on playlist and album pages ([91a314a](https://github.com/My-Name-Is-Jeff/vitrine/commit/91a314a67af40f73c3ea05acc33626ea58dc5310))
* the pages fade to half black under the redesign's tab bar and now playing bar ([0eb5bf1](https://github.com/My-Name-Is-Jeff/vitrine/commit/0eb5bf14ebdaeab1a61ab392f6d4c6ce8016866d))
* the Player page previews backgrounds and changes them in one tap ([5fd267c](https://github.com/My-Name-Is-Jeff/vitrine/commit/5fd267cd30313cc9c51d65844ed91e83d1c06e3f))
* the Player preview remembers the last song while nothing plays ([044d513](https://github.com/My-Name-Is-Jeff/vitrine/commit/044d51369c11a2e5c0268276d958b2d34cbe9732))
* the player's and pinned pages' more button opens the system menu ([8464e29](https://github.com/My-Name-Is-Jeff/vitrine/commit/8464e29634b39e3f9e945c89954c7611fcd713fb))
* the player's header buttons wear glass circles that press under a finger ([d5c3067](https://github.com/My-Name-Is-Jeff/vitrine/commit/d5c30674768ec35ddcf30267462755eaf59a34cc))
* the player's lyrics turn with the phone onto a landscape screen ([e1c821a](https://github.com/My-Name-Is-Jeff/vitrine/commit/e1c821a11e52ddf4c1053cf985251fdbd7fdaaae))
* the redesigned album page plays animated covers ([1bb2e71](https://github.com/My-Name-Is-Jeff/vitrine/commit/1bb2e7132ea1eaa33861fe70d9eacdc2f71c7c06))
* the redesigned artist page shows logos from Apple Music ([2e1e252](https://github.com/My-Name-Is-Jeff/vitrine/commit/2e1e25242ba46aaa734546ebc213e31002a107b7))
* the redesigned player also opens for Spotify Free accounts ([01eeba1](https://github.com/My-Name-Is-Jeff/vitrine/commit/01eeba1c803c9759647c070fb79749c6ed3333f6))
* the redesigned player offers Fluid and Animated backgrounds ([882765d](https://github.com/My-Name-Is-Jeff/vitrine/commit/882765da6bacb77ebc827fb5482321310bc715f0))
* the redesigned player's lyrics fill the screen while left alone ([60335bb](https://github.com/My-Name-Is-Jeff/vitrine/commit/60335bb9244c58024425d3c036f912b8fa521e13))
* the redesigned playlist, album and artist pages come in whole ([8667f4d](https://github.com/My-Name-Is-Jeff/vitrine/commit/8667f4ddc130fd3c5516c92af1cc7a217569823e))
* the sleep timer fades out by your choice and can stop at album end ([32f0f13](https://github.com/My-Name-Is-Jeff/vitrine/commit/32f0f13798c738a948bed5a38fa9849554ee0357))
* the sung word glows in the redesign's lyrics, more the longer it is held ([bd38aa8](https://github.com/My-Name-Is-Jeff/vitrine/commit/bd38aa8be5094cc0c3a920811e56c24ef7bf98ea))
* the tab bar and now playing card minimize together and return at a tap ([521fa9e](https://github.com/My-Name-Is-Jeff/vitrine/commit/521fa9ed72db904ea605222facc44bfb3abb72f4))
* the Tab bar page previews the bar and edits your added tabs ([59b045d](https://github.com/My-Name-Is-Jeff/vitrine/commit/59b045d014c826e7f1ac393550546ffc0511cb9e))
* Updates offers Vitrine releases and lets release builds include betas ([b9b1f5f](https://github.com/My-Name-Is-Jeff/vitrine/commit/b9b1f5fe3ccadbdcbb8405adeec9e40245ddbea8))
* Vibrations previews each tap on rings that ripple ([32e5e25](https://github.com/My-Name-Is-Jeff/vitrine/commit/32e5e25e2e10134132d85bb398a7919391fe5ef3))
* Vitrine has its own app icon ([5d86e6e](https://github.com/My-Name-Is-Jeff/vitrine/commit/5d86e6e82a61b6aa8ff83178d483277efd105c02))


### Fixes

* a local file's own cover replaces the placeholder in the player ([3d55b1b](https://github.com/My-Name-Is-Jeff/vitrine/commit/3d55b1b89bae9c2d3d585466d3e64d59dbfcd745))
* a long settings value no longer runs off the left of the screen ([c3b0975](https://github.com/My-Name-Is-Jeff/vitrine/commit/c3b097558c561237647ce5f3f33c965a17a71b85))
* a paused cover keeps its size while the redesigned player opens and closes ([c44cb24](https://github.com/My-Name-Is-Jeff/vitrine/commit/c44cb24de9ab944245fcf78807b2683fa27c5d7d))
* a redesigned playlist, album or artist page takes the cover's main color ([e0f721e](https://github.com/My-Name-Is-Jeff/vitrine/commit/e0f721eaf57c46c45e4960bdb0d6aa4a670e8e43))
* a scrub of the native player's progress bar no longer closes the player ([ec835d3](https://github.com/My-Name-Is-Jeff/vitrine/commit/ec835d3ff7a82c6eb725c5ba4d51219f50ff8298))
* a scrub of the redesigned player's progress bar no longer closes the player ([821541b](https://github.com/My-Name-Is-Jeff/vitrine/commit/821541b4fec7193cf1d167f3ac93647a55819c6c))
* a settings section whose rows all hide takes its heading and note with it ([1239d0a](https://github.com/My-Name-Is-Jeff/vitrine/commit/1239d0ab3fdadec072dc2b390151fd7541665587))
* a stuck Live Activity update no longer freezes the card ([1215958](https://github.com/My-Name-Is-Jeff/vitrine/commit/12159583b3098b2dabf3a7ec84d9ab35d4599da2))
* a tapped lyrics line glides into place at once, and lines scrolled by hand keep their room ([d66f514](https://github.com/My-Name-Is-Jeff/vitrine/commit/d66f514e943bc41923c5f828da6dcc8da2e61969))
* AirPods gestures stop listening on Cancel and hide Forget until learned ([083bbaa](https://github.com/My-Name-Is-Jeff/vitrine/commit/083bbaa0b5f3c439bab2cd00ccbeef9c96e59e34))
* album cards and the playlist recommendations heading sit on the field ([6010e39](https://github.com/My-Name-Is-Jeff/vitrine/commit/6010e3910c635524bcec8b09945bca9ef2b3c12b))
* an artist logo fades across from its name ([f40c245](https://github.com/My-Name-Is-Jeff/vitrine/commit/f40c24504d7f10a68756766a0054092d2db4a082))
* Animated artwork crosses over with the cover and holds Fluid still ([ba2c8b0](https://github.com/My-Name-Is-Jeff/vitrine/commit/ba2c8b037af9842cf7191524d221a0b8d37c70fb))
* Apple Music lookups back off and match albums without edition suffixes ([6c9ac32](https://github.com/My-Name-Is-Jeff/vitrine/commit/6c9ac32b13a0e9d67fc4981d62dc11c719ad5e81))
* each of Spotify's output units keeps its own mixer, clock and format ([8ce79fa](https://github.com/My-Name-Is-Jeff/vitrine/commit/8ce79faa275db946861e9650e56d777ed39f3e50))
* flag overrides do less work on the main thread at launch ([eca0e47](https://github.com/My-Name-Is-Jeff/vitrine/commit/eca0e476c7a3450f891d5862737ff86213b2faaa))
* Gemini fills partial translations and explains failures ([353785f](https://github.com/My-Name-Is-Jeff/vitrine/commit/353785fbb52005a9fcdfae209ee1cd2848b1d7e9))
* immersive lyrics restore controls promptly and wait for slow sources ([e96b763](https://github.com/My-Name-Is-Jeff/vitrine/commit/e96b76324923430fe22b90bc285b812cfa9a12ac))
* immersive lyrics wait for sheets and keep their clock and Karaoke mic ([eaa205f](https://github.com/My-Name-Is-Jeff/vitrine/commit/eaa205f689f5ed25ef43e74337c542f9699c8d5d))
* long Thai lyrics lines wrap between their words ([2898c0f](https://github.com/My-Name-Is-Jeff/vitrine/commit/2898c0f4a941189f6186f5ded34b6a2ee0cf4602))
* lyrics fade out above the credit and the mic instead of running under them ([701b4a1](https://github.com/My-Name-Is-Jeff/vitrine/commit/701b4a1049add726c7d03419801ab6622617ffb8))
* lyrics follow track changes while Spotify is in the background ([d859e5a](https://github.com/My-Name-Is-Jeff/vitrine/commit/d859e5a2a3fba99d2825e44c38b41a21bbf9a804))
* Lyrics groups translation and line meanings apart from Display ([40e137a](https://github.com/My-Name-Is-Jeff/vitrine/commit/40e137a0b9036aa12ad35180292060d8af29a363))
* lyrics read as whole lines and their source stays legible ([da11176](https://github.com/My-Name-Is-Jeff/vitrine/commit/da1117635490f12ec80217fc6f2cb32274e34186))
* player artwork retries failed clips, respects motion settings and stays readable ([8694230](https://github.com/My-Name-Is-Jeff/vitrine/commit/869423035933bc4625abf56aef212420c574b21b))
* settings text grows with Dynamic Type and accent controls keep their contrast ([4ec81a0](https://github.com/My-Name-Is-Jeff/vitrine/commit/4ec81a0069a8c23d38ea7a41fc373418c60fdd2d))
* settings use compact Spotify text with tiles and values only where needed ([76164b5](https://github.com/My-Name-Is-Jeff/vitrine/commit/76164b570d4d4b8cadb62ca3b0e8ba5cf3141d7a))
* speed and pitch does not pull Spotify's mixer twice after a failed render ([f0df3a8](https://github.com/My-Name-Is-Jeff/vitrine/commit/f0df3a811f1d1f3f461665f1099cf65cdb488826))
* Speed and pitch makes its unit again when the output's format changes while it runs ([0d46ab7](https://github.com/My-Name-Is-Jeff/vitrine/commit/0d46ab75ee8029bc834c41a8f76fe5af7bd5c8af))
* Speed and pitch stays out of the sleep timer and other sheets the player opens ([dde2ff5](https://github.com/My-Name-Is-Jeff/vitrine/commit/dde2ff513544de81c3bc6530e53ca76e3dc87001))
* Spotify no longer freezes after launch when EeveeSpotify is injected with its own lyrics on ([a07186b](https://github.com/My-Name-Is-Jeff/vitrine/commit/a07186be91d23727caf8e310bd74542178f94838))
* Spotify no longer hangs at launch on a settings write ([8dbfb07](https://github.com/My-Name-Is-Jeff/vitrine/commit/8dbfb07425cb9e2820924cde523b470e2f22a8e9))
* synced lyrics whose lines go back in time are read in time order ([ffd703e](https://github.com/My-Name-Is-Jeff/vitrine/commit/ffd703ebc360bfb4b428b7d76cabcd7a1ffc4c97))
* the Gemini key prompt explains sharing and the meanings sheet uses glass ([aa056fd](https://github.com/My-Name-Is-Jeff/vitrine/commit/aa056fdc1445f00c6e209c741640bf40b4127904))
* the Live Activity ends when Spotify is swiped away, and a launch ends one left over ([8157d51](https://github.com/My-Name-Is-Jeff/vitrine/commit/8157d51383fd0e56f0ce854b1b54f4b003953e78))
* the Live Activity names its controls for VoiceOver and gives the chips more room ([2299d9f](https://github.com/My-Name-Is-Jeff/vitrine/commit/2299d9f8514a810e9a66074b800cab0e4272ddec))
* the Lock screen widget page keeps only the like and dislike buttons' flag ([90ce63c](https://github.com/My-Name-Is-Jeff/vitrine/commit/90ce63cbac020f7bbfffaff2e62bc8c91e1dcdc2))
* the lock screen's progress bar no longer jumps back when lock screen lyrics let a line go ([57c099f](https://github.com/My-Name-Is-Jeff/vitrine/commit/57c099feb443883302c342de572d4c4193dfeb4b))
* the minimized bar keeps tab names whole and restores both bars at a tap ([e6141da](https://github.com/My-Name-Is-Jeff/vitrine/commit/e6141dad8c0be375644dc1a1cfbb0322d0963816))
* the Mod Settings row stays in the drawer and settings list ([396bf8f](https://github.com/My-Name-Is-Jeff/vitrine/commit/396bf8fef20b90affa5c0063fcf9fe3a34cbb982))
* the native player's cover fills the room a hidden lyric preview left ([84af91e](https://github.com/My-Name-Is-Jeff/vitrine/commit/84af91e99248c6d712312240740ee8aff5c5223b))
* the now playing bar's glass stays on the track in a Jam, and the Jam strip gets its own pane ([33289e3](https://github.com/My-Name-Is-Jeff/vitrine/commit/33289e326ae88ef55d5f2eebef56ce4c0326e83e))
* the Player preview loads the playing track's clip when the player has none ([1bbbd66](https://github.com/My-Name-Is-Jeff/vitrine/commit/1bbbd66115e24123fccc65c41101e45dd2fafd64))
* the player's device glyph stays centered and takes only its own touches ([c86b8cc](https://github.com/My-Name-Is-Jeff/vitrine/commit/c86b8ccfe490491efad317120df868f2693443d6))
* the player's more menu opens on a finger's touch and runs each pick at once ([ef03e25](https://github.com/My-Name-Is-Jeff/vitrine/commit/ef03e254777f1fdf9b02386d38c19e5964c64ba7))
* the playlist ⋯ sheet reads Mix off the curation row on screen ([7cafcb5](https://github.com/My-Name-Is-Jeff/vitrine/commit/7cafcb5f48adf1488b0db4b42251996d06ad4a96))
* the redesigned player's cover fills the room the lyric preview left ([9b4d122](https://github.com/My-Name-Is-Jeff/vitrine/commit/9b4d1225293eed539ff74195bb1ac81994a7cabe))
* the redesigned player's footer hides the "From &lt;friend&gt;" chip ([24be95e](https://github.com/My-Name-Is-Jeff/vitrine/commit/24be95ea9d42da80febf906500964300452cf0c5))

## [0.21.1](https://github.com/skopevoj/spoti.pw/compare/v0.21.0...v0.21.1) (2026-09-21)


### Features

* a replayed welcome tour brings the donate sheet too ([7ddf0bf](https://github.com/skopevoj/spoti.pw/commit/7ddf0bf93d6f45faed74b9751ece758521bbf0a8))
* offer the donate sheet after the first tour ([cb7bf69](https://github.com/skopevoj/spoti.pw/commit/cb7bf69db0d3582c8d77aaa52ac0d0c5e830190b))
* support the project on Ko-fi ([b796643](https://github.com/skopevoj/spoti.pw/commit/b796643a5220c36cd556070d6279cb5fe05d7d45))


### Fixes

* Recents with Block telemetry on, Spoof Premium with a 304, lyrics cache eviction, protobuf length overflow, Set rule types, Live Activity update order ([4b21bed](https://github.com/skopevoj/spoti.pw/commit/4b21bed034953c9786521101da9f96197f949b90))
* trim the Lyrics settings page ([76b8577](https://github.com/skopevoj/spoti.pw/commit/76b85776d1b6c4306ade9f2c84cd8039cbae4b55))
* trim the Mod Settings descriptions ([79572ae](https://github.com/skopevoj/spoti.pw/commit/79572ae06b2a606f69d8314d87d57d302e1d0999))


### Chores

* release 0.21.1 ([f864787](https://github.com/skopevoj/spoti.pw/commit/f864787a474ac6225d99bebd4e67d312e0136ab8))

## [0.21.0](https://github.com/skopevoj/spoti.pw/compare/v0.20.0...v0.21.0) (2026-09-21)


### Features

* add check update endpoint ([f2a163c](https://github.com/skopevoj/spoti.pw/commit/f2a163cde6c95fa613baeeb652ec1de19bc14236))
* line-timed lyrics light line by line, plain lyrics show unsynced ([#61](https://github.com/skopevoj/spoti.pw/issues/61)) ([fa0ae4f](https://github.com/skopevoj/spoti.pw/commit/fa0ae4f02746c6312a7fad4cbcca8aeb4b2f50a2))
* the download button shows waiting, progress and downloaded, and shuffle is white when off ([#65](https://github.com/skopevoj/spoti.pw/issues/65)) ([f8d0e43](https://github.com/skopevoj/spoti.pw/commit/f8d0e433b39a2912128a169b09f5fd82474a12f6))


### Fixes

* a navbar tab opens its page instead of "can't open this type of link" ([#66](https://github.com/skopevoj/spoti.pw/issues/66)) ([b2288b3](https://github.com/skopevoj/spoti.pw/commit/b2288b320ca635744d0d52a712efd1e1ed6cba53))
* a playlist with the Mix feature on shows its picture instead of a black header ([59b8299](https://github.com/skopevoj/spoti.pw/commit/59b82990d17f044a1b98476d0927a5f3ea1811c7))
* an artist, album or playlist opened for the first time fills its hero when the picture lands ([1eb52fb](https://github.com/skopevoj/spoti.pw/commit/1eb52fb8f546c8563d0c4fba8e39455d9fe1e99d))
* artisti skip performance optimizations ([96bad59](https://github.com/skopevoj/spoti.pw/commit/96bad59eec5dfc397c760af26e602c2cb9d1977a))
* nothing of the mod ticks against a screen that is off ([0685135](https://github.com/skopevoj/spoti.pw/commit/0685135d669fb6709105f338859c78df56c0590d))
* rename auto update ([355b087](https://github.com/skopevoj/spoti.pw/commit/355b087b85fe61eec5a5872b9d6af28257a1c9a3))
* rename built ipa from workflow ([4e0292d](https://github.com/skopevoj/spoti.pw/commit/4e0292dbd882cd1cf4fb01de56d333089beae694))
* Sort and Mix are on the ⋯ sheet the first time it opens ([def7470](https://github.com/skopevoj/spoti.pw/commit/def7470a3428ab7b6193581048ae8d6e6f33edd8))
* the ⋯ menu's Speed and pitch row is white from its first frame ([#68](https://github.com/skopevoj/spoti.pw/issues/68)) ([ee97535](https://github.com/skopevoj/spoti.pw/commit/ee97535e0e2d1308783fda2650e489751a0ec8cf))
* the library sorts again, the entity pages keep their ⋯, and a creator opens from the line that names them ([7af6610](https://github.com/skopevoj/spoti.pw/commit/7af66109391860a53779ca8f829d8c0027935392))
* the player's background follows the playing track, and moves in its colours ([#58](https://github.com/skopevoj/spoti.pw/issues/58), [#59](https://github.com/skopevoj/spoti.pw/issues/59)) ([a70fe1a](https://github.com/skopevoj/spoti.pw/commit/a70fe1a01d30ae2ca7d6d6de40deda89788011a3))
* the player's lyrics, connect and queue row sits lower ([#54](https://github.com/skopevoj/spoti.pw/issues/54)) ([7b3308a](https://github.com/skopevoj/spoti.pw/commit/7b3308a22d48f3dd025c76980fadb5de4f98b337))

## [0.20.0](https://github.com/skopevoj/spoti.pw/compare/v0.19.0...v0.20.0) (2026-09-20)


### Features

* a release newer than the build says so on its own, a few seconds after Spotify comes up ([cf29254](https://github.com/skopevoj/spoti.pw/commit/cf292542ccfcc0ef15d63d49433742d1077eb029))
* Audio effects in Mod Settings, JamesDSP's switch and a card per effect with its sliders, curve or file library ([e41002b](https://github.com/skopevoj/spoti.pw/commit/e41002b1aec18466c6aafe257b3bcfd495ce9152))
* JamesDSP's effects on everything Spotify plays, run on each buffer its output unit finishes ([546245e](https://github.com/skopevoj/spoti.pw/commit/546245ee73073009ac89da0571e4d66272a912bc))
* lyrics sung at once lit together, dots through an instrumental break, and a line's pronunciation and translation ([669a0a5](https://github.com/skopevoj/spoti.pw/commit/669a0a5dbc0ce48397f36a8c319e0e99f0e62caf))
* Spicy Lyrics as a lyrics source, matched by Spotify's track id and timed to the syllable ([1d28754](https://github.com/skopevoj/spoti.pw/commit/1d28754aa19252800627acab4e98900a0403740d))
* the redesign is offered only on iOS 26, and what does not need its glass works under both looks ([1bbfca2](https://github.com/skopevoj/spoti.pw/commit/1bbfca2235187d9dfb13bc3cf085f7b5e070cc24))
* the Updates page, the changelog of every release newer than the build, read from the repo's GitHub Releases ([bca0efe](https://github.com/skopevoj/spoti.pw/commit/bca0efeb77e55544d694f8971e7a305d0e011add))
* Vibrations settings, a strength for the controls' taps and for Music Haptics, and what Music Haptics follows ([94058a0](https://github.com/skopevoj/spoti.pw/commit/94058a06536f8ca3a21d3d7a920564b0bfc489c0))


### Fixes

* a playlist Spotify makes shows its picture again instead of a black hero ([419d9dd](https://github.com/skopevoj/spoti.pw/commit/419d9ddb41f775d377efb5610496d461106ade9e))
* lyrics in right-to-left scripts sit against the right edge and are sung from the right, on the lyrics page and in the Live Activity ([61bd8ee](https://github.com/skopevoj/spoti.pw/commit/61bd8eedc90368a1bddecbf1f54e5381de6c8af2))
* Spicy Lyrics gives its word timing now the request carries the desktop client's identity ([c3d3047](https://github.com/skopevoj/spoti.pw/commit/c3d3047fc025264ed823d9a1aa0e9a5bec41d1a6))
* Spicy Lyrics gives its word timing now the request carries the desktop client's identity ([61febbe](https://github.com/skopevoj/spoti.pw/commit/61febbec110d351efd718e1a999f1e4b6bf28dbf))
* the add to library button shows the first time an album or playlist opens ([4ae246f](https://github.com/skopevoj/spoti.pw/commit/4ae246fb58d1b8ec1fd42cdc081690090ed798c1))
* the episode page and the playlist's Recommended songs no longer paint black bands over the page colour ([2edcb6c](https://github.com/skopevoj/spoti.pw/commit/2edcb6cede3b8d1d4868d92688189a9a7082b19f))
* the library's header buttons no longer land on its title when the page first opens ([4e5c576](https://github.com/skopevoj/spoti.pw/commit/4e5c57669c12a28a654b13bd641b5ba9d67c96c7))
* the now playing bar stays clear of the tab bar on a phone with a home button and under Offline or Private Session ([927b1c6](https://github.com/skopevoj/spoti.pw/commit/927b1c6a4b9229117e66150367b9f489448b47fc))
* the tab bar, the now playing bar and the mod's glass stay dark when the phone is in light mode ([1b83288](https://github.com/skopevoj/spoti.pw/commit/1b832882485d7f1fe0d50bd005f7a706ac969f8e))

## [0.19.0](https://github.com/skopevoj/spoti.pw/compare/v0.18.0...v0.19.0) (2026-09-18)


### Features

* albums and singles get the playlist's header, the Kit's own view over Spotify's blanked column ([307ba51](https://github.com/skopevoj/spoti.pw/commit/307ba514564ff481b4f1084cc6e43b4927c34400))
* the artist page gets the playlist's and album's header and loses its videos and tab strip ([57a2833](https://github.com/skopevoj/spoti.pw/commit/57a28330325c3e8f29e44c7274db85c31d90e832))
* the player grows out of the now playing bar's card and the cover flies out of its artwork, the way the Music app opens its player ([9eebe8d](https://github.com/skopevoj/spoti.pw/commit/9eebe8d8912902c0d4d1848dcfe2ba8413ec6dcd))
* the playlist header is the redesign's own, laid out like the Music app's, fed by the page's view model ([986c35d](https://github.com/skopevoj/spoti.pw/commit/986c35d29df3e8c095b76d3ac441b7a2c1aa6577))


### Fixes

* a lyrics walk that lost a request to a failure is not kept as "no lyrics" for the session ([4814a50](https://github.com/skopevoj/spoti.pw/commit/4814a506920b9ac3595e2b1dfd202db7a941ddb0))
* the artist page opens again, with more left in Spotify's row and drawn by the redesign in the top corner ([48b7eba](https://github.com/skopevoj/spoti.pw/commit/48b7ebaaf212de1d69fe45f567b8cb938119e99a))
* the artist page's liked row, carousels and See more fade no longer paint black bands over its colour ([1349340](https://github.com/skopevoj/spoti.pw/commit/134934027f7d66eb0478551114f6093dfaa5eb50))
* the home screen widget shows what is playing again, Spotify's App Groups moved into one the re-signed IPA has ([4b63f35](https://github.com/skopevoj/spoti.pw/commit/4b63f3599eb55efccd37d0e5162dd4c13d4e355a))
* the now playing bar and the tab bar keep their glass while the player closes, live glass behind Spotify's rendered stand-ins ([f1d184d](https://github.com/skopevoj/spoti.pw/commit/f1d184d416d4b7d337af643cb10c1c7d9f207ebc))

## [0.18.0](https://github.com/skopevoj/spoti.pw/compare/v0.17.0...v0.18.0) (2026-09-18)


### Features

* add backup settings ([daaf445](https://github.com/skopevoj/spoti.pw/commit/daaf445de51e72cd54fd599b5773c6fe9bba3056))
* add live activity lyrics ([94360e9](https://github.com/skopevoj/spoti.pw/commit/94360e98f6c1b06ad96fa43fb4674ae2f84ffdc1))
* add LRCLIB as the floor under the other lyrics sources ([ab78945](https://github.com/skopevoj/spoti.pw/commit/ab78945ecc114e3057af446c9d233d3e8f54cd1b))
* add new record trees flag ([8bbdb6e](https://github.com/skopevoj/spoti.pw/commit/8bbdb6e4eb224df8a7835586848df642068450db))
* Apple Music style lyrics only in the redesign and always on there, the native karaoke copy gone, and AGENTS.md and CLAUDE.md for agents ([cc24a25](https://github.com/skopevoj/spoti.pw/commit/cc24a25e29eaee1b103ca4019747884d3b3793b3))
* block the ad card under the player and make crossfade and automix play ([55c3c60](https://github.com/skopevoj/spoti.pw/commit/55c3c60f7726e10e1e3bd3e5d0984b56c003e56a))
* declutter the album page and put its blurred cover behind the header ([f414321](https://github.com/skopevoj/spoti.pw/commit/f414321444edb8e8261429677c42560f420c93fd))
* declutter the artist page and fade its photo into a blur ([d169287](https://github.com/skopevoj/spoti.pw/commit/d1692876dcd2f7290cff6da4e5d4f46cb2560f10))
* Home's shortcut tiles hold their cover inset on a surface tinted faintly by it, instead of the stretched blur ([3de8ea1](https://github.com/skopevoj/spoti.pw/commit/3de8ea1431ebca3243c72a282108c829dfadcb71))
* lyrics from a list of sources you put in order, and the word timing CJK always had ([e0e0076](https://github.com/skopevoj/spoti.pw/commit/e0e0076609927a44f9886c4fd07554eda844a297))
* lyrics from Musixmatch, with word timing from NetEase ([f640a2f](https://github.com/skopevoj/spoti.pw/commit/f640a2fd180b557bfe79f2663ed73cdcf70b0733))
* lyrics from the sources for tracks Spotify has none for ([11e6536](https://github.com/skopevoj/spoti.pw/commit/11e6536a42f83fc5fef6eb0052aff489afbcc5a4))
* navbar hide labels ([d4ebbd0](https://github.com/skopevoj/spoti.pw/commit/d4ebbd026879ba6e3a023576004f285bcbe6ba30))
* now playing hide device ([73f07e5](https://github.com/skopevoj/spoti.pw/commit/73f07e5652f9d8226458d4e8f304dc4938d31a0a))
* one Redesigned UI switch in place of Liquid Glass UI, glowing, with what it changes behind its info button ([2f8a8b8](https://github.com/skopevoj/spoti.pw/commit/2f8a8b81b54b3056ce887c17320bad14c3fc82f9))
* open Mod Settings by holding Home on the tab bar ([cd42edf](https://github.com/skopevoj/spoti.pw/commit/cd42edf49b5331292cf0594618770686a1b0c8de))
* pick the native or the redesigned player from tabs on the Player page, and drop the artist redesign ([21df22c](https://github.com/skopevoj/spoti.pw/commit/21df22cd6bbf223b51c83fd9912f29cb8b9ce0e8))
* put the blurred cover behind the playlist header ([c3039da](https://github.com/skopevoj/spoti.pw/commit/c3039dacf3b62c199c42a51b0528ba7c81a58619))
* put the sung line in the system now playing instead of a Live Activity ([0a75065](https://github.com/skopevoj/spoti.pw/commit/0a750651b5efd31c8944f28fdbf4c70eed08c479))
* record clean view trees screen by screen, each marked with the mod's settings ([98ba047](https://github.com/skopevoj/spoti.pw/commit/98ba047a5d71b791be5676202d9d6e7805fd9726))
* redesigned Home, decluttered to music on black, and a hang sampler for FLEX builds ([7168f76](https://github.com/skopevoj/spoti.pw/commit/7168f76919b6d0ee9a595060d59e869e190838f4))
* redesigned player and artist page behind their own switches (work in progress) ([bacc0df](https://github.com/skopevoj/spoti.pw/commit/bacc0df4be3a4f62689a3a9ca72b82b0919276ed))
* redesigned Search, the Browse page down to its categories on Liquid Glass tinted by their own colour ([e18311b](https://github.com/skopevoj/spoti.pw/commit/e18311b771520312b8631397809abb44c8c6c8cf))
* releases cut by Release Please with the .deb attached, and the … ([4f6fcdd](https://github.com/skopevoj/spoti.pw/commit/4f6fcdd16c82044463c065fcb4ed18e4a9c19bb3))
* releases cut by Release Please with the .deb attached, and the Updates row asks GitHub for the latest one ([349c5cf](https://github.com/skopevoj/spoti.pw/commit/349c5cf2c338fd58e44a248b2525608a932304c6))
* smooth the karaoke word sweep and lift ([dba0bcc](https://github.com/skopevoj/spoti.pw/commit/dba0bcc20971ef62754f833a5be4612f99af231e))
* soften the iOS 27 blur band under the top bar ([b7ca59e](https://github.com/skopevoj/spoti.pw/commit/b7ca59e275d5f9d40ec01dc99e0cde5085a904b6))
* speed and pitch sliders in the redesigned player's more menu, done on Spotify's audio between its mixer and its output ([c3fccc1](https://github.com/skopevoj/spoti.pw/commit/c3fccc1040f416f9f2b9a2faad4b806de1845c83))
* split Home & Library settings into Playlists, Library, Album and Artist pages ([927ed34](https://github.com/skopevoj/spoti.pw/commit/927ed34b6980e74da1b5e004e0a68469a3cc2cac))
* sweep the lyrics card under the player word by word too ([3dab9e9](https://github.com/skopevoj/spoti.pw/commit/3dab9e9a91bdd3cf071910d24937406a5800e3cf))
* the line being sung as a Live Activity in the redesign, on the lock screen and in the Dynamic Island ([900a64a](https://github.com/skopevoj/spoti.pw/commit/900a64ae5265c2142e32f66cb950ba9f02f8324e))
* the Live Activity on a page of its own, showing the lyrics, the queue or a control menu ([01111bb](https://github.com/skopevoj/spoti.pw/commit/01111bbf858171a4e9066ae37eede197f03c8f19))
* the lyrics in the redesigned player itself, the way the Music app shows them, and the player one screen that does not scroll ([d58d811](https://github.com/skopevoj/spoti.pw/commit/d58d811e58efc87f989940c9c4816e148e9dea06))
* the redesign always black with an accent colour of its own, and a restart offered when Redesigned UI flips ([8b43d26](https://github.com/skopevoj/spoti.pw/commit/8b43d264023c83693acbb8c8570075f63307d9ed))
* the redesigned album page, the Music app's layout laid over Spotify's own, and nothing under the tracks but the album itself ([dd8f4cd](https://github.com/skopevoj/spoti.pw/commit/dd8f4cdba7c319ecb33c3dfac8670b6e6daa64e2))
* the redesigned library, one large title and no filter pills over Spotify's own list ([63b5f12](https://github.com/skopevoj/spoti.pw/commit/63b5f12fc08f853dca157a9af49591290c2b3c4d))
* the redesigned playlist page, the Music app's layout laid over Spotify's own header ([87a8cd9](https://github.com/skopevoj/spoti.pw/commit/87a8cd92192c0dbfd6f9549a155404ea610b56df))
* the Redesigned UI switch shows its rainbow while off, and its ⓘ says in two lines what each look is ([b828ce1](https://github.com/skopevoj/spoti.pw/commit/b828ce138f90faef8ef04ecf6a883031aea26c3f))
* the welcome tour as a pick between the redesign and the legacy look, with Hold Home for settings ([083395b](https://github.com/skopevoj/spoti.pw/commit/083395b050f898bdb9f6a0e74f80a44915036340))
* the welcome tour down to one page, Redesigned UI offered switched on ([9dd74bf](https://github.com/skopevoj/spoti.pw/commit/9dd74bfa43f4554efb56f65e5954deb5db5e8d4c))
* the welcome tour warns the redesign is a beta, with a link to report bugs ([83b1fd3](https://github.com/skopevoj/spoti.pw/commit/83b1fd36dcfcff4bc26b72e11cf12efc1baca8ba))
* turn the redesigned player's play glyph at the tap, and keep the Player page's shared rows above the player tabs ([53ebda6](https://github.com/skopevoj/spoti.pw/commit/53ebda6959ef47e87dd454548edbe4aac5cb35f4))
* Vibrations in the redesign, taps for the player's controls and Music Haptics played along with the song ([387533d](https://github.com/skopevoj/spoti.pw/commit/387533dcdc60b68698c8b5ae1d860f77ac0a2a1e))


### Fixes

* clean up now playing settings ([ee23334](https://github.com/skopevoj/spoti.pw/commit/ee23334271e56214628bb6d504298d4a77684ca7))
* flashing hiding components ([2a74f83](https://github.com/skopevoj/spoti.pw/commit/2a74f83c3c90acb00d05a6375cec7d7aa8cadb03))
* gather App Intents protocols with the flag Xcode 26 swiftc accepts ([4d0328a](https://github.com/skopevoj/spoti.pw/commit/4d0328aa05bda5f8d2b235392dcd0ad40f17c8a4))
* Home's shelf headings held on Spotify's own label instead of a frame ([bbaaf50](https://github.com/skopevoj/spoti.pw/commit/bbaaf501f92a19c34f390f383195e079f826b486))
* keep the karaoke fade over the lines as the page scrolls ([7f4ea5d](https://github.com/skopevoj/spoti.pw/commit/7f4ea5d66cf337b9ca35b50d466bccefec0e2f68))
* Liked Songs laid out like a playlist, its title centred, Shuffle Play in the middle with its glyph, and no blue band as it scrolls ([b203f20](https://github.com/skopevoj/spoti.pw/commit/b203f20e9cd5463a029fba7064ad40dc64c13b90))
* pipeline issue ([1dd3070](https://github.com/skopevoj/spoti.pw/commit/1dd30701146ca52f3dda44a2d38ed397f88ada61))
* pipeline makelevel ([6895a4e](https://github.com/skopevoj/spoti.pw/commit/6895a4e19f3b895dc54b67bd1d361b2393a2ffa6))
* the album page's black band under the title as it scrolled, and its field taking Spotify's colour where Spotify has one ([8dc7a7f](https://github.com/skopevoj/spoti.pw/commit/8dc7a7f0ef98d84ee00bd533d7ed1af5c2968ab3))
* the playlist's action row half arranged after opening, its buttons moved by a transform Spotify's layout leaves alone ([9dd784e](https://github.com/skopevoj/spoti.pw/commit/9dd784e11e9f242b503a16724722f200655cdbe8))
* the playlist's colour wash and play disc back over the picture after pressing Play ([8666f7b](https://github.com/skopevoj/spoti.pw/commit/8666f7b4300c6da841930c59783c267b069c540b))
* the playlist's picture stopped short of the title, and Spotify's play disc showed while the page opened ([3007e05](https://github.com/skopevoj/spoti.pw/commit/3007e0564651149508bddf90d446e0caca52b666))
* udpate makefile to support .swift ([82bb7b5](https://github.com/skopevoj/spoti.pw/commit/82bb7b54e4016a80f8915e99cf7e77d189b833c8))


### Performance

* karaoke line views for the lines in sight only, and no blur on the card ([28f2323](https://github.com/skopevoj/spoti.pw/commit/28f23235688d486c424343ca68de6a9f5999b282))
* let the player open and close smoothly with the karaoke card under it ([103cf88](https://github.com/skopevoj/spoti.pw/commit/103cf886f6f354fae0b6d02cc4000c7868a2247b))
* measure the karaoke song off the main thread and make its line views a few a frame ([9bbec02](https://github.com/skopevoj/spoti.pw/commit/9bbec027c3ca6308b7d2f09addafa61e3563d28a))
