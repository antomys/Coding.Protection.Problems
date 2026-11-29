<p align="center"><img src=".github/icon.png" alt="Coding.Protection.Problems icon" width="120"></p>

# Coding and protection of information problems

Solutions to problems from a "Coding and protection of information" university course, implemented as small .NET 9 console applications with Spectre.Console output and unit tests.

## Projects

| Project | What it does |
|---|---|
| `src/Diffie.Hellman` | Group Diffie-Hellman and tree-based Diffie-Hellman key agreement for n parties (a write-up PDF is included) |
| `src/Lamport.Authentication` | Lamport one-time-password authentication using a SHA-256 hash chain (write-up PDF included) |
| `src/Bloom.Filter` | Bloom filter, a probabilistic set-membership structure, with an interactive demo |
| `src/Atomic.Swap` | Simulation of a trustless cross-chain atomic swap with hashed time-locked contracts between two simulated blockchains |
| `src/Coding.Protection.Core` | Shared helpers (`ValueStringBuilder`) |
| `test/*` | xUnit-style test projects for each algorithm |

## Tech stack

C# on .NET 9 (`global.json` pins SDK 9.0.0), Spectre.Console, GitHub Actions CI (restore, build, test with coverage).

## Build and run

```bash
dotnet build Coding.Protection.Problems.sln
dotnet test
dotnet run --project src/Diffie.Hellman
dotnet run --project src/Lamport.Authentication
dotnet run --project src/Bloom.Filter
dotnet run --project src/Atomic.Swap
```

## Note

These are educational implementations for coursework, not production cryptography.
