```
cat > /data/workspace/start_idat_mcp.py <<'PY'
import os
import sys
import ida_auto

ida_auto.auto_wait()

plugins = "/root/.idapro/plugins"
if plugins not in sys.path:
    sys.path.insert(0, plugins)

from ida_mcp import MCP_SERVER, IdaMcpHttpRequestHandler

host = os.environ.get("IDA_MCP_HOST", "0.0.0.0")
port = int(os.environ.get("IDA_MCP_PORT", "13337"))

print(f"[MCP] idat MCP serving at http://{host}:{port}/mcp")
print(f"[MCP] SSE endpoint: http://{host}:{port}/sse")

MCP_SERVER.serve(
    host,
    port,
    request_handler=IdaMcpHttpRequestHandler,
    background=False,
)
PY
```

```
cd /data/workspace

nohup env \
  PYTHONPATH=/root/.idapro/plugins \
  IDA_MCP_HOST=0.0.0.0 \
  IDA_MCP_PORT=13337 \
  /data/ida-pro-9.3/idat \
  -A \
  -L/data/workspace/ida-ls-mcp.log \
  -S/data/workspace/start_idat_mcp.py \
  /bin/ls.i64 \
  > /data/workspace/ida-ls-mcp.out 2>&1 &

echo $! > /data/workspace/ida-ls-mcp.pid
```

```
cd /data/workspace/ghidra-mcp
set -a
. /data/workspace/ghidra-mcp/.env
set +a

export GHIDRA_MCP_URL=http://127.0.0.1:8089
export GHIDRA_DEBUGGER_URL=http://127.0.0.1:8099
export UV_CACHE_DIR=/data/workspace/.uv-cache
export GHIDRA_MCP_ALLOWED_HOSTS=21.139.194.185

nohup /data/workspace/ghidra-mcp-venv/bin/uv run \
  --directory /data/workspace/ghidra-mcp \
  bridge-mcp-ghidra \
  --transport streamable-http \
  --mcp-host 0.0.0.0 \
  --mcp-port 8081 \
  > /data/workspace/ghidra-mcp/logs/bridge-http-8081.log 2>&1 &
```

```
export JAVA_HOME=/data/workspace/jdk-25.0.3+9
export PATH=/data/workspace/jdk-25.0.3+9/bin:$PATH

nohup /root/ghidra_12.1.2_PUBLIC/support/launch.sh \
  fg \
  jdk \
  Ghidra-Headless \
  4G \
  "" \
  com.xebyte.headless.GhidraMCPHeadlessServer \
  --bind 0.0.0.0 \
  --port 8089 \
  --file /bin/ls \
  > /data/workspace/ghidra-mcp/logs/headless-ls-8089.log 2>&1 &
```