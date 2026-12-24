<p align="center">
  <img src="assets/header.png" width="100%" alt="Nero, Meros Basement. The Dnew logo, a flower whose roots reach below a violet ground line.">
</p>

I’m Nero, an independent developer and the founder of **Meros Basement**, my software development organization. I build programming languages, operating systems and the developer tools around them.

I mostly work on projects on my own, and community contributions are welcome.

<br>

## <img src="assets/dnew-mark.png" width="24" alt=""> Dnew

**For everyone and everything.**

A general-purpose programming language built around one idea: you describe what happens. It should stay readable for people with little programming experience, without being limited to one domain.

```dnew
Mero: Zahl ist 5
Wenn Mero größer als 3 ist:
    Sag "größer als 3"
sonst:
    Sag "klein falls nicht"
```

<sub>Dnew’s first surface syntax is German. <code>Zahl</code> is a number, <code>Wenn</code> means if, <code>sonst</code> means else, and <code>Sag</code> prints.</sub>

### Where it stands: internal alpha

There is no stable public release yet.

**Works today**

- An interpreter
- Native executables through a C backend or an early LLVM backend
- A first bootstrap stage: a compiler written in Dnew, covering a subset of the language, that compiles itself
- Package tooling with `Syntax` and project level settings with `DSA`
- Windows, and Linux tested under WSL

**Still ahead**

- A stable public release
- Full self-hosting
- Error handling within the language
- Levels that change how code is compiled
- Surface syntaxes in other languages

### Four levels, from blossom to roots

The logo carries the design: the flower is the readable side, the roots reach down toward the machine.

| Level | Design intent |
| :--- | :--- |
| `surface` | Simple and approachable, like Python or Ruby |
| `advanced` | More capability, conceptually close to Go or Node.js |
| `core` | Lower-level work, comparable to C or C++ |
| `conference` | The lowest level, near assembly and machine concepts |

These are design goals rather than finished modes. `DSA` records a project’s level, but the compiler does not yet behave differently for each one.

<br>

## <img src="assets/syntax-mark.png" width="24" alt=""> Syntax

Dnew’s package manager.

```sh
Syntax init --name my_project --git https://github.com/<owner>/<repo>
Syntax erhalte hallo   # fetch the demo package
Syntax pruefe          # check manifest and lockfile
```

The [official package index](https://github.com/direcrace/dnew-pakete) is curated. Anyone can build a package, and it gets listed through a reviewed pull request.

## ExistØS

An experimental operating system based on Arch Linux.

however i discontinued it but it will be from scratch in Dnew.

<br>

## Tools and interests

**Building with** Rust, C and LLVM, on Windows and Linux.

**Drawn to** language design, compilers, operating systems and developer tooling, along with UI/UX design, digital art and character design.

## Current focus

Keeping Dnew’s core, `Syntax` and `DSA` stable on the way from internal alpha to a release.

## How I build

> Programming should feel like expressing instructions, not deciphering syntax.

- Readability comes before convention.
- Explicit behavior beats surprises.
- Architecture stays small enough to understand.
- Every feature needs a clear purpose.

---

<p align="center"><sub>Meros Basement</sub></p>

<!-- Add website or contact links here when you want them public. -->
