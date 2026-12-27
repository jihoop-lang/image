# PNG 크기와 픽셀 확인하기

프로젝트에 라이브러리를 추가하려면 [jihoop add image](bitmap.md)를 사용하세요.
예제를 실행하려면 image 저장소와 [Jihoop main 브랜치](https://github.com/jihoop-lang/jihoop/tree/main)에서
빌드한 컴파일러가 필요합니다. 첫 명령은 잠금 파일에 지정된 compress를 받습니다.

## 결과 확인

```sh
jihoop fetch
jihoop run examples/info.jhp -- tests/data/rgba.png
jihoop run examples/pixel.jhp -- tests/data/rgba.png
```

가로와 세로가 각각 2픽셀이면 정상입니다. 행 사이에 여백이 없으므로 총 16바이트입니다. 프로그램에서는 `image.load(path)`가 null인지 확인한 뒤 `b.pixels`를 읽고 `image.free(b)`를 한 번 호출합니다. 메모리에는 `image.decode(data, bytes)`를 쓰세요.

두 번째 예제는 오른쪽 위 픽셀을 읽고 `RGBA 0 255 0 128`을 출력합니다.
`examples/pixel.jhp`에서 `640 * 480`을 `3`으로 바꾼 다음 `4`로 바꿔 보세요.
2 × 2 이미지에는 정확히 4픽셀이 필요합니다. 한도가 작으면
`image.load_limited`가 `null`을 반환합니다.

![예제의 네 픽셀과 RGBA 바이트](@/pixels.svg)

[문제 해결](troubleshooting.md)
