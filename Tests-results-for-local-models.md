# Methods

## mistral-small-32-24b

```
sudo podman run -it \
  --name vllm-mistral-small-32-24b-8bit \
  --rm \
  --gpus all \
  --ipc=host \
  -p 7999:8000 \
  -v $(pwd)/vllm_models:/root/.cache/huggingface:Z \
  -v /usr/lib64/libcuda.so:/usr/lib64/libcuda.so:ro,z \
  -v /usr/lib64/libcuda.so.1:/usr/lib64/libcuda.so.1:ro,z \
  -e NVIDIA_DRIVER_CAPABILITIES=compute,utility \
  --device /dev/nvidia0 \
  --device /dev/nvidia-uvm \
  --device /dev/nvidiactl \
  vllm/vllm-openai:latest \
  --model mistralai/Mistral-Small-3.2-24B-Instruct-2506 \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.95 \
  --max-model-len 32768 \
  --max-num-seqs 8 \
  --enable-prefix-caching \
  --trust-remote-code
```
```
> ADD_CHAT_TYPE_FIELD=false BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_mistral-small-32-24b
```
```
> ADD_CHAT_TYPE_FIELD=false BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_mistral-small-32-24b
```

## gemma3-4b
```
sudo podman run -v $(pwd)/models:/models:Z -p 7999:8080 -it --gpus all --rm ghcr.io/ggml-org/llama.cpp:server-cuda --port 8080 -m /models/gemma-3-4b-it-Q4_K_M.gguf --no-mmap --ctx-size 8192 -ub 2048 -b 2048 --cache-ram 0
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_gemma3-4b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_gemma3-4b
```

## gemma3-27b

```
sudo podman run \
  -v $(pwd)/models:/models:Z \
  -p 7999:8080 \
  -it \
  --gpus all \
  --rm \
  ghcr.io/ggml-org/llama.cpp:server-cuda \
  --port 8080 \
  -m /models/gemma-3-27b-it-Q4_K_M.gguf \
  --no-mmap \
  --ctx-size 8192 \
  -ub 2048 \
  -b 2048 \
  --cache-ram 0
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_gemma3-27b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_gemma3-27b
```

## gpt-oss-20b

```
sudo podman run -it \
  --name vllm-gpt-oss-20b \
  --gpus all \
  --ipc=host \
  --rm \
  -p 7999:8000 \
  -v $(pwd)/vllm_models:/root/.cache/huggingface:Z \
  -v /usr/lib64/libcuda.so:/usr/lib64/libcuda.so:ro,z \
  -v /usr/lib64/libcuda.so.1:/usr/lib64/libcuda.so.1:ro,z \
  -e NVIDIA_DRIVER_CAPABILITIES=compute,utility \
  -e HF_TOKEN="${HF_TOKEN:-}" \
  --device /dev/nvidia0 \
  --device /dev/nvidia-uvm \
  --device /dev/nvidiactl \
  vllm/vllm-openai:v0.10.2 \
  --model openai/gpt-oss-20b \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.80 \
  --max-model-len 16384 \
  --max-num-seqs 32 \
  --max-num-batched-tokens 8192 \
  --async-scheduling \
  --trust-remote-code \
  --no-enable-prefix-caching
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_gpt-oss-20b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_gpt-oss-20b
```

## gpt-oss-120b

```
sudo podman run -it \
  --name vllm-gpt-oss-120b \
  --gpus all \
  --ipc=host \
  --rm \
  -p 7999:8000 \
  -v $(pwd)/vllm_models:/root/.cache/huggingface:Z \
  -v /usr/lib64/libcuda.so:/usr/lib64/libcuda.so:ro,z \
  -v /usr/lib64/libcuda.so.1:/usr/lib64/libcuda.so.1:ro,z \
  -e NVIDIA_DRIVER_CAPABILITIES=compute,utility \
  -e HF_TOKEN="${HF_TOKEN:-}" \
  --device /dev/nvidia0 \
  --device /dev/nvidia-uvm \
  --device /dev/nvidiactl \
  vllm/vllm-openai:v0.10.2 \
  --model openai/gpt-oss-120b \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.80 \
  --max-model-len 16384 \
  --max-num-seqs 32 \
  --max-num-batched-tokens 8192 \
  --async-scheduling \
  --trust-remote-code \
  --no-enable-prefix-caching
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_gpt-oss-120b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_gpt-oss-120b
```

## llama33-70b

```
sudo podman run -v $(pwd)/models:/models:Z -p 7999:8080 -it --gpus all --rm ghcr.io/ggml-org/llama.cpp:server-cuda --port 8080 -m /models/Llama-3.3-70B-Instruct-Q5_K_M.gguf --no-mmap --ctx-size 8192 -ub 2048 -b 2048 --cache-ram 0
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_llama33-70b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_llama33-70b
```