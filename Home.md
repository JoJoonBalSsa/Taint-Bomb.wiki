# Welcome to the Taint-Bomb wiki!
This page is containing contents that how to participate developing Taint-Bomb. 

## Taint-Bomb workflow
### 1. Pre-task before obfuscate
OS check(Windows / macOS / Linux) -> delete previous obfuscated directory -> copy project directory -> parse hash info -> copy python scripts for plugin -> prepare python venv -> install python libraries -> check build tool(gradle / maven) -> check java code syntax compatibility(Java SE 8)

### 2. Obfuscation 
Remove Comments from source code -> encrypt strings -> analyze and parse source code -> run differential obfuscating(operator obfuscation / method splitting / dummy code insertion) -> identifier obfuscation 