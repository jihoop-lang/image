# image 0.4.0

[사용 설명서](https://jihoop-lang.github.io/image/ko/) · [English](README.md) · [공개 API](mod.jhp) · [예제](examples/info.jhp) · [테스트 계획](tests/main.jhp)

Jihoop으로 이미지 파일을 RGBA8 픽셀로 읽고 PNG로 저장합니다. 의존 패키지는 Jihoop으로 만든
[compress](https://github.com/jihoop-lang/compress) 하나입니다.
창이나 GPU, 시스템 이미지 코덱 없이 동작합니다.

## 프로젝트에 추가하기

Git과 [Jihoop 0.30.0](https://jihoop-lang.github.io/jihoop/#install) 이상을 준비하세요.
`project.jhp`이 있는 디렉터리에서 다음 명령을 실행하세요.

```sh
jihoop tool search image
jihoop add image
```

짧은 이름은 `jihoop add image git https://github.com/jihoop-lang/image.git branch main`과
같이 `main` 브랜치를 선택합니다. `project.jhp`와 `jihoop.lock`을 함께 커밋하세요.

## 이미지 읽기

```jihoop
import image
import std.io { print_int, println }

fn main(argc: i64, argv: **u8) -> i64 {
    if argc != 2 { return 1 }
    let b = image.load(argv[1])
    if b == null { return 2 }
    print_int(b.width)
    println(" pixels wide")
    image.free(b)
    0
}
```

메모리 버퍼는 `image.decode(data, bytes)`로 읽습니다. 두 함수 모두 내용으로
형식을 판별해 새 `*image.Bitmap`을 반환하고 실패하면 `null`을 반환합니다.
호출 직후 입력 버퍼를 해제해도 됩니다. `b.pixels`에는 왼쪽 위부터 행 단위로
`b.width * b.height * 4`바이트가 빈틈없이 들어 있습니다. RGB 값에 알파를
미리 곱하지 않습니다. 사용한 뒤 `image.free(b)`를 한 번 호출하세요.

픽셀 수를 제한하려면 파일에는 `image.load_limited(path, max_pixels)`를,
메모리 버퍼에는 `image.decode_limited(data, bytes, max_pixels)`를 사용하세요.
디코더가 래스터를 할당하거나 이미지 데이터를 풀기 전에 면적을 검사합니다.
예를 들어 640 × 480 이미지를 읽으려면 307,200픽셀 이상을 허용해야 합니다.
한도가 작으면 `null`을 반환합니다. 입력 크기와 가로·세로 제한도 그대로 적용됩니다.

## 사진 방향 맞추기

사진을 화면에 표시할 때는 `image.load_oriented(path, max_pixels)`나
`image.decode_oriented(data, bytes, max_pixels)`를 사용하세요.
JPEG, PNG, 무손실 WebP의 EXIF 방향을 적용한 비트맵을 반환합니다.
예를 들어 19 × 17 사진을
시계 방향으로 90도 돌리라는 정보가 있으면 17 × 19로 읽습니다.
두 방향 모두 323픽셀이면 충분합니다. 저장된 픽셀 순서가 필요하면 기존의
`load`나 `decode`를 사용하세요.

GIF도 재생하는 뷰어라면 `image.open_oriented(path, max_pixels)`나
`image.open_bytes_oriented(data, bytes, max_pixels)`를 사용하세요.
크기는 `s.current`에서 읽고, 다 쓰면 `image.close(s)`를 호출합니다.
GIF의 재생 간격과 프레임 순서는 그대로 유지됩니다.

직접 찍은 사진으로 방향을 적용하기 전후의 크기를 비교해 보세요.

```sh
jihoop run examples/info.jhp -- photo.jpg
jihoop run examples/info.jhp -- --oriented photo.jpg
```

## GIF 재생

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

재생할 파일에는 `image.open_limited(path, max_pixels)`를, 메모리 버퍼에는
`image.open_bytes(data, bytes, max_pixels)`를 사용하세요. GIF의 한 프레임이
몇 픽셀만 바꾸더라도 논리 화면 전체의 픽셀 수를 검사합니다. 두 함수 모두
실패하면 `null`을 반환합니다. `open_bytes` 호출 직후 입력 버퍼를 해제해도 됩니다.
기본 함수 `open`의 한도는 `image.MAX_PIXELS`입니다.
`jihoop test codecs/files codecs/memory`로 확인할 수 있습니다.

캐시 용량을 계산할 때는 비트맵 크기인 `s.current.width * s.current.height * 4`
바이트에 `image.working_bytes(s)`를 더하세요. 이 함수는 재생에 필요한 GIF
원본과 프레임 정보, 작업 버퍼의 크기를 반환합니다. 정지 이미지에서는 0입니다.
할당기의 부가 비용과 호출자가 올린 텍스처는 따로 계산하세요.

## PNG로 저장하기

`image.encode_png(arena, bitmap)`으로 한 프레임을 인코딩할 수 있습니다.
결과 바이트는 전달한 아레나에 속하며 원본 비트맵은 그대로 유지됩니다.
완전히 투명한 픽셀의 색을 포함해 RGBA 바이트를 모두 보존합니다.
전체 예제와 오류 처리 방법은 [프레임 저장하기](docs/ko/bitmap.md#프레임-저장하기)를 참고하세요.

이 저장소에서 예제 WebP를 새 파일로 변환해 보세요.

```sh
jihoop build convert
out/to-png tests/data/rgba.webp out/converted.png
```

[변환기](examples/to_png.jhp)는 GIF의 첫 프레임을 사용하며 기존 파일을
덮어쓰지 않습니다.

## 검사된 Jihoop 코드로 QOI 디코딩하기

[네이티브 디코더](src/qoi.jhp)는 [qoi.jihoop](qoi.jihoop)에서 `pixelOffset`과
`runLength`를 가져옵니다. 두 디코더가 같은 코드로 캐시 위치와 반복 횟수를
계산합니다. 검사된 모듈은 QOI의 여섯 가지 명령을
모두 디코딩합니다. `decodeQoi(&mut input, maxPixels)`는 `State`와 `Alloc`
효과만 사용하며 `Option(Bitmap)`을 반환합니다. 성공하면 `width`, `height`,
`pixels`로 크기와 픽셀을 읽습니다. `pixels`는 널 바이트도 보존하는 독립된
RGBA8 문자열입니다. 디코더는 압축 데이터 구간을 복사 없이 빌리고 크기와
픽셀 한도를 검사한 뒤 버퍼 하나를 할당합니다. `splitAt`으로 처음 256바이트를
색상 캐시에, 나머지를 픽셀 출력에 빌려줍니다. 캐시에 값을 쓸 때 출력 영역을
침범할 수 없습니다.

[명령](examples/qoi.jihoop)은 RGBA8 원본 바이트를 표준 출력에 씁니다.
새 파일로 출력을 보내세요. 아래 예제는 16바이트를 생성합니다. 한도를
3으로 낮추면 픽셀을 출력하지 않고 종료 코드 2를 반환합니다.

```sh
jihoop build checked_qoi --offline -O3
out/checked-qoi tests/data/rgba.qoi 4 > out/sample.rgba
jihoop test --offline -O3 checked
```

명령의 기본 한도는 307,200픽셀입니다. 파일 읽기 한도는 16MiB이며 메모리
디코더는 기존처럼 입력 64MiB, 가로·세로 각각 8192픽셀까지 허용합니다.
색상 차분을 적용해도 알파 값이 유지되고 각 명령은 최대 62픽셀을 출력하며
캐시 오프셋은 항상 0부터 252 사이의 4의 배수라는 세 명제를 빌드 후
별도로 검증할 수 있습니다.

```sh
jihoop check --offline --cubical-proof out/qoi.jcube qoi.jihoop
jihoop check --offline --cubical-goals out/qoi.jgoals qoi.jihoop
jproof out/qoi.jcube out/qoi.jgoals
```

## 지원 형식

| 입력 | 읽을 수 있는 범위 |
| --- | --- |
| PNG | 회색조, RGB, 팔레트, 알파와 tRNS, 1·2·4비트 및 16비트 샘플, Adam7 인터레이스 |
| JPEG | 8비트 허프먼 순차·프로그레시브 스캔, 재시작 마커, 회색조, RGB, YCbCr, CMYK, YCCK |
| BMP | 40바이트 이상 Windows DIB 헤더, 무압축 1·4·8·16·24·32비트, RLE4·RLE8 팔레트, 16·32비트 채널 마스크 |
| QOI | RGB와 RGBA |
| GIF | 애니메이션, 지역·전역 팔레트, 투명도, 인터레이스 |
| WebP | 정지 무손실 VP8L, 접두 코드 그룹 최대 4096개 |

입력은 최대 64 MiB이며 가로와 세로는 각각 8192픽셀까지 허용합니다.
기본 함수는 저장된 방향을 유지합니다. 방향을 맞추는 함수는 EXIF의
반전과 회전을 적용합니다. ICC 프로파일과 감마 보정은 지원하지 않습니다.
JPEG는 반올림과 색차 보간 방식에 따라 픽셀 값이 조금씩 달라질 수
있습니다. 손실 WebP와 애니메이션 WebP, AVIF는 지원하지 않습니다.

## 변경 사항 확인

저장소에서 너비와 높이를 출력하는 예제를 빌드하세요. 이웃 저장소에서
의존성을 가져오려면 `jihoop fetch --local compress ../compress`를 사용하세요.

```sh
jihoop fetch
jihoop run examples/info.jhp -- tests/data/rgba.png
jihoop run examples/pixel.jhp -- tests/data/rgba.png
```

리눅스 x86-64와 AArch64, Apple Silicon을 쓰는 macOS, Windows x64에서
`2 pixels wide`와 `2 pixels high`가 출력됩니다. WASI Preview 1에서 파일을
읽을 때는 예제 이미지가 들어 있는 디렉터리를 미리 열어 두세요.
이미 메모리에 있는 데이터에는 `image.decode`나 `image.open_bytes`를 사용하세요.

[픽셀 예제](examples/pixel.jhp)는 한도를 307,200픽셀로 정한 뒤 오른쪽 위
픽셀을 읽고 `RGBA 0 255 0 128`을 출력합니다. 반투명해도 초록색 값은
255입니다. 한도를 3픽셀로 바꾼 다음 4픽셀로 바꿔 결과를 비교해 보세요.

압축된 BMP는 `jihoop run examples/pixel.jhp -- tests/data/rle4.bmp`로
읽어 보세요. 오른쪽 위 픽셀은 파란색(`RGBA 0 0 255 255`)입니다.
`jihoop test bmp`로 [두 가지 압축 형식](docs/ko/formats.md#압축된-bmp)을 확인하세요.

`jihoop test examples/info examples/pixel encode/convert`로 예제를 확인하세요.
`jihoop test targets/cross`로 다섯 대상의 실행 파일
형식을 확인할 수 있습니다.

`jihoop -C image test --list`와 `jihoop -C image test --show codecs/scans`로
테스트를 살펴보세요. `jihoop -C image test decoder/prefixes codecs/png codecs/scans`로
잘린 입력, 투명도, JPEG 재시작을 확인합니다. gui에서 의존성을 갱신한 뒤
`jihoop -C gui test images/files`로 Vulkan 렌더링 결과도 검사하세요.

VP8L 구현은 [WebP 무손실 비트스트림 명세](https://developers.google.com/speed/webp/docs/webp_lossless_bitstream_specification)를 따릅니다.
