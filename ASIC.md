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

<img width="1250" height="1250" alt="unnamed (6)" src="https://github.com/user-attachments/assets/9caebd4a-e775-4616-952d-14027aaae3fe" />
<img width="1280" height="1643" alt="f822afe9-5c16-4d2d-8fa1-f32d03b9743e_1280x1643" src="https://github.com/user-attachments/assets/fbceb94f-0a5d-4b85-8814-d6ba4bb15dc0" />

<img width="1166" height="728" alt="unnamed (1)" src="https://github.com/user-attachments/assets/826318c2-f4e2-412c-8455-213a2eba55af" />
<img width="985" height="507" alt="unnamed (2)" src="https://github.com/user-attachments/assets/fcb97332-e77d-49af-89cb-0a03155e0f13" />
<img width="985" height="503" alt="unnamed (4)" src="https://github.com/user-attachments/assets/aa983f35-bbc8-45d5-901d-b66bd7019cec" />
<img width="985" height="527" alt="unnamed (5)" src="https://github.com/user-attachments/assets/625ed319-9c03-4383-9132-9f5f0009babe" />
