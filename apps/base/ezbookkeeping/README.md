# ezBookkeeping Ollama

The dedicated Ollama service downloads `qwen3-vl:4b` at startup and keeps its
model files in the `models-ezbookkeeping-ollama-0` PVC. The in-cluster API URL
is `http://ezbookkeeping-ollama.ezbookkeeping.svc.cluster.local:11434`.

Ollama unloads the model after one minute without requests. The StatefulSet
requests one NVIDIA GPU; NVIDIA time-slicing must be enabled on the node. GPU
time-slicing does not isolate VRAM, so simultaneous GPU workloads can still
compete for memory.

ezBookkeeping exposes its MCP server, but does not natively use Ollama as an
AI backend. An MCP-capable client or bridge is needed to connect its finance
tools to this model.
