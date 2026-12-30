# AI/LLM Benchmarks (llama.cpp and Ollama)

[![.github/workflows/shellcheck.yaml](https://github.com/geerlingguy/ai-benchmarks/actions/workflows/shellcheck.yaml/badge.svg)](https://github.com/geerlingguy/ai-benchmarks/actions/workflows/shellcheck.yaml)

This repository contains AI/LLM benchmarks _for single node configurations_ and benchmarking data compiled by Jeff Geerling, using [llama.cpp](https://github.com/ggml-org/llama.cpp) and [Ollama](https://ollama.com).

**For automated AI cluster benchmarking**, see [Beowulf AI Cluster](https://github.com/geerlingguy/beowulf-ai-cluster). Results from that testing are also listed in this README file below.

Benchmarking AI models is daunting, because you have to deal with hardware issues, OS issues, driver issues, stability issues... and that's all before deciding on:

  1. What _models_ to benchmark (which quantization, what particular gguf, etc.?)
  2. _How_ to benchmark the models (what context size, with or without features like flash attention, etc.?).
  3. What _results_ to worry about (prompt processing speed, generated tokens per second, etc.?)

## OS / Distro Support

Most Linux distributions should Just Work™. However, this project is most frequently tested against sytems running:

  - Debian Linux
  - Ubuntu Linux
  - Fedora Linux
  - macOS

**For macOS**: This project assumes you already have the build dependencies `cmake`, `ninja`, `wget`, and `curl` installed. These can be installed with Homebrew using `brew install cmake ninja wget curl`.

## Llama.cpp Benchmarks

_Most_ of the time I rely on llama.cpp, as it is more broadly compatible, works with more models on more systems, and incorporates features that are useful for hardware acceleration more quickly than Ollama. For example, [Vulkan was supported for years in llama.cpp prior to Ollama supporting it](https://github.com/ollama/ollama/issues/2033). Vulkan enables many AMD and Intel GPUs (as well as other Vulkan-compatible iGPUs) to work for LLM inference.

The repository includes a [Pyinfra](https://pyinfra.com) script to run either `llama.cpp` or `ollama` benchmarks with any given LLM.

If you already have llama.cpp installed, you can run a quick benchmark using the `llama-bench` tool directly:

```
# Download a model (gguf)
cd models && wget https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q4_K_M.gguf && cd ..

# Run a benchmark
./build/bin/llama-bench -m models/Llama-3.2-3B-Instruct-Q4_K_M.gguf -n 128 -p 512,4096 -pg 4096,128 -ngl 99 -r 2
```

But if you want to have llama.cpp compiled automatically, and run one or many `llama-bench` runs with customizable options, you can use Pyinfra to do so:

  1. Make a copy of the inventory file and edit it to point to your server (or localhost): `cp example.inventory.py inventory.py`
  2. Edit the variables inside `group_data/all.py` to your liking.
  3. Run the benchmarks: `pyinfra inventory.py ai-benchmarks.py -y`

## Ollama Benchmark

On systems where Ollama is supported and runs well, you can run the `obench.sh` script directly. It can run a predefined benchmark on Ollama one to many times, and generate an average score.

For a quick installation of Ollama, try:

```
curl -fsSL https://ollama.com/install.sh | sh
```

> If you're not running Linux, [download Ollama](https://ollama.com/download/mac) from the official site.

Verify you can run `ollama` with a given model:

```
ollama run llama3.2:3b
```

Then run this benchmark script, for three runs, summarizing the data in a Markdown table:

```
./obench.sh -m llama3.2:3b -c 3 --markdown
```

Uninstall Ollama following the [official uninstall instructions](https://github.com/ollama/ollama/blob/main/docs/linux.md#uninstall).

### Ollama benchmark CLI Options

```
Usage: ./obench.sh [OPTIONS]
Options:
 -h, --help      Display this help message
 -d, --default   Run a benchmark using some default small models
 -m, --model     Specify a model to use
 -c, --count     Number of times to run the benchmark
 --ollama-bin    Point to ollama executable or command (e.g if using Docker)
 --markdown      Format output as markdown
```

## Findings

All resorts are sorted by token generation rate (tg), listed here as 'Eval Rate', in descending order. Eventually I may find a better way to sort these findings, and include more data. For now, click through the System name to find all the test details.

### DeepSeek R1 14b

| System | CPU/GPU | Eval Rate | Power (Peak) |
| :--- | :--- | :--- | :--- |
| [Intel 265K Custom PC (Nvidia RTX 4090)](https://github.com/geerlingguy/ai-benchmarks/issues/43) | GPU | 92.49 Tokens/s | 464.2W |
| [Mac Studio (M5 Ultra 256GB)](https://github.com/geerlingguy/ai-benchmarks/issues/69) | GPU | 90.25 Tokens/s | 257W<sup>2</sup> |
| [Pi CM5 - 16GB (Nvidia RTX 4090<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/43) | GPU | 83.31 Tokens/s | 397.5W |
| [Intel 265K Custom PC (Nvidia RTX 3080 Ti)](https://github.com/geerlingguy/ai-benchmarks/issues/39) | GPU | 70.74 Tokens/s | 495W |
| [Pi CM5 - 16GB (Nvidia RTX 3080 Ti<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/39) | GPU | 67.74 Tokens/s | 476W |
| [Radxa Orion O6 - 16GB (Nvidia RTX 3080 Ti)](https://github.com/geerlingguy/ai-benchmarks/issues/13) | GPU | 64.58 Tokens/s | 465W |
| [Intel 265K Custom PC (AMD Radeon AI Pro R9700)](https://github.com/geerlingguy/ai-benchmarks/issues/35) | GPU | 53.72 Tokens/s | 330.8W |
| [Mac Studio (M3 Ultra 512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/42) | GPU | 51.85 Tokens/s | 227W |
| [Intel 265K Custom PC (Nvidia RTX 4070 Ti)](https://github.com/geerlingguy/ai-benchmarks/issues/45) | GPU | 49.74 Tokens/s | 311.1W |
| [Pi CM5 - 16GB (Nvidia RTX 4070 Ti<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/45) | GPU | 48.24 Tokens/s | 253W |
| [Intel 265K Custom PC (Nvidia RTX 2080 Ti)](https://github.com/geerlingguy/ai-benchmarks/issues/46) | GPU | 45.06 Tokens/s | 307.8W |
| [M1 Ultra (64 GPU Core) 128GB](https://github.com/geerlingguy/ai-benchmarks/issues/48) | GPU | 41.51 Tokens/s | N/A |
| [Pi CM5 - 16GB (Nvidia RTX 2080 Ti<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/46) | GPU | 41.23 Tokens/s | 275.2W |
| [Pi CM5 - 16GB (Nvidia RTX A4000<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/36) | GPU | 36.21 Tokens/s | 162.8W |
| [M1 Ultra (48 GPU Core) 64GB](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU | 35.89 Tokens/s | N/A |
| [Intel 265K Custom PC (Nvidia RTX 3060)](https://github.com/geerlingguy/ai-benchmarks/issues/40) | GPU | 29.77 Tokens/s | 224W |
| [Pi CM5 - 16GB (Nvidia RTX 3060<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/40) | GPU | 29.40 Tokens/s | 193.7W |
| [Dell Pro Max with GB10 (Nvidia Spark)](https://github.com/geerlingguy/ai-benchmarks/issues/34) | GPU | 23.92 Tokens/s | 138.4W |
| [Pi 5 - 16GB (AMD Pro W7700<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/9) | GPU | 19.90 Tokens/s | 164W |
| [Framework Mainboard (128GB)](https://github.com/geerlingguy/ai-benchmarks/issues/21#issuecomment-3164567688) | CPU | 11.37 Tokens/s | 140W |
| [Pi CM5 - 16GB (AMD AI Pro R9700<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/35) | GPU | 7.98 Tokens/s | 279.7W |
| [Framework 13 (Ryzen AI 5 340 16GB)](https://github.com/geerlingguy/ai-benchmarks/issues/33) | CPU | 5.83 Tokens/s | 50.4W |
| [Radxa Orion O6 - 16GB](https://github.com/geerlingguy/ai-benchmarks/issues/13) | CPU | 4.33 Tokens/s | 34.7W |
| [Minisforum MS-R1](https://github.com/geerlingguy/ai-benchmarks/issues/32) | CPU | 3.39 Tokens/s | 38.4W |
| [MetaComputing AI PC Framework 13 Mainboard](https://github.com/geerlingguy/ai-benchmarks/issues/51) | CPU | 3.25 Tokens/s | 32W |
| [GMKtek G3 Plus (Intel N150) - 16GB](https://github.com/geerlingguy/ai-benchmarks/issues/12) | CPU | 2.13 Tokens/s | 30.3W |
| [Pi 5 - 16GB](https://github.com/geerlingguy/ai-benchmarks/issues/7) | CPU | 1.20 Tokens/s | 13.0W |

<sup>2</sup> Estimated, not measured at the wall: the peak from the Mac's own power sensor, plus 8% for losses in the power supply.

### DeepSeek R1 671b

| System | CPU/GPU | Eval Rate | Power (Peak) |
| :--- | :--- | :--- | :--- |
| [Mac Studio (M3 Ultra 512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/42) | GPU | 19.89 Tokens/s | 261.8W |
| [AmpereOne A192-32X - 512GB](https://github.com/geerlingguy/ai-benchmarks/issues/10) | CPU | 4.18 Tokens/s | 477W |

### gpt-oss 20b

| System | CPU/GPU | Eval Rate | Power (Peak) |
| :--- | :--- | :--- | :--- |
| [Intel 265K Custom PC (Nvidia RTX 4090)](https://github.com/geerlingguy/ai-benchmarks/issues/43) | GPU | 279.65 Tokens/s | 509.1W |
| [Mac Studio (M5 Ultra 256GB)](https://github.com/geerlingguy/ai-benchmarks/issues/69) | GPU | 214.43 Tokens/s | 278W<sup>2</sup> |
| [Pi CM5 - 16GB (Nvidia RTX 4090<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/43) | GPU | 189.09 Tokens/s | 322.1W |
| [Intel 265K Custom PC (AMD Radeon AI Pro R9700)](https://github.com/geerlingguy/ai-benchmarks/issues/35) | GPU | 163.26 Tokens/s | 332.9W |
| [Intel 265K Custom PC (Nvidia RTX 4070 Ti)](https://github.com/geerlingguy/ai-benchmarks/issues/45) | GPU | 163.14 Tokens/s | 298.7W |
| [Pi CM5 - 16GB (Nvidia RTX 3080 Ti<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/39) | GPU | 143.73 Tokens/s | 434W |
| [Pi CM5 - 16GB (Nvidia RTX 4070 Ti<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/45) | GPU | 132.88 Tokens/s | 235W |
| [Mac Studio (M3 Ultra 512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/42) | GPU | 115.29 Tokens/s | 227W |
| [M1 Ultra (64 GPU Core) 128GB](https://github.com/geerlingguy/ai-benchmarks/issues/48) | GPU | 100.43 Tokens/s | N/A |
| [Intel 265K Custom PC (Nvidia RTX A4000)](https://github.com/geerlingguy/ai-benchmarks/issues/36) | GPU | 93.55 Tokens/s | 199.4W |
| [Pi CM5 - 16GB (Nvidia RTX A4000<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/36) | GPU | 90.68 Tokens/s | 163W |
| [Dell Pro Max with GB10 (Nvidia Spark)](https://github.com/geerlingguy/ai-benchmarks/issues/34) | GPU | 87.97 Tokens/s | 122.8W |
| [Intel 265K Custom PC (Nvidia RTX 3060)](https://github.com/geerlingguy/ai-benchmarks/issues/40) | GPU | 83.96 Tokens/s | 229.3W |
| [Pi CM5 - 16GB (Nvidia RTX 3060<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/40) | GPU | 79.14 Tokens/s | 180.9W |
| [Pi CM5 - 16GB (AMD Radeon AI Pro R9700<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/35) | GPU | 19.59 Tokens/s | 318.4W |
| [MetaComputing AI PC Framework 13 Mainboard](https://github.com/geerlingguy/ai-benchmarks/issues/51) | CPU | 8.52 Tokens/s | 27W |

<sup>2</sup> Estimated, not measured at the wall: the peak from the Mac's own power sensor, plus 8% for losses in the power supply.

### Llama 3.2:3b

| System | CPU/GPU | Eval Rate | Power (Peak) |
| :--- | :--- | :--- | :--- |
| [Intel 265K Custom PC (Nvidia RTX 4090)](https://github.com/geerlingguy/ai-benchmarks/issues/43) | GPU | 334.67 Tokens/s | 261.9W |
| [Mac Studio (M5 Ultra 256GB)](https://github.com/geerlingguy/ai-benchmarks/issues/69) | GPU | 282.01 Tokens/s | 224W<sup>2</sup> |
| [Intel 13900K (Nvidia 5090)](https://github.com/geerlingguy/ai-benchmarks/pull/18) | GPU | 271.40 Tokens/s | N/A |
| [Intel 265K Custom PC (Nvidia RTX 3080 Ti)](https://github.com/geerlingguy/ai-benchmarks/issues/39) | GPU | 263.24 Tokens/s | 495W |
| [Ryzen 9 7900X (Nvidia 4090)](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU | 237.05 Tokens/s | N/A |
| [Pi CM5 - 16GB (Nvidia RTX 4090<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/43) | GPU | 235.61 Tokens/s | 290.2W |
| [Intel 13900K (Nvidia 4090)](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU | 216.48 Tokens/s | N/A |
| [Pi CM5 - 16GB (Nvidia RTX 3080 Ti<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/39) | GPU | 208.50 Tokens/s | 394W |
| [Ryzen 9 7950X (Nvidia 4080)](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU | 204.45 Tokens/s | N/A |
| [M4 Mac mini - 32GB (AMD RX 9070 XT)](https://github.com/geerlingguy/ai-benchmarks/issues/67) | GPU | 199.39 Tokens/s | N/A |
| [Ryzen 9 7950X (Nvidia 4070 Ti Super)](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU | 198.95 Tokens/s | N/A |
| [Intel 265K Custom PC (Nvidia RTX 4070 Ti)](https://github.com/geerlingguy/ai-benchmarks/issues/45) | GPU | 196.15 Tokens/s | 266.9W |
| [Intel 265K Custom PC (AMD Radeon AI Pro R9700)](https://github.com/geerlingguy/ai-benchmarks/issues/35) | GPU | 195.91 Tokens/s | 333.8W |
| [System76 Thelio Astra on macOS (AMD RX 9070 XT)](https://github.com/geerlingguy/ai-benchmarks/issues/67) | GPU | 190.36 Tokens/s | N/A |
| [Intel 265K Custom PC (Nvidia RTX 2080 Ti)](https://github.com/geerlingguy/ai-benchmarks/issues/46) | GPU | 180.38 Tokens/s | 257.8W |
| [Pi CM5 - 16GB (Nvidia RTX 4070 Ti<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/45) | GPU | 166.06 Tokens/s | 228W |
| [Ryzen 9 5950X (Nvidia 4070)](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU | 160.72 Tokens/s | N/A |
| [Pi 5 running macOS (AMD RX 9070 XT)](https://github.com/geerlingguy/ai-benchmarks/issues/67) | GPU | 159.19 Tokens/s | N/A |
| [Pi CM5 - 16GB (Nvidia RTX 2080 Ti<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/46) | GPU | 155.06 Tokens/s | 258.2W |
| [Mac Studio (M3 Ultra 512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/42) | GPU | 154.60 Tokens/s | 223W |
| [Intel 265K Custom PC (Nvidia RTX A4000)](https://github.com/geerlingguy/ai-benchmarks/issues/36) | GPU | 149.44 Tokens/s | 269.2W |
| [Pi CM5 - 16GB (Nvidia RTX A4000<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/36) | GPU | 134.47 Tokens/s | 162.7W |
| [Ryzen 9 9950X (AMD 7900 XT)](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU | 131.2 Tokens/s | N/A |
| [M1 Ultra (64 GPU Core) 128GB](https://github.com/geerlingguy/ai-benchmarks/issues/48) | GPU | 127.6 Tokens/s | N/A |
| [Intel 265K Custom PC (Nvidia RTX 3060)](https://github.com/geerlingguy/ai-benchmarks/issues/40) | GPU | 122.85 Tokens/s | 214W |
| [Pi CM5 - 16GB (Nvidia RTX 3060<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/40) | GPU | 112.77 Tokens/s | 192.3W |
| [Pi 5 running macOS (AMD Pro W7700)](https://github.com/geerlingguy/ai-benchmarks/issues/63) | GPU | 109.83 Tokens/s | 185W |
| [M1 Ultra (48 GPU Core) 64GB](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU | 108.67 Tokens/s | N/A |
| [Pi 500+ - 16GB (AMD RX 7900 XT<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/23) | GPU | 108.58 Tokens/s | 315W |
| [Dell Pro Max with GB10 (Nvidia Spark)](https://github.com/geerlingguy/ai-benchmarks/issues/34) | GPU | 97.93 Tokens/s | 128.5W |
| [System76 Thelio Astra (Nvidia A4000)](https://github.com/geerlingguy/ai-benchmarks/issues/5) | GPU | 90.92 Tokens/s | 244W |
| [Pi 500+ - 16GB (AMD RX 9070 XT<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/25) | GPU | 89.63 Tokens/s | 304W |
| [System76 Thelio Astra (AMD Pro W7700<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/5) | GPU | 89.31 Tokens/s | 261W |
| [Framework Mainboard (128GB)](https://github.com/geerlingguy/ai-benchmarks/issues/21#issuecomment-3164568218) | GPU | 88.14 Tokens/s | 133W |
| [Pi CM5 - 16GB (AMD AI Pro R9700<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/35) | GPU | 77.54 Tokens/s | 281W |
| [Minisforum MS-R1](https://github.com/geerlingguy/ai-benchmarks/issues/32) (Nvidia RTX A2000) | GPU | 71.36 Tokens/s | 94.3W |
| [System76 Thelio Astra on macOS (AMD RX 580)](https://github.com/geerlingguy/ai-benchmarks/issues/58) | GPU | 62.40 Tokens/s | 302W |
| M1 Max Mac Studio (10 core - 64GB) | GPU | 59.38 Tokens/s | N/A |
| [Pi 5 - 8GB (AMD Pro W7700<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/9) | GPU | 56.14 Tokens/s | 145W |
| [Pi 5 running macOS (AMD RX 580 8GB)](https://github.com/geerlingguy/ai-benchmarks/issues/58) | GPU | 54.45 Tokens/s | 147W |
| [Pi 5 - 8GB (AMD RX 6700 XT<sup>1</sup>) 12GB](https://github.com/geerlingguy/ai-benchmarks/issues/1) | GPU | 49.01 Tokens/s | 94W |
| [Pi 5 - 8GB (AMD RX 7600<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/1) | GPU | 48.47 Tokens/s | 156W |
| [Pi 500+ - 16GB (Intel Arc B580<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/26) | GPU | 47.38 Tokens/s | 146W |
| [M4 Mac mini (10 core - 32GB)](https://github.com/geerlingguy/ai-benchmarks/issues/2) | GPU | 41.31 Tokens/s | 30.1W |
| [Pi 5 - 8GB (AMD RX 6500 XT<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/1) | GPU | 39.82 Tokens/s | 88W |
| [HiFive Premier P550 (AMD RX 580)](https://github.com/geerlingguy/ai-benchmarks/issues/20) | GPU | 36.23 Tokens/s | 150W |
| [System76 Thelio Astra (Nvidia A400)](https://github.com/geerlingguy/ai-benchmarks/issues/5) | GPU | 35.51 Tokens/s | 167W |
| [Pi 5 running macOS (AMD RX 460 4GB)](https://github.com/geerlingguy/ai-benchmarks/issues/56) | GPU | 29.99 Tokens/s | 106.1W |
| [Pi 500+ - 16GB (Intel Arc Pro B50<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/27) | GPU | 29.80 Tokens/s | 78.5W |
| [Dell XPS 13 (Intel Core 5 320<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/52) | iGPU | 23.88 Tokens/s | 14W |
| [AmpereOne A192-32X (512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/10) | CPU | 23.52 Tokens/s | N/A |
| [Framework 13 (Ryzen AI 5 340)](https://github.com/geerlingguy/ai-benchmarks/issues/33) | CPU | 23.81 Tokens/s | 51.1W |
| [Pi 500+ - 16GB (Intel Arc A310 ECO<sup>1</sup>)](https://github.com/geerlingguy/ai-benchmarks/issues/29) | GPU | 13.36 Tokens/s | 50W |
| [MetaComputing AI PC Framework 13 Mainboard](https://github.com/geerlingguy/ai-benchmarks/issues/51) | CPU | 13.10 Tokens/s | 29W |
| [Radxa Dragon Q8B](https://github.com/geerlingguy/ai-benchmarks/issues/54) | CPU | 12.30 Tokens/s | 24.3W |
| [Minisforum MS-R1](https://github.com/geerlingguy/ai-benchmarks/issues/32) | CPU | 12.12 Tokens/s | 35W |
| [GMKtec G3 Plus (Intel N150) - 16GB](https://github.com/geerlingguy/ai-benchmarks/issues/12) | CPU | 9.06 Tokens/s | 26.4W |
| [Pi 500+ - 16GB](https://github.com/geerlingguy/ai-benchmarks/issues/24) | CPU | 5.55 Tokens/s | 13W |
| [Pi 5 - 16GB](https://github.com/geerlingguy/ai-benchmarks/issues/7) | CPU | 4.88 Tokens/s | 11.9W |
| [Pi 5 - 8GB](https://github.com/geerlingguy/ai-benchmarks/issues/1) | CPU | 4.61 Tokens/s | 13.9W |
| [Pi 400 - 4GB](https://github.com/geerlingguy/ai-benchmarks/commit/96bab78f2a8e6c996c6810c5e2119274e3eb401a) | CPU | 1.60 Tokens/s | 6W |
| [Dell Optiplex 780 (C2Q Q8400)](https://github.com/geerlingguy/ai-benchmarks/issues/31) | CPU | 1.09 Tokens/s | 146W |
| [DC-ROMA Mainboard II (8-core RISC-V)](https://github.com/geerlingguy/ai-benchmarks/issues/28) | CPU | 0.31 Tokens/s | 30.6W |
| [HiFive Premier P550 (4-core RISC-V)](https://github.com/geerlingguy/ai-benchmarks/issues/17) | CPU | 0.24 Tokens/s | 13.5W |

<sup>2</sup> Estimated, not measured at the wall: the peak from the Mac's own power sensor, plus 8% for losses in the power supply.

### Llama 3.1:70b

| System | CPU/GPU | Eval Rate | Power (Peak) |
| :--- | :--- | :--- | :--- |
| [Mac Studio (M5 Ultra 256GB)](https://github.com/geerlingguy/ai-benchmarks/issues/69) | GPU | 23.65 Tokens/s | 311W<sup>2</sup> |
| [Mac Studio (M3 Ultra 512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/42) | GPU | 14.08 Tokens/s | 243W |
| [M1 Ultra (64 GPU Core) 128GB](https://github.com/geerlingguy/ai-benchmarks/issues/48) | GPU | 9.84 Tokens/s | N/A |
| M1 Max Mac Studio (10 core - 64GB) | GPU | 7.25 Tokens/s | N/A |
| [Framework Desktop Mainboard (395+)](https://github.com/geerlingguy/ai-benchmarks/issues/21) | GPU/CPU | 4.97 Tokens/s | 133W |
| [Dell Pro Max with GB10 (Nvidia Spark)](https://github.com/geerlingguy/ai-benchmarks/issues/34) | GPU | 4.71 Tokens/s | 156W |
| [AmpereOne A192-32X (512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/10) | CPU | 3.86 Tokens/s | N/A |
| [Ryzen 9 7900X (Nvidia 4090)](https://github.com/geerlingguy/ai-benchmarks/pull/11) | GPU/CPU | 3.10 Tokens/s | N/A |
| [Raspberry Pi CM5 Cluster (10x 16GB)](https://github.com/geerlingguy/beowulf-ai-cluster/issues/6#issuecomment-3238338502) | CPU | 0.85 Tokens/s | 70W |
| [Minisforum MS-R1](https://github.com/geerlingguy/ai-benchmarks/issues/32) | CPU | 0.77 Tokens/s | 38.2W |

<sup>1</sup> These GPUs were tested using `llama.cpp` with Vulkan support.<br>
<sup>2</sup> Estimated, not measured at the wall: the peak from the Mac's own power sensor, plus 8% for losses in the power supply.

### Llama 3.1:405b

| System | CPU/GPU | Eval Rate | Power (Peak) |
| :--- | :--- | :--- | :--- |
| [Mac Studio (M3 Ultra 512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/42) | GPU | 1.96 Tokens/s | 256.4W |
| [AmpereOne A192-32X (512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/10) | CPU | 0.90 Tokens/s | N/A |
| [Framework Mainboard Cluster (512GB)](https://github.com/geerlingguy/ai-benchmarks/issues/21#issuecomment-3164569199) | GPU | 0.71 Tokens/s | N/A |

## Further Reading

These benchmarks are in no way comprehensive, and I normally only compare _one aspect_ of generative AI performance—inference tokens per second. There are _many other_ aspects that are as important (or more important) my benchmarking does _not_ cover, though sometimes I get deeper into the weeds in individual issues.

See [All about Timing: A quick look at metrics for LLM serving](https://isaac-chung.github.io/blog/llm-serving) for a good overview of other metrics you may want to compare.

## Author

This benchmark was originally based on an upstream project focused only on Ollama [tabletuser-blogspot/ollama-benchmark](https://github.com/tabletuser-blogspot/ollama-benchmark). This fork is maintained by [Jeff Geerling](https://www.jeffgeerling.com).
