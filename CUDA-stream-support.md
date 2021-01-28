## Goals

We want to provide some APIs that support applications using CUDA streams with collections. The main CUDA API we are targeting tracks CUDA events to provide dependencies within or across streams. [Slide 12 of this presentation](https://developer.download.nvidia.com/CUDA/training/StreamsAndConcurrencyWebinar.pdf) provides an overview of the CUDA event API.

## Microbenchmarking Sort

I modified the particle sort benchmarks, written by Matt, to use CUDA events instead of explicit stream synchronization. With 8 colors, we are getting nearly a 3x speedup over the baseline of a single chunk of work. With 16 colors, we get about a 2x speedup. The conclusion is that streams can provide substantial speedups by enabling concurrent kernel dispatch across colors.