# AGENTS.md

## Scope
These instructions apply to the entire repository. They define the architectural, stylistic, testing, security, and operational conventions for coding agents working on this Foundry/Solidity project.

## Repository Overview
This is a Foundry-based Solidity repository (`forge`, `cast`, `anvil`, `chisel`).
- `src/` — Core contracts, organized into subdirectories as needed (e.g., `src/interfaces/`, `src/libraries/` or `src/lib/`).
- `test/` — Foundry unit, integration, fuzz, and invariant tests (e.g., `test/mocks/` or `test/utils/`, `test/invariants/`).
- `script/` — Deployment and operational scripts (e.g., `script/Deploy.s.sol`).
- `dependencies/` — Soldeer-managed dependencies pinned in `foundry.toml` and `soldeer.lock`, resolved via `remappings.txt`.
- `deployments.json` — Canonical record of deployed contract addresses (when used).
- `broadcast/` — Timestamped Foundry broadcast artifacts for testnet and mainnet deployments (local Anvil `31337/`, `dry-run/`, `*-latest/`, `run-latest*`, and `*.recovery.lock` files are gitignored).
- `.temp/` — Scratch directory permitted by `fs_permissions` in `foundry.toml`.

Check `foundry.toml`, `Makefile`, `remappings.txt`, and `README.md` for project-specific configuration and targets before making changes.

## Dependencies & Libraries
- **Prefer audited libraries over custom primitives:**
  - **OpenZeppelin Contracts** (`@openzeppelin/contracts`, and `@openzeppelin/contracts-upgradeable` for clones/proxies): Default choice for standard implementations (`ERC20`, `ERC721`, `ERC1155`, `ERC2981`, `Ownable2Step`, `AccessControl`, `Pausable`, `ReentrancyGuardTransient` / `ReentrancyGuard`, `SafeERC20`, `Clones`, `Math`, `SafeCast`, `MerkleProof`, `Strings`).
  - **Solady** (`solady`): Preferred for gas-optimized math, cryptography, or safe-transfer utilities when high-level Solidity remains clean and readable.
- **Soldeer only:** Use Soldeer-managed imports from `dependencies/` via `remappings.txt`. Do not introduce git submodules (`lib/`), npm packages, or manually vendored dependencies.
- **Version stability:** Match the pinned dependency versions and import path conventions already in `foundry.toml` and `remappings.txt`. Do not upgrade dependencies as a side effect.
- **Install/refresh:** Use `make install` (`forge soldeer install`) to install dependencies; run `make update` only when a dependency refresh is explicitly intended.

## Solidity Coding Standards & Style

### Pragma, License, and Imports
- Include an `SPDX-License-Identifier` header in every Solidity file.
- Pin an exact Solidity compiler version (`pragma solidity 0.8.x;`) matching the repository's existing contracts and `foundry.toml` (`auto_detect_solc = true`); avoid floating pragmas in deployable contracts.
- Always use named imports (`import {Contract} from "...";`), grouped with external dependencies first, followed by local contracts, interfaces, and libraries.

### File & Contract Ordering
Follow the OpenZeppelin Solidity Style Guide:
- **File order:** `pragma` -> `import` statements -> file-level types -> interfaces & libraries -> contracts.
- **Contract internal order:**
  1. Types & libraries (`struct`, `enum`, `using ... for ...`)
  2. Constants & immutables
  3. Mutable storage variables (pack structs/slots deliberately when gas matters and comment slot layout)
  4. Events
  5. Custom errors
  6. Modifiers
  7. Constructor (and `initialize` for clone/proxy implementations)
  8. External functions (`receive`, `fallback`, state-changing, `view`, `pure`)
  9. Public functions
  10. Internal functions
  11. Private functions

### Section Banners
Organize contracts, interfaces, libraries, scripts, and tests into clear logical sections using 76-character slash banners with an `UPPERCASE` title (omit empty sections, or match an existing file's banner width when editing legacy files):

```solidity
////////////////////////////////////////////////////////////////////////////
// TYPES & LIBRARIES
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// STORAGE
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// EVENTS
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// ERRORS
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// MODIFIERS
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// CONSTRUCTOR
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// EXTERNAL FUNCTIONS
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// PUBLIC FUNCTIONS
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// INTERNAL FUNCTIONS
////////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////////
// PRIVATE FUNCTIONS
////////////////////////////////////////////////////////////////////////////
```

### Naming & NatSpec
- `CapWords` for contracts, interfaces (`I<Name>`), libraries, structs, enums, events, and custom errors.
- `mixedCase` for functions, modifiers, and mutable state/local variables.
- `UPPER_CASE_WITH_UNDERSCORES` for `constant` and `immutable` variables.
- Leading underscore (`_var`, `_func`) for `internal` and `private` state variables and functions.
- Trailing underscore (`param_`) or descriptive names (`newOwner`, `initOwner`) for parameters that would otherwise shadow state variables.
- Prefer named mapping parameters (e.g., `mapping(address user => uint256 balance)`) for readability.
- Write complete NatSpec (`@title`, `@notice`, `@dev`, `@param`, `@return`, or `@inheritdoc`) on all contracts, interfaces, libraries, public/external functions, events, custom errors, and non-obvious storage variables.

## Implementation & Security Rules
- **Custom errors exclusively:** Do not use string `require(cond, "...")` or `revert("...")`. Prefer explicit conditional reverts:
  ```solidity
  if (amount == 0) revert ZeroAmount();
  ```
- **Avoid inline assembly:** Keep logic explicit, readable, and easy to audit. Do not write `assembly { ... }` blocks unless already established in nearby code or strictly required; prefer audited library helpers.
- **Checks-Effects-Interactions (CEI):** Strictly follow CEI in all state-changing functions, and guard external value-transfer or callback entrypoints with `ReentrancyGuardTransient` (or `ReentrancyGuard`) where appropriate.
- **Explicit visibility:** Explicitly declare visibility on all functions and state variables.
- **Ownership & access control:** Prefer `Ownable2Step` over single-step `Ownable` for contract ownership. Treat changes to authorization, roles, value transfers, accounting, state mutation, external calls, and upgrade/proxy paths as high risk.
- **Safe math, casting, and transfers:** Rely on Solidity 0.8+ overflow checks, use `SafeCast` / `SafeCastLib` for downcasting and `Math.mulDiv` for precision-sensitive math, and use `SafeERC20` for ERC-20 transfers. For ETH payouts to potentially untrusted recipients, avoid `transfer`/`send` and design for failure handling (e.g., pull-over-push credits or bounded-gas transfers where appropriate).
- **Clone / proxy safety:** Always call `_disableInitializers()` in the implementation contract constructor so implementations cannot be initialized directly.
- **Validation & compatibility:** Validate zero addresses and boundary conditions, preserve permanent/irreversible state semantics, and preserve public interfaces, storage layout, events, custom errors, and ERC-165 (`supportsInterface`) compatibility unless a breaking change is explicitly requested.
- **Scoped changes:** Avoid broad refactors in security-sensitive code unless required by the task.

## Build, Test, and Analysis Commands
Prefer the repository's `Makefile` targets when defined; otherwise fall back to `forge` commands:
- **Install dependencies:** `make install` (`forge soldeer install`)
- **Format:** `make fmt` (`forge fmt`) — run before completing any task.
- **Build & contract sizes:** `make build` (`forge build --sizes`) — ensure zero compiler warnings in `src/` and verify contracts stay within EIP-170 size limits.
- **Clean build:** `make clean-build`
- **Quick tests (256 fuzz runs):** `make test-quick`
- **Standard test suite (1024 fuzz runs):** `make test-std`
- **Deep fuzzing (10,000 fuzz runs):** `make test-fuzz`
- **Gas report:** `make test-gas` (add target contracts to `gas_reports` in `foundry.toml` as the project grows)
- **Coverage:** `make test-cov` (`forge coverage --no-match-coverage "(script|test)"`)
- **Invariant tests (when present):** `forge test --mc Invariant`
- **Static analysis:** Run Slither (e.g., `slither . --filter-path "dependencies/"` or a configured `make analyze` target) before concluding security-relevant work when available.

## Testing Standards
- Add or update Foundry tests for every behavioral contract change, targeting thorough line, statement, and branch coverage across `src/`.
- **Structure:**
  - Place unit/fuzz tests in `test/<ContractName>.t.sol` (or `test/fuzz/`, `test/edge/` for larger suites).
  - Place shared base fixtures in `test/<Project>TestBase.sol` and mocks in `test/mocks/` or `test/utils/`.
  - Place stateful invariant suites and handlers in `test/invariants/` (registering handlers with `targetContract` / `targetSelector`).
  - Use the same slash section headers in test files (`STORAGE`, `SETUP`, `UNIT TESTS`, `FUZZ TESTS`, `INVARIANT TESTS`, `HELPERS`).
- **Naming:**
  - `test_<FunctionName>_<ExpectedBehavior>()` (or clear `test_<behavior>()`) for unit/happy-path tests.
  - `test_RevertWhen_<Condition>()` for revert paths, asserting custom errors with `vm.expectRevert(ContractName.CustomError.selector)` or `abi.encodeWithSelector(...)`.
  - `testFuzz_<Behavior>()` for stateless fuzz tests.
  - `invariant_<Property>()` for stateful invariants (solvency, supply conservation, custody, state-machine rules).
- **Assertions & rigor:**
  - Assert emitted events explicitly with `vm.expectEmit(...)` on state-changing paths where events are part of the interface.
  - Prefer contract constants, selectors, custom errors, and event declarations over hard-coded literals.
  - Keep fuzz tests deterministic; constrain inputs with `bound(...)` or `vm.assume(...)` (prefer `bound(...)` where practical to avoid excessive rejections).
  - Test clone/proxy initialization and disabled-initializer behavior (`Initializable.InvalidInitialization.selector`) when touching deployable implementations.
  - Cover adversarial edge cases: unauthorized callers, zero addresses, boundary values, reverting/griefing receivers, reentrancy, and non-standard tokens where applicable.

## Deployment and Environment
- Use Foundry scripts in `script/` (and corresponding `Makefile` targets when configured).
- For deterministic cross-chain deployments (CREATE2 / CreateX CREATE3), verify `block.chainid`, validate salts, check that target addresses have no existing code before deploying, and verify contracts on explorers after deployment.
- Never commit private keys, RPC secrets, hardware wallet configs, or populated `.env` files; keep placeholders in `.env.example`.
- Treat `deployments.json` as the canonical source for recorded deployments, and commit timestamped testnet/mainnet `broadcast/` artifacts (excluding ignored `31337/`, `dry-run/`, `*-latest/`, `run-latest*`, and `*.recovery.lock` files) only when explicitly performing deployments.
- Do not run `--broadcast` or live-deployment targets unless explicitly requested.

## Generated and Local Artifacts
- Do not edit `out/`, `cache/`, `broadcast/`, `dependencies/`, or generated coverage/gas artifacts by hand (timestamped testnet/mainnet logs under `broadcast/` are generated by Foundry during deployments and tracked as deployment history).
- Keep diffs strictly scoped to source, tests, scripts, docs, and configuration relevant to the task.
