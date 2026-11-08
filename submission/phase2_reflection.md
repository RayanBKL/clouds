# Phase 2 — Reflection: where does parallelism stop helping?

Copy this file to `submission/phase2_reflection.md`, fill in every answer slot, and commit it:

```bash
cp phase-2-tiny-gpt/reflection_template.md submission/phase2_reflection.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or your threading plot freely.

Numbers in section 1 must **match `submission/phase2_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Your measurements

| | Value |
|---|---|
| Naive attention, ms (`attention.naive_ms`) | <!--answer:attn_naive_ms-->444.716<!--/answer--> |
| Vectorized attention, ms (`attention.vectorized_ms`) | <!--answer:attn_vectorized_ms-->11.037<!--/answer--> |
| CPU training, ms for 100 steps (`devices.cpu_ms`) | <!--answer:cpu_ms-->441216.0<!--/answer--> |
| GPU training, ms for 100 steps (`devices.gpu_ms`) | <!--answer:gpu_ms-->14091.3<!--/answer--> |
| Final training loss (`training.final_loss`) | <!--answer:final_loss-->1.4889<!--/answer--> |

**The thread sweep.** Give your four timings from `threads` — 1, 2, 4 and 8 threads — and say
which count was fastest. (verbatim: the numbers, in order)

<!--answer:thread_sweep-->
1 thread: 2287.619 ms, 2 threads: 2321.196 ms, 4 threads: 2886.385 ms, 8 threads: 2208.501 ms. Nominally 8 threads was fastest, but only 3.5% below 1 thread (within noise); in practice no thread count helped.
<!--/answer-->

---

## 2. Intra-node parallelism, three ways

**Why vectorizing wins.** Both attention implementations do the same arithmetic and produce the
same result (the unit test checks that). Explain where the naive version's time actually goes,
and what the vectorized one does differently — in terms of the machine, not the Python.
(~70 words)

<!--answer:vectorization_why-->
Both versions do the same arithmetic, but the naive one runs it as 256x256 separate Python-level dot products: each call pays interpreter and dispatch overhead and works on one tiny vector, so the CPU spends most of its time on bookkeeping, not floating-point math (444.716 ms). The vectorized one makes a single matrix product call into an optimized BLAS (OpenBLAS, AVX2/AVX-512 capable). It runs SIMD instructions on many floats per cycle with cache-friendly blocking: 11.037 ms, 40.3x faster.
<!--/answer-->

**Where the thread curve flattens, and why.** Using your sweep: more threads stopped helping —
or started hurting — at some point. Say where, and give the reason. Your Colab runtime's vCPU
count is part of the answer; so is what the threads have to coordinate on. (~80 words)

<!--answer:threading_plateau-->
Threads gave no speed-up: 2287.619 ms at 1 thread, 2321.196 ms at 2, and 2886.385 ms at 4, which is 26% slower than 1 thread; 8 threads (2208.501 ms) is only 3.5% faster, which is noise. Colab's CPU runtime has very few cores (PyTorch's default was 1 thread), so extra threads have no free core to run on. They time-slice and have to synchronize at the barrier after every parallel operation (matmul, softmax, layernorm), and that coordination plus cache contention costs more than it saves. Memory bandwidth is also shared.
<!--/answer-->

**What made the GPU faster.** The model, the data and the step count were identical; only the
device changed. Say what about a transformer training step suits a GPU, and name one workload
that would *not* see this speed-up. (~70 words)

<!--answer:gpu_why-->
A transformer step is dominated by large dense matrix multiplies and element-wise ops over big batched tensors, with the same operation applied to thousands of independent elements. This is exactly what a GPU's thousands of SIMT cores run in parallel with high memory bandwidth: 100 steps took 14091.3 ms on the T4 versus 441216.0 ms on CPU (31.3x). A workload that would not benefit: inherently sequential or branchy code, such as a dependent chain of steps or small pointer-chasing work with little data.
<!--/answer-->

---

## 3. The question

**Where does parallelism stop helping, and why?** Pull the three experiments together. Your
answer should distinguish the *kinds* of limit you met — work that cannot be divided, hardware
you do not have, coordination that costs more than it saves, data that has to move — and say
which one bound each experiment. One concrete number from section 1 per claim. (~150 words)

<!--answer:parallelism_limit-->
Parallelism stops helping when the limit is no longer the arithmetic. Experiment 1 (vectorization) was not bound: 444.716 ms to 11.037 ms, because the work is perfectly divisible and SIMD lanes are free hardware. Experiment 2 (threads) was bound by hardware I did not have and by coordination cost: with so few cores, 4 threads took 2886.385 ms against 2287.619 ms for 1, so synchronization cost more than it saved (Amdahl: the serial part, such as batch sampling and Python, also caps the gain). Experiment 3 (GPU) gave 31.3x (441216.0 ms to 14091.3 ms), but it is bound by data movement: the batch is built on the CPU and copied to the device each step, and a small model or batch can starve the GPU, so the speed-up is below the raw FLOPS ratio. The limits met are: work that cannot be divided (Amdahl), missing cores, coordination, and data transfer.
<!--/answer-->

**What you would measure next.** One experiment this phase did not run that would sharpen the
answer, and what result would change your mind. (~50 words)

<!--answer:next_experiment-->
Repeat the thread sweep on a machine with at least 8 real cores, and sweep the GPU batch size (16 to 256). If the CPU curve then keeps falling up to the core count, hardware, not the code, was the limit; if GPU time per sample stops dropping at a small batch size, transfer or launch overhead is the limit.
<!--/answer-->
