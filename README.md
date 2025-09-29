# PlainTalk

this language is a collaboration between myself and generative ai

from my prompting, an assembly compiler and a high level language spec have been created

# PlainTalk 0.1 (Linux demo drop)

**Important:** This drop targets **Linux x86-64**. It will **not run on macOS** as-is.
It includes:

- `plaintalkc.asm`: a _minimal_ compiler implemented entirely in x86-64 assembly.
  - This demo compiler currently **emits NASM assembly** for your PlainTalk source (not a final ELF yet).
  - It demonstrates the pipeline without using any higher-level language in the compiler.
- `hello.pt`: a sample PlainTalk program.

## What works

- Parses `say "text"` lines and collects strings.
- Writes a skeleton NASM source file for a printer program.

> Note: For brevity, this minimal emitter stops short of fully encoding the string
> literals into the output NASM (it includes a clear TODO marker). I can provide a
> complete emitter (and/or direct ELF writer) in a follow-up drop if you want me to.

## Build (compiler) — Linux x86-64

```bash
nasm -felf64 plaintalkc.asm -o plaintalkc.o
ld -o plaintalkc plaintalkc.o
```

## Use

```bash
./plaintalkc hello.pt out_program.asm
nasm -felf64 out_program.asm -o out_program.o
ld -o out_program out_program.o
./out_program
```

## macOS?

This demo does **not** run on macOS. If you need a macOS (Apple Silicon) version, I can prepare a Mach-O backend or a text-emitter tailored for macOS + `clang -nostdlib` assembly linking. Say the word and I’ll ship that version.
