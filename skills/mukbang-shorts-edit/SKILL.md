---
name: mukbang-shorts-edit
description: 내 PC(Windows)의 Claude Code에서 먹방 촬영 원본을 쇼츠·릴스 스타일(1080x1920 점프컷, 자막·BGM 없음)로 원본화질 자동 컷편집할 때 사용. 클라우드가 아닌 로컬 실행용.
---

# 먹방 쇼츠 자동 컷편집 (Windows 로컬 / Claude Code)

사용자 PC에서 직접 실행한다. 파일을 나누거나 압축할 필요가 없다. **원본 파일 하나를 그대로 쓰고, 결과는 같은 폴더에 원본화질로 저장**한다. 아래는 검증된 경로다. 순서를 그대로 따르고 새 방법을 시험하지 않는다.

## 기본 스타일 (바꾸고 싶으면 이 부분만 수정)
- 출력 1080x1920, 59.94fps(`fps=60000/1001`), H.264 고화질(crf 16 또는 NVENC cq 18)
- 길이 50~70초, 컷 1~3초 점프컷. 컷 수는 영상마다 달라도 된다.
- **자막 없음. BGM 없음.**
- 구도: 얼굴 위, 음식 아래가 꽉 차게(머리 윗부분은 살짝 잘려도 됨)
- 소리 -11.5 LUFS, 피크 -1 dBTP / 색은 살짝 따뜻하고 선명하게
- 결과 파일명: `<원본이름>_편집본.mp4` (원본과 같은 폴더)

## 환경 규칙 (윈도우)
- 셸 명령은 짧게, 복잡한 로직은 **전부 Python 스크립트로** 작성하고 ffmpeg는 `subprocess.run([...])` 리스트 인자로 호출한다(한글 경로·따옴표 문제 방지).
- 작업 폴더: 원본 폴더 안 `_work\`. 끝나면 사용자에게 묻고 지운다(분석 파일은 수정 요청에 재사용 가능).
- 폰트(drawtext): `fontfile='C\:/Windows/Fonts/arialbd.ttf'` (콜론 이스케이프 필수)
- 긴 ffmpeg 작업은 백그라운드로 돌리고 로그 파일로 진행을 확인한다. 도구 타임아웃에 걸리지 않게.
- 프로세스 종료는 PID로만(`taskkill /PID n /F`). 이름 패턴으로 일괄 종료하지 않는다.

## 0. 준비 점검 (처음 한 번만 오래 걸림)
```
ffmpeg -version
python --version
ffmpeg -hide_banner -encoders | findstr nvenc
```
- ffmpeg 없으면: `winget install Gyan.FFmpeg` 후 새 터미널.
- Python 없으면: `winget install Python.Python.3.12` 후 새 터미널.
- 패키지: `python -m pip install numpy pillow faster-whisper sherpa-onnx`
- **h264_nvenc가 보이면 NVIDIA 그래픽카드 인코딩 사용**(훨씬 빠름): `-c:v h264_nvenc -preset p5 -rc vbr -cq 18 -b:v 0`. 없으면 `-c:v libx264 -preset medium -crf 16`.
- 음성인식 모델(최초 1회, 약 1GB) — `%USERPROFILE%\.mukbang_models\`에 둔다. 이미 있으면 건너뛴다.
```python
# setup_models.py
import os, urllib.request, tarfile
d=os.path.expanduser('~/.mukbang_models'); os.makedirs(d,exist_ok=True)
name='sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17'
if not os.path.exists(os.path.join(d,name)):
    f=os.path.join(d,'sv.tar.bz2')
    urllib.request.urlretrieve(f'https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/{name}.tar.bz2',f)
    tarfile.open(f).extractall(d); os.remove(f)
```

## 1. 시작
1. 폴더의 원본 영상 확인(분할본 말고 원본 하나). `ffprobe`로 해상도·fps·길이 확인.
2. 원본은 세로 촬영이 옆으로 누운 1920x1080인 경우가 많다 → `transpose=1`(시계방향). 프레임 1장을 뽑아 방향을 확인한다(이미 세로면 회전 없음).
3. 할 일 목록 4단계(분석 / 컷 설계 / 렌더 / 검수).

## 2. 분석 (세 가지를 동시에 백그라운드로)
**a. 오디오 + 음성 구간 + 대사**
```
ffmpeg -v error -y -i <원본> -vn -ac 1 -ar 16000 _work/full16k.wav
```
```python
# speech.py → _work/vad.json, _work/speech.json
import numpy as np, wave, json, os, sherpa_onnx
from faster_whisper.vad import get_speech_timestamps, VadOptions
w=wave.open('_work/full16k.wav'); a=np.frombuffer(w.readframes(w.getnframes()),np.int16).astype(np.float32)/32768
ts=get_speech_timestamps(a,VadOptions(threshold=0.5,min_silence_duration_ms=300,speech_pad_ms=100))
seg=[(round(t['start']/16000,2),round(t['end']/16000,2)) for t in ts]; json.dump(seg,open('_work/vad.json','w'))
M=os.path.expanduser('~/.mukbang_models/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17/')
rec=sherpa_onnx.OfflineRecognizer.from_sense_voice(model=M+'model.int8.onnx',tokens=M+'tokens.txt',language='ko',use_itn=True,num_threads=4)
out=[]
for s,e in seg:
    st=rec.create_stream(); st.accept_waveform(16000,a[int(max(0,s-0.1)*16000):int((e+0.1)*16000)]); rec.decode_stream(st)
    out.append([s,e,st.result.text])
json.dump(out,open('_work/speech.json','w',encoding='utf-8'),ensure_ascii=False)
```
(`faster_whisper.audio.decode_audio`는 av 버전 충돌이 있어 쓰지 않는다. wav를 numpy로 직접 읽는다.)

**b. 회전된 저해상도 프록시**: `-vf fps=30,transpose=1,scale=270:480 -c:v libx264 -preset ultrafast -g 15 -crf 28 -c:a aac -b:a 96k _work/proxy.mp4`

**c. 개요 시트**(1초 1장, 12x5=1장에 60초): 프록시에서 `fps=1,scale=160:284,drawtext=...text='%{eif\:t\:d}'...,tile=12x5` → `_work/sheets/s_%02d.jpg`. 전부 Read로 보고 후보 구간을 메모.
**상세 시트**(2fps, 라벨 0.1초 단위 `%{eif\:(t+START)*10\:d}`)는 후보 구간에만 만든다.

## 3. 컷 설계 규칙
- **반드시 자를 것**: 촬영 스태프와의 대화("녹음 들려?", "처음부터 해야 돼", "여기 보이게끔", "아니 아니… 오케이", "알겠습니다" 류), 고개 돌려 화면 밖 보기, 의미 없이 씹기만 하는 긴 구간, 자리 뜨는 끝부분.
- **흐름**: 인트로 멘트(음식 이름·"잘 먹겠습니다"류) → 첫 입 → 리액션 → (먹기 → 짧은 리액션) 반복 → 마시기·특이 장면 → 가장 큰 리액션으로 엔딩.
- 한 입 = 집기(1~2초) → 입에 넣기(1.5초) → 표정(1.5~2.5초).
- 프레이밍: 위로 뻗는 동작(면 높이 들기)은 'w', 표정 리액션은 'f', 나머지는 'd'.
- 대사 있는 클립은 VAD 구간을 끊지 않게. 대사 없는 클립 경계는 ±0.12초 안에서 오디오 RMS 최소 지점으로 스냅.
- `_work/cuts.json`에 `[start, end, framing, note]` 목록 → 총 50~70초 확인 → 길면 비슷한 반복 장면부터 뺀다.
- 구도 미리보기: d·f·w 각 1프레임을 나란히 붙여 한 번 확인(카메라 위치가 바뀌었으면 crop 값 조정).

## 4. 렌더 (원본화질)
회전 후 1080x1920 기준 프레이밍:
- d: `crop=864:1536:108:384` / f: `crop=720:1280:180:300` / w: 크롭 없음
색: `eq=contrast=1.05:brightness=0.01:saturation=1.12:gamma=0.98,colorbalance=rs=0.02:bs=-0.02:rm=0.02:bm=-0.02,unsharp=5:5:0.5`
```python
# render.py (핵심 부분)
vf=f"transpose=1,{CROP[f]}scale=1080:1920:flags=lanczos,{G},fps=60000/1001,format=yuv420p"
af=f"aresample=48000,afade=t=in:d=0.012,afade=t=out:st={d-0.015:.3f}:d=0.015"
cmd=['ffmpeg','-v','error','-y','-ss',f'{s:.3f}','-i',SRC,'-t',f'{d:.3f}','-vf',vf,'-af',af,*VENC,'-c:a','pcm_s16le','-ac','2',f'_work/segs/{i:02d}.mov']
# VENC = NVENC 또는 libx264 설정(0단계 참고). 클립들을 concurrent.futures로 2~4개씩 병렬 처리.
```
합치기 → 최종 파일(영상은 재인코딩 없이 복사, 소리만 정리):
```
ffmpeg -f concat -safe 0 -i _work/segs/list.txt -c copy _work/joined.mov
ffmpeg -i _work/joined.mov -af "acompressor=threshold=-22dB:ratio=3:attack=5:release=80:makeup=2,loudnorm=I=-11.5:TP=-1:LRA=5:print_format=json" -f null -   (1차 측정)
ffmpeg -y -i _work/joined.mov -c:v copy -af "acompressor=...,loudnorm=I=-11.5:TP=-1:LRA=5:measured_I=..:measured_TP=..:measured_LRA=..:measured_thresh=..:offset=..:linear=false" -c:a aac -b:a 256k -movflags +faststart <원본이름>_편집본.mp4
```
(list.txt는 Python으로 `file 'NN.mov'` 줄을 써서 만든다.)

## 5. 검수 → 보고
- 영상·오디오 길이 차이 0.05초 이내, 2fps 12x12 컨택트시트 1장으로 컷 확인, `blackdetect` 검은 화면 없음, `ebur128`로 -11~-13 LUFS 확인.
- 보고: 길이·컷 수, 잘라낸 잡담, 흐름 한 줄, 저장 위치. 수정 요청(컷 빼기·순서 바꾸기)은 cuts.json만 고치고 렌더 단계만 다시 돌린다.
