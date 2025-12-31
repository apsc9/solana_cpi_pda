# Solana Anchor CPI & PDA Signing Example

This repository demonstrates advanced Solana development concepts using the [Anchor framework](https://www.anchor-lang.com/), specifically focusing on Cross-Program Invocations (CPI) and Program Derived Addresses (PDA).

## Overview

The project consists of two programs interacting with each other to demonstrate how authority and funds can be managed programmatically.

1.  **Program A (Initiator)**:
    *   Derives a PDA using specific seeds (`"ackee"`, `signer_key`).
    *   **System CPI**: Transfers SOL from the PDA to the user's wallet using `invoke_signed`. This proves the program can sign on behalf of the PDA to move funds.
    *   **Custom Program CPI**: Invokes `Program B`, passing the PDA along as a signer.

2.  **Program B (Target)**:
    *   Receives the invocation from Program A.
    *   Performs actions authorized by the PDA signature passed from Program A.

## Key Concepts

### PDA Signing (`invoke_signed`)
The code demonstrates how to programmatically sign a transaction on behalf of a PDA. This is essential for patterns like Vaults or Escrows where the program holds assets.

```rust
// Snippet from Program A
let signers_seeds: &[&[&[u8]]] = &[&[b"ackee", signer_addr.as_ref(), &[bump]]];

// Signing for a System Program transfer
invoke_signed(instruction, &account_infos, signers_seeds)?;
```

### Cross-Program Invocation (CPI)
Demonstrates how to construct a `CpiContext` to call another Anchor program while maintaining the PDA's signer status.

```rust
// Snippet from Program A calling Program B
let cpi_context = CpiContext::new_with_signer(
    ctx.accounts.program_b.to_account_info(),
    program_b::cpi::accounts::Initialize {
        pda_account: ctx.accounts.pda_account.to_account_info()
    },
    signers_seeds
);
program_b::cpi::initialize(cpi_context)?;
```

## Getting Started

### Prerequisites
- Rust
- Solana CLI
- Anchor CLI

### Usage

1.  **Build the programs:**
    ```bash
    anchor build
    ```

2.  **Run the tests:**
    ```bash
    anchor test
    ```