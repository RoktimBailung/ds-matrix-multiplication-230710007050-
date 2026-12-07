# Single-System vs Two-System Matrix Multiplication (20x20)

**Course:** Distributed Systems
**Name:** Roktim Kumar Bailung  |  **Roll No:** 230710007050

A Python (standard library only, sockets) program that multiplies two 20x20 matrices
1. on a single system, and
2. in a distributed way, by splitting the rows of Matrix A across two systems,

then prints both execution times for comparison.

## Files

| File | Purpose |
|------|---------|
| `common.py` | Shared helpers: JSON + length-prefix messaging, `multiply()` |
| `worker.py` | Worker server. Receives rows of A + matrix B, multiplies, sends result back |
| `main.py` | Generates matrices, runs single-system and distributed multiplication, prints comparison |

Requires Python 3.7+. No extra packages.

## How it was tested

Only one machine (a Mac) was available, so the two "systems" were simulated on the same
computer using **localhost (`127.0.0.1`)**. Each worker runs as a separate process in its
own terminal and communicates over real TCP sockets, exactly as it would on two machines.

## How to run (one machine, localhost)

Open the folder in VS Code and use the integrated terminal.

**Terminal 1 - start the worker:**
```bash
python3 worker.py 5001
```
It prints `Worker listening on port 5001`. Leave it running.

**Terminal 2 (click `+`) - run the main program:**
```bash
python3 main.py 127.0.0.1:5001
```
Here the main program computes the first 10 rows locally (System 1) and the worker
computes the remaining 10 rows (System 2).

**Optional - two workers (both halves sent over the network):**
```bash
# Terminal 1
python3 worker.py 5001
# Terminal 2
python3 worker.py 5002
# Terminal 3
python3 main.py 127.0.0.1:5001 127.0.0.1:5002
```

Stop a worker with `Ctrl + C`.

## Running on two real machines (optional)

1. Connect both machines to the same Wi-Fi/LAN and copy all files to both.
2. On the second machine, find its IP (`ifconfig` on Mac/Linux, `ipconfig` on Windows).
3. Run `python3 worker.py 5001` on the second machine (allow Python through its firewall).
4. On the first machine run `python3 main.py <second-machine-ip>:5001`.

Output

Screenshots: output1.png, output2.png


## How it works

1. **Split:** Matrix A (20x20) is divided into the first 10 rows and the last 10 rows.
   Each half is sent with the whole of Matrix B, because every output row needs all columns of B.
2. **Serialize and send:** The data is converted to JSON, encoded to bytes, and sent over a TCP
   socket with a 4-byte length prefix so the receiver knows how many bytes to read.
3. **Compute:** Each side multiplies its 10x20 slice by the 20x20 matrix B, giving a 10x20 partial result.
4. **Merge:** The partial results are sent back, deserialized and joined (top + bottom) into the final 20x20 matrix.
   The program checks that it equals the single-system result (`Results match: True`).

The distributed time includes connection setup, network transfer, computation and merging.

## Why 20x20 is slower on two systems

- The multiplication is only about 8,000 operations and finishes in under a millisecond.
- The distributed run adds fixed overhead: opening TCP connections, JSON encoding/decoding,
  sending and receiving data, and thread start-up. This costs more than the computation it saves.
- On a real Wi-Fi/LAN, network latency adds even more delay.

## When distributed execution becomes faster

- Computation grows as O(n^3), while the data transferred grows only as O(n^2).
- For large matrices (hundreds or thousands per side), computation dominates the transfer cost,
  so splitting the work across machines reduces total time.
- It also helps when the data is too large for one machine's memory.
