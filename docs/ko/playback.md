# GIF 프레임 재생하기

`image.load`와 `image.decode`는 첫 프레임을 반환합니다. 재생하려면
`image.open(path)`의 결과가 null인지 확인하고 빌려 온 비트맵 `s.current`를
그리세요. `s.has_next`가 참인 동안 `s.delay_ms`밀리초를 기다린 뒤
`image.advance(s)`를 호출합니다. 다음 프레임이 있는데도 거짓을 반환하면
디코딩 오류입니다. 픽셀을 보관하려면 다음 프레임으로 넘어가기 전에
복사하세요. 마지막에 `image.close(s)`를 한 번 호출합니다. 빌려 온 비트맵을
따로 해제하지 마세요.

논리 화면 하나를 유지하고 필요할 때 이전 영역을 복원할 버퍼를 사용합니다.
GIF 프레임 처리 방식과 Netscape 반복 횟수, 무한 반복을 지원합니다. 프레임은
최대 65,536개이며 정지 이미지에는 다음 프레임이 없습니다.

## 메모리에서 재생

메모리 버퍼를 재생할 때는
`image.open_bytes(data, bytes, max_pixels)`를 사용하세요. GIF는 논리 화면의
픽셀 수로 검사합니다. `image.MAX_PIXELS`를 지정하면 `open`과 같은 한도를
적용합니다. 두 메모리 API 모두 실패하면 null을 반환하며 호출 직후 원본을
해제해도 됩니다. `jbuild test codecs/memory`로 확인할 수 있습니다.

## 캐시 용량 계산

캐시 용량을 계산할 때는 비트맵 크기인 `s.current.width * s.current.height * 4`
바이트에 `image.working_bytes(s)`를 더하세요. 이 함수는 재생에 필요한 GIF
원본과 프레임 정보, 작업 버퍼의 크기를 반환합니다. 정지 이미지에서는 0입니다.
할당기의 부가 비용과 호출자가 올린 텍스처는 따로 계산하세요.

## 뷰어 연결

[gui 뷰어](https://jihoop-lang.github.io/gui/ko/images/)는 단조 시계로 밀리초를 잽니다. gui 저장소의 `tests/data/first.gif`를 열어 보세요. 탭을 숨긴 동안에는 프레임 갱신을 멈출 수 있습니다.
