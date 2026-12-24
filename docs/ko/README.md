# image

창이나 GPU 없이 파일과 메모리에서 이미지를 읽어 RGBA 픽셀로 변환하세요.

- [PNG 읽기](start.md)
- [예제 보기](#예제)

## 가이드

- [픽셀 읽기](bitmap.md) ![](@/jihoop/picture.svg) 비트맵에서 좌표로 픽셀을 찾고 사용한 버퍼를 해제합니다.
- [GIF 재생](playback.md) ![](@/jihoop/film.svg) 프레임 대기 시간과 반복 횟수를 반영하고 필요한 메모리를 계산합니다.
- [지원 형식과 제한](formats.md) ![](@/jihoop/folder.svg) PNG, JPEG, BMP, QOI, GIF와 무손실 WebP에서 읽을 수 있는 범위를 확인합니다.

## 예제

예제 PNG에는 픽셀이 네 개 있습니다. 두 번째와 세 번째 픽셀에서 알파 값에 따라 색이 어떻게 보이는지 비교하세요.

### 픽셀 네 개

![네 픽셀의 색과 RGBA 값](@/pixels.svg)

파란색 픽셀의 알파는 0이지만 파란색 채널 값은 255입니다. [픽셀 읽기 →](bitmap.md)

### 파일 읽기

```jihoop
let b = image.load("tests/data/rgba.png")
if b == null { return 1 }
let alpha = b.pixels[7]
image.free(b)
return alpha as i64
```

image 저장소의 예제 파일에서 두 번째 픽셀의 알파는 128입니다. [픽셀 읽기 →](bitmap.md)

### 픽셀 수 제한

```jihoop
let max_pixels = 640 * 480
let b = image.decode_limited(data, bytes, max_pixels)
if b == null { return 1 }
image.free(b)
```

640 × 480은 307,200픽셀입니다. RGBA8로 1,228,800바이트가 필요합니다. [지원 형식과 제한 →](formats.md)

## 참고 자료

- [문제 해결](troubleshooting.md) 디코딩 실패와 첫 프레임에서 멈춘 GIF를 확인합니다.
- [gui](https://jihoop-lang.github.io/gui/ko/) 디코딩한 이미지를 창에 맞춰 그립니다.
- [compress](https://jihoop-lang.github.io/compress/ko/) PNG 내부의 압축 스트림을 풉니다.
- [GitHub ↗](https://github.com/jihoop-lang/image) image 소스 코드와 예제, 테스트 계획을 살펴보세요.
