<p align="center">
  <a href="https://github.com/quicksilver-ai/quicksilver"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quicksilver-ai/style-guide/main/marks/quicksilver-on-dark.png">
    <img src="https://raw.githubusercontent.com/quicksilver-ai/style-guide/main/marks/quicksilver-on-light.png" width="240" alt="Quicksilver">
  </picture></a>
</p>

## Build your own inference engine

Quicksilver is a Zig runtime and a set of reusable packages for developers building large language model inference engines. You can control GPU dispatch directly, choose the components your model needs, and package a standalone runner with QuickPack.

### Where to start

- **[Quicksilver](https://github.com/quicksilver-ai/quicksilver)** contains the GPU runtime, kernels, serving packages, and QuickPack tooling. Start here to build an engine or add a backend.
- **[Qwen4](https://github.com/quicksilver-ai/qwen4)** shows how to assemble a standalone model runner for Apple Silicon using Metal. Follow its QuickPack manifest to see how the pieces fit together.
- **[Homebrew tap](https://github.com/quicksilver-ai/homebrew-tap)** provides formulas for installing Quicksilver tools.

For project artwork and interface components, see the [visual style guide](https://quicksilver-ai.github.io/style-guide/).
