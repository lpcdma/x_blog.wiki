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