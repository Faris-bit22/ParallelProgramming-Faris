# GPU Usage in AI and Gaming

## Similarities

Both AI and gaming use GPUs for parallel processing.
GPUs can perform many calculations at the same time.
Both need fast memory and high memory bandwidth.

## Differences

Gaming uses the GPU to render graphics, textures,
lighting and animations in real time.

Artificial intelligence uses the GPU for mathematical
operations, matrix multiplication, model training
and inference.

Gaming focuses on FPS and image quality, while AI
focuses on processing speed, model size and accuracy.

## My Hardware

My laptop has an Intel Core i7-4600U processor and
Intel HD Graphics 4400 integrated graphics.

The integrated GPU uses shared system memory.
It does not have dedicated VRAM.

My laptop does not have a dedicated graphics card.

## AI Model - Llama 3.1

I selected the Llama 3.1 8B model from Ollama.

Model information:
- Parameters: 8 billion
- Model size: 4.9 GB
- Quantization: Q4_K_M

Since my laptop does not have a dedicated GPU,
I selected the NVIDIA RTX 5090 for this analysis.

## NVIDIA RTX 5090

- VRAM: 32 GB GDDR7
- CUDA cores: 21760
- Architecture: Blackwell
- Tensor Cores: 5th generation

The RTX 5090 can run the Llama 3.1 8B model
because it has enough VRAM for the model and
additional memory needed during inference.

The command to run this model is:

    ollama run llama3.1:8b

This is a theoretical analysis because I do not
have an RTX 5090.

## References

- https://ollama.com/library/llama3.1
- https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/

