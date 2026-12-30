# CPU, GPU, TPU, etc.

## General knowledge
- https://jamwithai.substack.com/p/all-gpu-related-concepts-simply-explained
  - All GPU related concepts simply explained: A visual guide to GPU memory, compute, LLM training, inference, and scaling.
  - https://blog.dailydoseofds.com/p/gpu-architecture-clearly-explained
  - **NOTE**: the [author](https://www.linkedin.com/in/huangpan) helped design the first generation of GPUs and also helped tape out the first working PCIe WLAN chip in the world
- https://theaiengineer.substack.com/p/hardware-and-inference
  - Hardware and inference 101
- https://blog.dailydoseofds.com/p/how-work-is-organized-inside-a-gpu
- https://blog.dailydoseofds.com/p/a-model-decision-is-only-as-safe
  - How LLM inference uses GPU memory
- https://blog.dailydoseofds.com/p/how-vllm-works-step-by-step
- https://blog.dailydoseofds.com/p/6-parallelism-strategies-for-llm
  - multi-GPU inference, how GPU memory is used across the different GPUs
- https://theaiengineer.substack.com/p/what-is-a-gpu-kernel
- https://blog.dailydoseofds.com/p/the-next-ai-inference-architecture
  - Everything you need to understand why LLM decode waits on memory, and how a dataflow chip removes that wait. It covers the memory-bandwidth ceiling, kernel boundaries, the limits of kernel fusion, spatial mapping, memory tiers, disaggregated prefill and decode, and a hands-on speed test of GLM-5.3, a Mixture-of-Experts model on SambaNova Cloud.
- https://blog.dailydoseofds.com/p/build-a-real-time-hotel-booking-voice
  - ​Where does all the VRAM go during LLM inference?
  - https://blog.dailydoseofds.com/p/where-does-all-the-vram-go-during
- https://theaiengineer.substack.com/p/what-is-cuda
- What Is Single Instruction Multiple Data and the Role of SIMD in Boosting OLAP Database Efficiency https://www.youtube.com/watch?v=kZ3rgRYj_-Y
- https://nvmexpress.org/specification/nvme-over-pcie-transport-specification/
- https://www.jepeake.com/ai-chip-architectures
- https://blog.dailydoseofds.com/i/222635654/prefix-aware-llm-routing-clearly-explained
- https://blog.dailydoseofds.com/p/why-temperature-0-isnt-deterministic
  - Why LLM inference is non-deterministic: order of arithmetic operations matter
- https://blog.dailydoseofds.com/p/a-full-walkthrough-on-multimodal?open=false#%C2%A7a-tricky-llm-interview-question
- https://blog.dailydoseofds.com/p/the-next-ai-inference-architecture 
	- optimize HBM usage for decode
- https://blog.bytebytego.com/p/why-an-llms-memory-gets-expensive 
	- detailed explanation of LLM memory in GPUs: parameters, KV cache, explanation of attention mechanism, quantization, eviction, serving
	- The first phase is prefill, where the model reads the entire input at once. It processes all of the input tokens in parallel and builds their key and value vectors into the cache in a single pass. Prefill keeps the GPU’s math units busy, so we call it compute-bound, meaning the limit is how fast the chip can do arithmetic.
	- The second phase is decoding, where the model produces the output one token at a time. Each new token runs an attention step against the whole cache, which means the model reads every stored key and value out of GPU memory before it can emit the next token. It repeats that read for every token it produces. The limit here is how fast the cache can move from memory into the compute units, so we call decoding memory-bound.
	- Grouped-query attention lets several query heads share one key-value head, which drops the number of stored sets sharply.
	- There is a more aggressive version called multi-query attention, where every query head shares a single key-value head. It saves the most memory of any head-sharing scheme. However, pushed that far, quality tends to drop, and training grows unstable, so most setups settle on the grouped middle ground as the better trade.
	- Multi-head latent attention, introduced in the DeepSeek models, projects the keys and values down into a smaller latent representation before caching them, then expands them back when they are read. The savings are large. DeepSeek-V3 holds around 70 kilobytes per token, where comparable grouped-query models sit between 192 and 328. The cost lies in serving, since the compression adds work on every read and pairs awkwardly with some standard attention implementations, so it tends to pay off most once models and contexts grow large enough that cache traffic dominates.
	- Eviction goes after the token count by dropping entries that the model is unlikely to need.
	- serving
		- paged attention borrows an idea from operating systems, which break memory into small fixed-size pages and hand them out on demand. The cache gets split into small blocks that can live anywhere in memory, tracked by a lookup table that maps each request to its blocks. The result is that systems that wasted 60 to 80 percent of cache memory to fragmentation dropped that figure below 4 percent, and throughput climbed by two to three times, all from packing the same data more tightly.
		- The second technique results from the first. Since the cache lives in shareable blocks, two requests that begin with the same text can point at the same physical blocks while each holds its own private continuation. This is the foundation of prefix caching, and the productized version that the major APIs call prompt caching.

<img width="1250" height="1250" alt="unnamed (6)" src="https://github.com/user-attachments/assets/9caebd4a-e775-4616-952d-14027aaae3fe" />
<img width="1280" height="1643" alt="f822afe9-5c16-4d2d-8fa1-f32d03b9743e_1280x1643" src="https://github.com/user-attachments/assets/fbceb94f-0a5d-4b85-8814-d6ba4bb15dc0" />

<img width="1166" height="728" alt="unnamed (1)" src="https://github.com/user-attachments/assets/826318c2-f4e2-412c-8455-213a2eba55af" />
<img width="985" height="507" alt="unnamed (2)" src="https://github.com/user-attachments/assets/fcb97332-e77d-49af-89cb-0a03155e0f13" />
<img width="985" height="503" alt="unnamed (4)" src="https://github.com/user-attachments/assets/aa983f35-bbc8-45d5-901d-b66bd7019cec" />
<img width="985" height="527" alt="unnamed (5)" src="https://github.com/user-attachments/assets/625ed319-9c03-4383-9132-9f5f0009babe" />
