1. 원본 동영상 출처 : https://youtu.be/pE45jymAc4E?si=qCMROTBW7UDwhFHO


2. 주의사항
   
전체를 따라한건 아니고

비서 캐릭터와 대화하는 정도입니다.

테스트 해본거는 사람이 질문을 텍스트로 입력하면

TTS는 ms Edge 자연음성과 Live2D 샘플 캐릭터가 opencode로 부터 응답이 오면

읽어주는 정도입니다.

Live2D 와 TTS는 인터넷이 연결되어 있어야 작동된다고 muse.ai 가 알려줬어요.

Live2D 샘플은 상업용으로는 사용할수 없는걸로 muse.ai 가 알려줬어요.


3. 최초 Lumi ai 비서 설치법

(1) pc에 OpenCode 가 설치되어 있다고 가정합니다.

   Opencode 버전 : v2.3.2

(2) opencode-lumi-secretary-v2.3.2-r10.zip 파일을 다운로드 받아서 압축을 풀어요.

(3) 압축을 푼 폴더에서 PowerShell로 플러그인을 설치합니다. 아래 명령어 로

   .\install-plugin-windows.ps1

(4) 압축을 푼 폴더에서 PowerShell 창에서 아래 명령어 실행하면 ms edge 자연음성 TTS 사용이 가능합니다.

   powershell -ExecutionPolicy Bypass -File .\install-voice-windows.ps1

(5) 압축을 푼 폴더에서 PowerShell 창에서 .\start-lumi.bat을 실행하면 브라우저에 http://127.0.0.1:8765 대시보드가 열립니다.

(6) 만일 웹페이지에서 질문을 했는데 opencode에서 답변을 안해주면 새 파워셀 창을 띄워서 아래 명령어들을 실행해줍니다.

opencode plugin list

opencode service restart

opencode plugin list


4. 필요할때마다 사용하려면
 3-(5) 를 실행하고 opencode 응답이 없으면 3-(6) 까지 실행하면 됩니다.

5. 화면 녹화 기능 추가

   이 기능을 사용하려면 pc에 ffmpeg 라이브러리가 설치되어 있거나 설치해야 가능합니다.
   

[ 이미지 클릭하면 youtube 동영상으로 이동 ]

[![Video Label](http://img.youtube.com/vi/4wMHURpzKG4/0.jpg)](https://youtu.be/4wMHURpzKG4)


[ 구버전 스크린 캡쳐 ]

<img src = 'https://github.com/sigmak/museLumi/blob/main/images/GIF%202026-12-15%2001-40-46.gif' />
