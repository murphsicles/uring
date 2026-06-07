# uring — Linux io_uring for Zeta

**Namespace:** `@io/uring`

A pure Zeta implementation of Linux `io_uring` — a kernel asynchronous I/O
framework using submission and completion queues in shared memory.

## Overview

This package provides the full ring lifecycle entirely in Zeta, using only
the pre-existing C runtime syscall wrappers (`io_uring_setup`,
`io_uring_enter`, `mmap_alloc`, `malloc`). No new C code.

## API

```zeta
// Create a ring
let ring: Ring = Ring_new(entries, flags);

// Submit a NOP (simplest operation)
Ring_submit_nop(&ring, user_data);

// Wait for completions
Ring_wait(&ring, count);

// Read completions
let (user_data, result): (i64, i64) = Ring_cq_read(&ring);

// Cleanup
Ring_destroy(&ring);
```

## Ring struct fields

| Field | Description |
|-------|-------------|
| `fd` | io_uring file descriptor |
| `sq` | SQ ring mmap base address |
| `cq` | CQ ring mmap base address |
| `sqes` | SQE array mmap base address |
| `sq_mask` | Submission queue mask (`sq_entries - 1`) |
| `cq_mask` | Completion queue mask (`cq_entries - 1`) |

## Requirements

- Linux kernel 5.1+ (io_uring support)
- Zeta compiler (zetac)
- Runtime with `io_uring_setup`, `io_uring_enter`, `mmap_alloc`, `malloc`

## License

MIT
