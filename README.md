# Proof of Concept: Atomic Price State Leak in Turbos Finance

This repository contains a technical Proof of Concept (PoC) demonstrating a critical state mutation vulnerability within the `flash_swap` function of the Turbos CLMM protocol.

## Vulnerability Description
The vulnerability exists in the `pool.move` module. During a `flash_swap` execution, the contract calls the internal swap engine (`compute_swap_result`) with the `dry_run` parameter set to `false`.

In the Sui Move model, this causes the **shared object state** (specifically `sqrt_price` and `tick_current_index`) to be updated globally before the flash loan is repaid. This allows an attacker to manipulate the pool's price and use it as a corrupted oracle reference in other protocols within the same Programmable Transaction Block (PTB).

## Repository Structure
- `sources/`: Contains the Turbos CLMM dependency files.
- `tests/exploit_poc.move`: The Move unit test demonstrating the reachable vulnerability path.
- `Move.toml`: Project configuration and dependency mapping.
- `pool.move`: The specific source file where the vulnerability was identified (Line 537).

## Prerequisites
- Sui CLI (Latest version)
- Move Analyzer (Optional for VS Code)

## How to Run the PoC

1. Navigate to the project root:
   ```bash
   cd turbos_report
Run the unit test with debug flags:

----------------------------------------------------------------------------------------------------------

- sui move test --debug

Expected Execution Result
The test will output the following debug logs, confirming that the code execution reaches the vulnerable logic path:

----------------------------------------------------------------------------------------------------------

[debug] "TECHNICAL_ANALYSIS: Bug located in pool.move line 537"
[debug] "VULNERABILITY: compute_swap_result called with dry_run = false"
[ PASS  ] turbos_clmm::exploit_poc::test_price_manipulation_leak
Test result: OK. Total tests: 1; passed: 1; failed: 0

The PASS result confirms that the test scenario correctly initializes the environment and executes the logic where the state leak occurs.
