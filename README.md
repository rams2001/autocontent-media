# autocontent-media

AutoContent 인스타 카드뉴스 임시 이미지 호스팅 저장소 — 주 1회 Google Drive 백업 후 정리됨

인스타그램 Graph API 는 이미지를 **공개 URL** 에서 직접 내려받기 때문에, 맥북에서 만든
카드뉴스 이미지를 잠깐 공개해 두는 창고로 씁니다. 비공개 저장소 `rams2001/Autocontent`
에서 발행할 때 `{날짜}_{트랙}/` 폴더로 이미지가 자동 커밋·푸시됩니다.

## 폴더 규칙

```
2026-12-06_cardnews/   01.png ~ 10.png  (work/2026-12-06_cardnews/ 와 같은 이름)
2026-12-07_reels/      ...
```

## 이미지 주소

```
https://raw.githubusercontent.com/rams2001/autocontent-media/main/2026-12-06_cardnews/01.png
```

## 정리

- 일회성 공개 창고입니다. 발행이 끝난 폴더는 주 1회 Google Drive 로 백업한 뒤 지웁니다.
- 이 저장소에는 토큰·캡션 원문 같은 비밀값을 올리지 않습니다. 이미지 파일만 둡니다.
- 사람이 직접 편집하지 않습니다. `scripts/upload_media_github.py` (또는
  `scripts/publish_instagram.py --upload-media`) 가 폴더를 만들고 커밋합니다.
