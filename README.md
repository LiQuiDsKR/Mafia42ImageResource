# Mafia42ImageResource

재형닷컴(MafiaSupportWeb)이 서빙하는 마피아42 아이템/UI 이미지.

- 경로는 앱 에셋 경로 그대로다 (예: `item/frame/frame_cctv.webp`).
- 서버는 배포할 때 이 저장소를 `static/images/assets/` 에 받아 `/asset/<경로>` 로 서빙한다.
- 손으로 고치지 말고 MafiaSupportWeb 의 `tools/assets/export_asset_repo.py` 로 다시 만든다.
- `manifest.json` 은 들어 있는 파일 목록이다.
