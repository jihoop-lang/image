# 비트맵 픽셀 읽기

## 패키지 설치

Git과 [Jihoop main 브랜치](https://github.com/jihoop-lang/jihoop/tree/main)에서
빌드한 컴파일러를 준비하세요. 카탈로그는 `v0.19.0` 이후에 추가됐습니다.
`project.jhp`이 있는 디렉터리에서 다음 명령을 실행하세요.

```sh
jihoop tool search image
jihoop add image
```

짧은 이름은 `jihoop add image git https://github.com/jihoop-lang/image.git branch main`과
같이 `main` 브랜치를 선택합니다. image 0.2.2와 의존성인 compress 0.1.2를
가져오려면 `jihoop add image git https://github.com/jihoop-lang/image.git tag v0.2.2`를
사용하세요. `project.jhp`와 `jihoop.lock`을 함께 커밋하세요.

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

## 좌표로 픽셀 찾기

[예제 PNG](@/rgba.png)를 받거나 `tests/data/rgba.png`를 여세요. 비트맵 안의 좌표에서 빨간색은 `4 * (y * b.width + x)` 위치에 있습니다. 여기에 1, 2, 3을 더하면 각각 초록색, 파란색, 알파 값의 위치입니다. (1, 0)의 알파 값은 오프셋 7에서 읽습니다. 알파는 128이고 초록색은 255로 유지됩니다.

![RGBA8](@/pixels.svg)
