[대문 사이트(index.html) 배경 영상 & 사운드 폴더 안내]

이 폴더(media/)에 아래 파일명으로 영상과 사운드 파일을 넣고 GitHub 저장소에 업로드하면,
대문 사이트(index.html) 접속 시 자동으로 인식되어 작동합니다.

1. 배경 영상 (둘 중 하나만 넣어도 자동 인식)
   - media/portal-bg.mp4   (가장 호환성이 높은 H.264 MP4 권장)
   - media/portal-bg.webm  (고화질·저용량 WebM, 있으면 우선 로드)
   - (선택) media/portal-poster.jpg 또는 .png : 영상이 로딩되기 전 첫 프레임으로 보여줄 정지 이미지

2. 배경 사운드 / BGM (선택 사항)
   - media/portal-bgm.mp3  (또는 portal-bgm.ogg / portal-bgm.m4a)
   - ※ 별도 portal-bgm.mp3 파일을 넣지 않아도, portal-bg.mp4 영상 자체에 소리가 들어 있다면
     상단 [사운드 OFF / ON] 버튼을 눌렀을 때 영상의 자체 사운드가 재생됩니다!
   - ※ 반대로 10~20초짜리 짧은 루프 배경 영상과 2~3분짜리 긴 BGM을 따로 끊김 없이 틀고 싶을 때는
     portal-bg.mp4와 portal-bgm.mp3를 둘 다 넣어 주세요. (자동으로 portal-bgm.mp3가 우선 재생됩니다.)

3. GitHub 업로드 시 용량 팁
   - GitHub 웹 브라우저에서 드래그 앤 드롭으로 파일을 올릴 때는 보통 파일당 25MB 제한이 적용됩니다.
   - 배경 영상은 720p~1080p, 15~30초 루프 기준 5MB~20MB 이내로 압축하면 로딩도 빠르고 웹 업로드도 원활합니다.
