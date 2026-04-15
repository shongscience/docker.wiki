<html><head></head><body><p>ㅋㅋㅋ "1년 후의 나에게" 😄 바로 정리할게요!</p>
<hr>
<h1>Claude Desktop + Jupyter MCP + GPU 학습 환경 완전 가이드</h1>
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

항목 | 값
-- | --
로컬 | 맥미니 M2 Pro (macOS)
원격 서버 | <USER>@<SERVER_IP> -p <PORT>
Docker 이미지 | myptgpu/cuda-jupyterlab-claude:1.0
Docker 컨테이너 | ptgpu-claude
Jupyter 포트 | 8888
GPU | NVIDIA RTX 3090


<hr>
<h2>12. Docker 이미지 업데이트 방법</h2>
<p>새 패키지 설치 후 이미지에 반영:</p>
<pre><code class="language-bash"># 컨테이너 안에서 설치
docker exec ptgpu-claude pip install &lt;패키지&gt;
docker exec ptgpu-claude apt-get install -y &lt;패키지&gt;

# 이미지로 커밋
docker commit ptgpu-claude myptgpu/cuda-jupyterlab-claude:1.0
</code></pre>
<hr>
<h2>13. 권장 워크플로우 요약</h2>
<pre><code>[짧은 작업 - Claude + Jupyter]
Claude Desktop 채팅 → 노트북 셀 추가/실행/분석

[장시간 학습 - tmux + script]
docker exec -it ptgpu-claude bash
→ tmux new -s training
→ python3 /app/train.py 2&gt;&amp;1 | tee /app/train.log
→ Ctrl+B, D (detach)

[결과 분석 - Claude + Jupyter]
학습 완료 후 → Claude Desktop으로 결과 노트북 분석
</code></pre></body></html>