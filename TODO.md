This document outlines a list of features which are yet to be added to WaffleOS and could be worked on, organised by their priority.

---

# 🔴 High Importance

- [ ] Revamp Keyboard Input
  - [ ] Improve keyboard input to use a more typical `scanf()` implementation
- [ ] Expand Minimal Standard Library
  - [ ] `exit() / perror() / strerror()`
  - [ ] `fwrite() / fread()`
  - [ ] `fgets() / fgetc() / fscanf()` & `stdin`
  - [ ] `fopen() / fclose()`
  - [ ] `fputc() / fputs() / fprintf()`
  - [ ] `atoi() / strtol()`
  - [ ] `strtok()`
  - [ ] `errno`
- [ ] Limited direct execution
  - [ ] Permissions
    - [ ] USER
    - [ ] KERNEL
  - [ ] Context switching + scheduling
  - [ ] Syscalls
    - [ ] Trap table

---

# 🟠 Medium Importance

- [ ] Standardise VGA Palette Initialisation
- [ ] Fix Filesystem Issues
- [ ] Implement Paging
- [ ] `ftell() / fseek()`
- [ ] Improve graphics
  - [ ] v8086 mode

---

# 🟡 Low Importance

- [ ] Introduce User Space Code
- [ ] `flock()`

---

# 🔵 Long-Term / Dependent Features
These are features which are either dependent on other features to be added first, or aren't necessary until WaffleOS is more developed.

- [ ] GPU Acceleration