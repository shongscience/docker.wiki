<html><head></head><body><h1>Claude Desktop + Jupyter MCP + GPU 학습 환경 완전 가이드</h1>
<blockquote>
<p>1년 후의 나에게 👋 오늘 했던 거 다 까먹었지? 이거 보면 돼.</p>
</blockquote>
<hr>
<h2>전체 구성 한눈에 보기</h2>
<pre><code>[맥미니 로컬]                    [원격 GPU 서버 spark00]

Claude Desktop                    Docker: ptgpu-claude
    ↕ MCP                             ↕
jupyter-mcp-server   ←SSH터널→   JupyterLab :8888
    :8888                             ↕
                                  tmux session
                                  └─ python3 train.py
</code></pre>
<hr>
<h2>1. 환경 정보</h2>
<ul>
<li>로컬: 맥미니 M2 Pro (macOS)</li>
<li>원격 서버: <code>&lt;USER&gt;@&lt;SERVER_IP&gt; -p &lt;PORT&gt;</code></li>
<li>Docker 이미지: <code>myptgpu/cuda-jupyterlab-claude:1.0</code></li>
<li>Docker 컨테이너: <code>ptgpu-claude</code></li>
<li>Jupyter 포트: 8888</li>
<li>GPU: NVIDIA RTX 3090</li>
</ul>
<hr>
<h2>2. 원격 서버 Docker 컨테이너 실행</h2>
<h3>컨테이너 시작 스크립트 (<code>~/mybin/ptclaudedocker.sh</code>)</h3>
<pre><code class="language-bash">#!/bin/bash
docker run -d \
  --name ptgpu-claude \
  --gpus all \
  --ipc=host \
  -p 8888:8888 \
  -v /home/&lt;USER&gt;/work/dockerworkdir/pytorch:/app \
  -v /mnt/raid5:/data \
  -v /mnt/data/&lt;USER&gt;/dockerdata:/mydata \
  -e JUPYTER_TOKEN=YOUR_TOKEN \
  myptgpu/cuda-jupyterlab-claude:1.0 \
  bash -c "jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --NotebookApp.token=YOUR_TOKEN --allow-root"
</code></pre>
<blockquote>
<p>⚠️ <code>-e JUPYTER_TOKEN=YOUR_TOKEN</code> 환경변수만으로는 토큰이 적용되지 않습니다. 반드시 <code>--NotebookApp.token=YOUR_TOKEN</code>을 직접 하드코딩해야 합니다.</p>
</blockquote>
<h3>실행 및 확인</h3>
<pre><code class="language-bash">bash ~/mybin/ptclaudedocker.sh
docker container ls | grep ptgpu-claude
</code></pre>
<hr>
<h2>3. SSH 터널 설정 (맥미니 로컬)</h2>
<pre><code class="language-bash"># 백그라운드로 터널 열기
ssh -fN -L 8888:localhost:8888 &lt;USER&gt;@&lt;SERVER_IP&gt; -p &lt;PORT&gt;

# 터널 확인
ps aux | grep "ssh -fN -L 8888"

# 연결 테스트
curl -s http://localhost:8888/api/status -H "Authorization: token YOUR_TOKEN"
# {"connections": 0, "kernels": 0, ...} 나오면 성공
</code></pre>
<hr>
<h2>4. Claude Desktop 설정</h2>
<h3>설정 파일 열기</h3>
<pre><code class="language-bash">open -a TextEdit ~/Library/Application\ Support/Claude/claude_desktop_config.json
</code></pre>
<h3>claude_desktop_config.json</h3>
<pre><code class="language-json">{
  "mcpServers": {
    "jupyter": {
      "command": "/Users/&lt;USERNAME&gt;/.venvs/jupyter-mcp/bin/jupyter-mcp-server",
      "args": [
        "--jupyter-url", "http://localhost:8888",
        "--jupyter-token", "YOUR_TOKEN",
        "--document-id", "test.ipynb"
      ]
    }
  }
}
</code></pre>
<blockquote>
<p>⚠️ <code>env</code> 방식으로 토큰/URL 넘기면 동작하지 않습니다. 반드시 <code>args</code> 방식으로!</p>
</blockquote>
<h3>Claude Desktop 재시작</h3>
<pre><code class="language-bash">pkill -f "Claude.app" &amp;&amp; sleep 2 &amp;&amp; open -a Claude
</code></pre>
<p>Connectors에서 jupyter 파란불 확인 ✅</p>
<hr>
<h2>5. JupyterLab 브라우저 접속</h2>
<pre><code>http://localhost:8888
Password or token: YOUR_TOKEN
</code></pre>
<blockquote>
<p>⚠️ Claude가 셀을 실행하려면 반드시 브라우저에서 해당 노트북이 열려있어야 합니다!</p>
</blockquote>
<hr>
<h2>6. Claude + Jupyter로 노트북 작업</h2>
<p>Claude Desktop 채팅창에서 자연어로 요청하면 됩니다.</p>
<pre><code>test.ipynb 열고 print("hello world") 셀 추가해서 실행해줘
</code></pre>
<h3>할 수 있는 것</h3>
<ul>
<li>노트북 생성 / 열기</li>
<li>셀 추가 / 수정 / 삭제 / 실행</li>
<li>실행 결과 읽고 분석</li>
<li>에러 읽고 수정 후 재실행</li>
<li>데이터 시각화, 결과 분석</li>
</ul>
<h3>MCP Timeout 한계</h3>
<ul>
<li>Claude Desktop MCP 타임아웃: 약 60초 (하드코딩, 변경 불가)</li>
<li>60초 넘는 셀(장시간 학습 등)은 연결이 끊김</li>
<li>해결책: tmux + 스크립트로 실행 (아래 7번 참고)</li>
</ul>
<hr>
<h2>7. 장시간 학습 실행 (tmux)</h2>
<p>MCP 60초 타임아웃 문제로 장시간 학습은 tmux 세션 안에서 실행해야 합니다.
SSH 연결이 끊기거나 맥미니가 절전모드에 들어가도 학습이 계속 됩니다.</p>
<h3>tmux 세션 만들고 실행</h3>
<pre><code class="language-bash"># 도커 안으로 진입
docker exec -it ptgpu-claude bash

# tmux 세션 시작
tmux new -s training

# 학습 스크립트 실행
python3 /app/train.py 2&gt;&amp;1 | tee /app/train.log

# 세션에서 나오기 (학습은 계속 실행됨)
# Ctrl+B, D
</code></pre>
<h3>나중에 다시 세션 들어가기</h3>
<pre><code class="language-bash">docker exec -it ptgpu-claude tmux attach -t training
</code></pre>
<h3>세션 목록 / 종료</h3>
<pre><code class="language-bash"># 목록 확인
docker exec ptgpu-claude tmux ls

# 세션 안에서 종료
exit  # 또는 Ctrl+D
</code></pre>
<h3>로그 확인 (밖에서)</h3>
<pre><code class="language-bash">docker exec ptgpu-claude tail -20 /app/train.log
</code></pre>
<h3>GPU 온도 모니터링</h3>
<pre><code class="language-bash">watch -n 3 nvidia-smi
</code></pre>
<blockquote>
<p>⚠️ RTX 3090은 84도 이상 위험! 학습 스크립트에 반드시 GPUSleep 콜백 넣으세요.</p>
</blockquote>
<hr>
<h2>8. GPU 쿨다운 콜백 (필수!)</h2>
<p>장시간 학습 시 반드시 포함해야 합니다.</p>
<pre><code class="language-python">import time
import pytorch_lightning as pl

class GPUSleepCallback(pl.Callback):
    def __init__(self, sleep_sec=30, every_n_epochs=5):
        self.sleep_sec = sleep_sec
        self.every_n_epochs = every_n_epochs

    def on_train_epoch_end(self, trainer, pl_module):
        if trainer.current_epoch % self.every_n_epochs == self.every_n_epochs - 1:
            print(f"GPU cooling {self.sleep_sec}s after epoch {trainer.current_epoch}", flush=True)
            time.sleep(self.sleep_sec)
</code></pre>
<p>Trainer에 등록:</p>
<pre><code class="language-python">trainer = pl.Trainer(
    callbacks=[
        ...,
        GPUSleepCallback(sleep_sec=30, every_n_epochs=5),
    ],
)
</code></pre>
<hr>
<h2>9. Epoch별 학습 로그 저장</h2>
<p>나중에 learning curve 그릴 수 있도록 JSON으로 저장합니다.</p>
<pre><code class="language-python">import json, time
import pytorch_lightning as pl

class EpochLogger(pl.Callback):
    def __init__(self, history_file):
        self.history_file = history_file
        self.history = []
        self._epoch_start = None

    def on_train_epoch_start(self, trainer, pl_module):
        self._epoch_start = time.time()

    def on_train_epoch_end(self, trainer, pl_module):
        if trainer.sanity_checking:
            return
        elapsed = time.time() - self._epoch_start if self._epoch_start else 0
        m = trainer.callback_metrics
        def g(k):
            v = m.get(k)
            return float(v) if v is not None else None

        lr = pl_module.optimizers().param_groups[0]["lr"]
        record = {
            "epoch":      trainer.current_epoch,
            "train_loss": g("train_loss"),
            "val_loss":   g("val_loss"),
            "val_AUROC":  g("val_AUROC"),
            "val_AUPRC":  g("val_AUPRC"),
            "lr":         lr,
            "time_s":     round(elapsed, 1),
        }
        self.history.append(record)
        with open(self.history_file, "w") as f:
            json.dump(self.history, f, indent=2)
        print(
            f"Epoch {record['epoch']:03d} | "
            f"train_loss={record['train_loss']:.6f} | "
            f"val_loss={record['val_loss']:.6f} | "
            f"val_AUROC={record['val_AUROC']:.4f} | "
            f"val_AUPRC={record['val_AUPRC']:.4f} | "
            f"lr={lr:.2e} | time={elapsed:.1f}s",
            flush=True
        )
</code></pre>
<p>Trainer에 등록:</p>
<pre><code class="language-python">epoch_logger = EpochLogger('/app/train_history.json')

trainer = pl.Trainer(
    callbacks=[
        ...,
        epoch_logger,
    ],
)
</code></pre>
<hr>
<h2>10. Docker 이미지 업데이트 방법</h2>
<p>새 패키지 설치 후 이미지에 반영하는 방법입니다.</p>
<pre><code class="language-bash"># 패키지 설치
docker exec ptgpu-claude pip install &lt;패키지&gt;
docker exec ptgpu-claude apt-get install -y &lt;패키지&gt;

# 이미지로 커밋 (재시작해도 유지)
docker commit ptgpu-claude myptgpu/cuda-jupyterlab-claude:1.0
</code></pre>
<h3>지금까지 설치한 패키지</h3>
<ul>
<li><code>jupyter-collaboration</code>: JupyterLab MCP 연동 필수</li>
<li><code>tmux</code>: SSH 끊겨도 학습 유지</li>
</ul>
<hr>
<h2>11. 매번 사용 전 체크리스트</h2>
<pre><code>1. 원격 서버에서 Docker 컨테이너 실행 중인지 확인
   docker container ls | grep ptgpu-claude

2. 맥미니에서 SSH 터널 실행 중인지 확인
   ps aux | grep "ssh -fN -L 8888"
   없으면: ssh -fN -L 8888:localhost:8888 &lt;USER&gt;@&lt;SERVER_IP&gt; -p &lt;PORT&gt;

3. Claude Desktop 실행 → jupyter 파란불 확인

4. 브라우저에서 작업할 노트북 열기
   http://localhost:8888
</code></pre>
<hr>
<h2>12. 트러블슈팅</h2>

증상 | 원인 | 해결
-- | -- | --
Connection error to localhost:8888 | SSH 터널 미실행 | 터널 다시 실행
Forbidden | 토큰 불일치 | docker run 시 토큰 하드코딩 확인
quote_from_bytes() 에러 | jupyter-collaboration 미설치 | pip install jupyter-collaboration 후 docker commit
셀 실행 안 됨 | 브라우저에서 노트북 안 열림 | JupyterLab에서 노트북 열기
MCP 연결 끊김 | 60초 타임아웃 | tmux + 스크립트로 전환
학습 중간에 죽음 | SSH 끊김 또는 절전모드 | tmux 세션 안에서 실행
GPU 과열 | GPUSleep 없음 | GPUSleepCallback 추가
파일명 [] 접근 불가 | URL 인코딩 문제 | 파일명에서 [] 제거
프로세스 2개 중복 | Popen 여러 번 호출 | ps aux grep train 후 중복 kill
tmux 없음 | 이미지에 미설치 | apt-get install -y tmux 후 docker commit


<hr>
<h2>13. 권장 워크플로우 요약</h2>
<h3>짧은 작업 (데이터 확인, 시각화, 분석)</h3>
<p>Claude Desktop 채팅 → 노트북 셀 추가/실행/분석</p>
<h3>장시간 학습</h3>
<pre><code class="language-bash">docker exec -it ptgpu-claude bash
tmux new -s training
python3 /app/train.py 2&gt;&amp;1 | tee /app/train.log
# Ctrl+B, D 로 detach
</code></pre>
<h3>결과 분석</h3>
<p>학습 완료 후 → Claude Desktop으로 결과 노트북 분석</p></body></html>