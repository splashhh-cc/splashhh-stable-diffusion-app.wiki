Benchmark done on Intel(R) Core(TM) i3-9100F CPU @ 3.60GHz, 24GB RAM 2400, and 1TN NVMe disk.


In addition:
- Using device_type cuda
- xformers memory-efficient attention is available and enabled

number of steps: 25

| **Model**   | **Height** | **Weight** | **Imgaes** | **Time(sec)** |
|-------------|------------|------------|------------|----------|
| SD 1.5      | 512        | 512        | 100        |  178.1   |
| SD 2.1-Base | 512        | 512        | 100        |          |
| SD 2.1      | 768        | 768        | 100        |          |