# Leila Cheikhe

AI engineer and founder of JDM Studio in Dakhla, Morocco. I work on two layers: GPU kernels that make models cheaper to run, and language-aware AI for Darija, Arabic and French.

## Public, benchmarked work

| Project | Result |
| --- | --- |
| [backprop-from-scratch](https://github.com/leilacheikhee-web/backprop-from-scratch) | NumPy network with hand-written gradients matching PyTorch to 5.6e-17, and a fused softmax + cross-entropy kernel in Triton and CUDA, 2.4x to 2.9x faster than PyTorch on a T4 |
| [cuda-triton-softmax-t4](https://github.com/leilacheikhee-web/cuda-triton-softmax-t4) | Row softmax in CUDA and Triton; single-pass CUDA kernel within 3% of Triton (212 to 230 GB/s on a T4); HIP port for MI300X |
| [darija-tokenizer-tax](https://github.com/leilacheikhee-web/darija-tokenizer-tax) | Darija costs 1.43x to 3.51x the tokens of English on 11 tokenizers; a Darija-aware tokenizer uses 36% fewer Arabic-script tokens than GPT-4o |

## Stack

CUDA, Triton, HIP/ROCm, PyTorch, vLLM, QLoRA, GRPO, MCP, Python, TypeScript

## Elsewhere

[leilacheikhe.com](https://www.leilacheikhe.com) · [LinkedIn](https://www.linkedin.com/in/leilacheikhe) · [JDM Studio](https://www.jdm-studio.com)
