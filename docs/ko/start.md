# PNG 크기와 픽셀 확인하기

image 저장소에서 Jihoop과 jbuild로 예제를 만듭니다. 첫 명령은 잠금 파일에 지정된 compress를 받습니다.

## 결과 확인

```sh
jihoop fetch
jbuild build
out/info tests/data/rgba.png
```

가로와 세로가 각각 2픽셀이면 정상입니다. 행 사이에 여백이 없으므로 총 16바이트입니다. 프로그램에서는 `image.load(path)`가 null인지 확인한 뒤 `b.pixels`를 읽고 `image.free(b)`를 한 번 호출합니다. 메모리에는 `image.decode(data, bytes)`를 쓰세요.

![예제의 네 픽셀과 RGBA 바이트](@/pixels.svg)

[문제 해결](troubleshooting.md)
