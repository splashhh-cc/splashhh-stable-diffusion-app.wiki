Benchmark done on Intel(R) Core(TM) i3-9100F CPU @ 3.60GHz, 24GB RAM 2400, and 1TN NVMe disk.


In addition:
- Using device_type cuda
- xformers memory-efficient attention is available and enabled

| **Model**   | **Height** | **Weight** | **Images** | **Steps/IMG** | **Time(sec)** | Sampler    | Max Vram (Gb) |
|-------------|------------|------------|------------|---------------|---------------|------------|---------------|
| SD 1.5      | 512        | 512        | 100        | 25            | 178.1         | K_lms      |               |
| SD 1.5      | 512        | 512        | 100        | 20            | 140.32        | K_lms      |               |
| SD 2.1-Base |            |            | 100        | 20            |               |            |               |
| SD 2.1      | 512        | 512        | 100        | 20            | 133.73        | K_lms      | 3.24          |
| SD 2.1      | 512        | 512        | 100        | 20            | 121.2         | ddim       | *             |
| *           |            |            |            |               | 126.5         | plms       | *             |
| *           |            |            |            |               | 122.1         | dpmpp_2    | *             |
| *           |            |            |            |               | 219.2         | k_dpm_2    | *             |
| *           |            |            |            |               | 229.2         | k_dpm_2_a  | *             |
| *           |            |            |            |               | 122.5         | k_dpm_pp_2 | *             |
| *           |            |            |            |               | 121.1         | k_euler    | *             |
| *           |            |            |            |               | 118.1         | k_euler_a  | *             |
| *           |            |            |            |               | 217.5         | k_heun     | *             |
| SD 2.1      | 512        | 768        | 100        | 20            | 189.57        | K_lms      | 3.56          |
| SD 2.1      | 768        | 768        | 100        | 20            |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |
|             |            |            |            |               |               |            |               |