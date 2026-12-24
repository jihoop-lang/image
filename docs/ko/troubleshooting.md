# 문제 해결

## decode_limited가 null을 반환할 때

픽셀 한도를 확인하세요. 640 × 480 이미지는 307,200픽셀이 필요하며 입력 크기와 각 축의 제한도 적용됩니다. 확장자를 바꿔도 인코딩은 그대로입니다.

## GIF가 첫 프레임에서 멈출 때

`image.open(path)`의 결과가 null인지 확인하고 `s.current`를 표시합니다. `s.has_next`가 참이면 `s.delay_ms`밀리초 후 `image.advance(s)`를 호출하고 실패하면 중단합니다. 비트맵은 시퀀스가 소유하므로 `image.close(s)`로 함께 해제합니다.

[PNG 크기와 픽셀 확인하기](start.md) · [참고 문서](https://github.com/jihoop-lang/image/blob/main/README.ko.md)
