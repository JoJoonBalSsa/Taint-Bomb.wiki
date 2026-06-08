# Welcome to the Taint-Bomb wiki!
This page is containing contents that how to participate developing Taint-Bomb. 

## Taint-Bomb workflow
### 1. Pre-task before obfuscate
OS check(Windows / macOS / Linux) -> delete previous obfuscated directory -> copy project directory -> parse hash info -> copy python scripts for plugin -> prepare python venv -> install python libraries -> check build tool(gradle / maven) -> check java code syntax compatibility(Java SE 8)

### 2. Obfuscation 
Remove Comments from source code -> encrypt strings -> analyze and parse source code (taint analysis) -> run differential obfuscating guided by per-region sensitivity -> identifier obfuscation

#### Differential obfuscation pipeline
Taint analysis tags each tainted region with a sensitivity level, and `levelObfuscate.py` (`LevelObfuscation`) applies a *cumulative* transformation chain per region:

- **Sensitivity 1 (low):** skipped.
- **Sensitivity 2 (medium):** operator obfuscation -> opaque predicate insertion (x1) -> string split encoding.
- **Sensitivity 3 (high):** operator obfuscation -> control-flow flattening -> method splitting -> opaque predicate insertion (x2) -> string split encoding -> dummy code insertion.

Operator, method (control-flow flattening + method splitting) and dummy transforms are individually toggleable from the Configuration tab and passed into `LevelObfuscation` as flags.

#### Transformation modules
- `operationObfuscate.py` (`ObfuscateOperations`) – operator obfuscation.
- `controlFlowFlatten.py` (`ControlFlowFlatten`) – rewrites straight-line method bodies into a randomized dispatcher `switch`-loop (bails out to original on any control-flow/brace/lambda it cannot prove safe).
- `methodSplit.py` (`MethodSplit`) – method splitting.
- `opaquePredicate.py` (`OpaquePredicate`) – inserts always-false guarded junk blocks over freshly declared non-final locals, so javac cannot constant-fold them (no imports needed).
- `stringSplit.py` (`StringArraySplit`) – replaces string literals with per-string XOR-encoded `char[]` expressions; no helper class or key injection (unlike the AES-based `stringEncrypt`).
- `dumbDB.py` / `dummyInsert.py` (`DumbDB`, `InsertDummyCode`) – dummy code insertion.
- `reflectionIndirect.py` – **experimental, opt-in only.** Rewrites simple `recv.method();` void calls into reflective `Method.invoke`. Excluded from the default chain because syntax validation cannot prove its runtime/type semantics.

#### Safety net (revert-on-failure)
All transforms build Java via string/regex manipulation, so they can emit broken code. `javaValidate.py` (`safe_transform`) wraps each step's output and re-parses it with `javalang`. Each transformation runs on top of the previous *valid* code; if a step produces syntactically invalid Java, returns nothing, or raises an exception, that step is discarded and the last valid code is kept (`LevelObfuscation._safe`). Result: no transform can write broken Java or abort the whole obfuscation run.

> Note: `javalang` parsing validates **syntax only**, not javac type/symbol semantics. That is why semantics-changing transforms (e.g. reflection indirection) remain opt-in and tests should compile with `javac` rather than relying on parse success alone. 