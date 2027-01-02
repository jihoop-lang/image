# 비트맵 픽셀 읽기

## 패키지 설치

Git과 [Jihoop main](https://github.com/jihoop-lang/jihoop/tree/main)을 준비하세요.
`project.jhp`이 있는 디렉터리에서 다음 명령을 실행하세요.

```sh
jihoop tool search image
jihoop add image
```

짧은 이름은 `jihoop add image git https://github.com/jihoop-lang/image.git branch main`과
같이 `main` 브랜치를 선택합니다. `project.jhp`를 커밋하세요. `jihoop fetch`로 `main`을 갱신할 수 있습니다.

## 이미지 읽기와 해제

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

## 좌표로 픽셀 찾기

[예제 PNG](@/rgba.png)를 받거나 `tests/data/rgba.png`를 여세요. 비트맵 안의 좌표에서 빨간색은 `4 * (y * b.width + x)` 위치에 있습니다. 여기에 1, 2, 3을 더하면 각각 초록색, 파란색, 알파 값의 위치입니다. (1, 0)의 알파 값은 오프셋 7에서 읽습니다. 알파는 128이고 초록색은 255로 유지됩니다.

![RGBA8](@/pixels.svg)

## 프레임 저장하기

`image.load`로 읽은 비트맵이나 `s.current`처럼 빌린 프레임을
`image.encode_png(a, b)`에 전달하세요. 결과는 `a`에 속한
`*std.arena.Buffer`입니다. PNG를 쓰기 전에 원본 비트맵을 해제하거나
다음 프레임으로 넘어가도 됩니다. 아레나는 쓰기가 끝난 뒤에 해제하세요.

```jihoop
import image
import std.arena as mem
import std.file

fn main(argc: i64, argv: **u8) -> i64 {
    if argc != 3 { return 1 }
    let b = image.load(argv[1])
    if b == null { return 2 }
    let a = mem.arena()
    let png = image.encode_png(a, b)
    image.free(b)
    let saved = png != null && file.write_new(argv[2], png.data, png.len)
    mem.release(a)
    if saved { 0 } else { 3 }
}
```

비트맵이나 픽셀이 없거나 크기가 유효하지 않거나 인코딩한 파일이 64 MiB를
넘으면 `encode_png`는 `null`을 반환합니다. 비트맵을 직접 구성할 때는
최소 `width * height * 4`바이트를 읽을 수 있는 RGBA8 버퍼를 전달하세요.
`file.write_new`는 기존 파일을 덮어쓰지 않습니다.

이 저장소에서 변환기로 GIF의 첫 프레임을 저장해 보세요.

```sh
jihoop build convert
out/to-png tests/data/dispose.gif out/first.png
jihoop run examples/info.jhp -- out/first.png
```
