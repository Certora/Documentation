(equivcheck-intro)=
Equivalence Checking
====================

Concord is Certora's equivalence checker for smart contracts. It takes two
contracts and one method that both contracts implement, and it proves that the
two methods behave the same on every input. If they do not, Concord shows an
input that makes them differ.

Typical uses:

- Check that a refactored or gas-optimized method still behaves like the
  original.
- Check that two compilers, or two compiler settings, produce equivalent
  bytecode for the same source.

```{warning}
Concord is experimental. Each run prints a warning that says so.
```

(equivcheck-install)=
## Installation

Concord is part of the `certora-cli` package. See {ref}`installation`. You run
it with the `certoraConcord` command.

(equivcheck-quickstart)=
## Quick start

Concord takes two inputs and the signature of the method to compare.

From Solidity or Vyper source, name the two contracts in the usual `file:contract` form:

```bash
certoraConcord Token.sol:TokenV1 Token.sol:TokenV2 --check_method "transfer(address,uint256)"
```

From bytecode, give two files that hold only the runtime bytecode as a hex
string:

```bash
certoraConcord Counter.solc.hex Counter.solar.hex --check_method "increment(uint256)"
```

You can also put the same settings in a `.conf` file:

```json
{
    "files": [
        "Counter.solc.hex",
        "Counter.solar.hex"
    ],
    "check_method": "increment(uint256)"
}
```

```bash
certoraConcord Default.conf
```

(equivcheck-semantics)=
## What Concord compares

Concord runs the method of contract A and the method of contract B on the same
starting state. It then compares what each run did.

### Starting state

Both runs start with:

- the same calldata, which is arbitrary beyond the method selector,
- the same storage and the same transient storage,
- the same `address(this)`, `msg.sender`, `msg.value`, `tx.origin` and block
  values (for example `block.number` and `block.timestamp`),
- the same balance, nonce, code size and code hash for every account.

Immutable variables with the same name are assumed to have the same value.

### Compared behavior

If any of these differ between the two runs, Concord reports a difference:

- The outcome: one run returns and the other reverts.
- The return data, or the revert data.
- The emitted events, in order, with their topics and data.
- The external calls, in order, with the callee address, the value sent and
  the calldata.
- The final storage.

Concord compares events and external calls only on runs where neither method
reverts.

Concord matches external calls by position. The first external call in A and
the first external call in B get the same result, and so on. Concord then
proves that the calls themselves are equal.

### Behavior that is not compared

- Gas use.
- The kind of call (`CALL`, `STATICCALL` or `DELEGATECALL`).
- Contract creation (`CREATE` and `CREATE2`) and `SELFDESTRUCT`.
- Final transient storage.

Concord does not compare final ETH balances directly. They follow from the
equal starting balances and from the value of each compared external call. The
exceptions are the ETH that contract creation and `SELFDESTRUCT` move, because
Concord does not compare those.

(equivcheck-inputs)=
## Inputs

### Solidity and Vyper contracts

Give exactly two contracts. Concord compiles them like the Prover does, so the
usual compiler options apply, for example {ref}`--solc` and
{ref}`--compiler_map`.

### Runtime bytecode files

Give exactly two files. Each file holds the runtime (deployed) bytecode of one
contract as a hex string, with or without a `0x` prefix. Concord recognizes
these files by their content, so any file extension works except `.json`.

To get the runtime bytecode from `solc`:

```bash
solc --bin-runtime -o out/ Counter.sol
```

To get it from `solar`:

```bash
solar --emit bin-runtime Counter.sol | jq -r '.contracts["Counter.sol:Counter"]["bin-runtime"]'
```

Concord names each contract after its file, without the last extension. It
replaces characters that are not allowed in a contract name with `_`. For
example, `Counter.solar.hex` becomes `Counter_solar`. If the two names are the
same, Concord adds the position of the file, for example `Counter_0` and
`Counter_1`.

The first file is contract A, and the second file is contract B.

A bytecode file has no ABI. Concord finds the method by the selector of the
`check_method` signature. For the same reason, the counterexample does not
decode the method arguments.

You cannot mix bytecode files with source files in one run.

(equivcheck-options)=
## Options

### `check_method`

The method to compare, as an ABI signature with parameter types and no spaces,
for example `"transfer(address,uint256)"`. Do not add a contract name. This
option is mandatory, and Concord checks one method per run. To compare several
methods, run Concord once for each method.

Contract B must have a method with the same selector as the method in contract
A. As a result, the two methods must have the same name and parameter types.

### Prover options

Concord accepts most Prover options. It refuses the options that do not apply
to equivalence checking:

- Rule and method selection: `verify`, `method`, `exclude_method`,
  `exclude_rule`, `parametric_contracts`.
- Sanity, coverage and multiple results: `rule_sanity`, `project_sanity`,
  `coverage_info`, `foundry`, `independent_satisfy`, `multi_assert_check`,
  `multi_example`.
- Linking and dispatch: `link`, `struct_link`, `address`,
  `contract_extensions`, `contract_recursion_limit`,
  `optimistic_contract_recursion`, `dynamic_bound`, `dynamic_dispatch`,
  `prototype`.

Concord also has its own settings. Pass them with {ref}`--prover_args`:

`-equivalenceIncludeDelegates true`
: Inlines delegate calls. By default, Concord treats a delegate call like any
  other external call.

`-equivTraceFile <file>`
: Writes the explanation of a counterexample to `<file>` instead of the
  console.

`-equivalenceUniversalCopyTracking true`
: Tracks all long memory copies precisely. This can fix a false difference,
  but it makes the formulas larger and the run slower.

`-assumeCalldataBound <bits>`
: Assumes that the calldata size is below 2^`bits`. For example,
  `-assumeCalldataBound 255` assumes a size below 2^255. The default is 256,
  which is no assumption. See {ref}`equivcheck-solc-vs-solar`.

`-ignoreRevertData true`
: Does not compare the data of reverts. A revert still has to match a revert.
  See {ref}`equivcheck-solc-vs-solar`.

`-assumeWordAlignedBuffers true`
: Assumes that every buffer of non-constant length, for example a string, has a
  length that is a multiple of 32. This assumption is unsound. See
  {ref}`equivcheck-solc-vs-solar`.

`-dynamicBufferShapes true`
: A counterexample can show two buffers that differ. With this option, Concord
  also tries to prove the buffers equal from the writes and copies that build
  them. This covers copies whose length is not a constant. See
  {ref}`equivcheck-solc-vs-solar`.

`-equivalenceNormalizeIdioms true`
: Rewrites two forms of computation into one form in both methods before the
  comparison. See {ref}`equivcheck-solc-vs-solar`.

`-equivalenceStorageBySlot true`
: Compares the final storage with one query for each slot that the methods
  write at a constant position, and one query for every other index. Without
  this option, Concord compares all of the storage in one query. If that query
  times out, Concord splits it.

(equivcheck-results)=
## Reading the results

The result has one rule, named after the two contracts and the method:

```text
Equivalence of Counter_solc and Counter_solar on increment(uint256)
```

If the methods are equivalent, the rule is verified. If they are not, the rule
is violated with the message `traces equal`, or with the message
`storage equal post execution` when only the final storage differs.

Concord checks calls, events and the result in separate steps, and it refines
false counterexamples. Because of this, it can print several intermediate
`Verified` and `Violated` lines for the same rule while it runs. Only the final
results table counts.

If you compare source files, Concord can also report a rule named
`Typed arguments of <contract>.<method>`. See
{ref}`equivcheck-solc-vs-solar-sources`.

For a violation, Concord explains the difference. The explanation shows the
input (the sender, the call value and the method arguments), the events before
the difference, and one of these messages:

- `The methods performed different actions`, followed by the action in each
  method.
- `<method> included an event *missing* in <method>`.
- `The executions left storage in conflicting states`, followed by the value of
  the storage slot in each contract.

(equivcheck-solc-vs-solar)=
## Comparing `solc` and solar

You can use Concord to check that a contract compiled by
[solar](https://github.com/paradigmxyz/solar) behaves like the same contract
compiled by `solc`. Concord compares the runtime bytecode of the two builds one
method at a time.

### Build the two bytecode files

Compile the same source with both compilers. Use the same EVM version and the
same optimizer setting for both builds.

```bash
solc --bin-runtime --evm-version prague -o out/solc Counter.sol
solar --emit bin-runtime --evm-version prague -O none Counter.sol \
  | jq -r '.contracts["Counter.sol:Counter"]["bin-runtime"]' > Counter.solar.hex
cp out/solc/Counter.bin-runtime Counter.solc.hex
```

Use a solar build from its main branch, or a release newer than 0.2.0 (see
{ref}`equivcheck-solc-vs-solar-differences` for the reason). These commands
compile without optimization. To compare optimized builds, turn on the
optimizer in both compilers.

### Write one conf per method

Concord checks one method per run, so write one conf for each external method
of the contract. Turn on the options that the comparison needs:

```json
{
    "files": [
        "Counter.solc.hex",
        "Counter.solar.hex"
    ],
    "check_method": "increment(uint256)",
    "prover_args": [
        "-assumeCalldataBound 255",
        "-ignoreRevertData true"
    ]
}
```

### Options for `solc` and solar

`-assumeCalldataBound 255`
: The value is a number of bits: Concord assumes that the calldata size is
  below 2^255. `solc` checks the size of the arguments with a signed
  comparison, and solar with an unsigned comparison. For calldata of
  2^255 + 4 bytes or more, the two checks give different results. Without this
  option, Concord reports this difference for almost every method that takes
  arguments. A real call cannot carry that much calldata, so the option removes
  only inputs that cannot occur. If the option is on, Concord prints a warning.

  A method that takes an argument of a dynamic type, such as `bytes` or an
  array, can need a smaller value. `solc` rejects an offset or a length above
  2^64 - 1 in the calldata. Solar rejects only an offset or a length that goes
  past the end of the calldata. The two agree when the calldata is shorter than
  2^64 bytes, so use `-assumeCalldataBound 64` for such a method.

`-ignoreRevertData true`
: `solc` can send several `require` failures with messages of different lengths
  to one shared revert. For such a revert, Concord can report a difference
  between two reverts with the same bytes. With the
  option, Concord does not compare the data of reverts, so it misses differences
  in error messages, custom errors and `Panic` codes. If revert data matters to
  you, run the method again without the option.

`-assumeWordAlignedBuffers true`
: Turn this option on only for methods that return, emit or hash a string read
  from storage. The two compilers copy a string into memory in different ways.
  Without this option, Concord can see two different buffers that hold the same
  bytes. The option assumes that every buffer of non-constant length has a
  length that is a multiple of 32. This assumption is unsound: Concord does not
  check executions with other lengths, for example a string of 5 or 33 bytes.
  If a method is equivalent only with this option, read the result as
  "equivalent for word-aligned lengths".

`-equivalenceNormalizeIdioms true`
: solar reads a packed storage field with two shifts, `(w << k) >> m`, and
  `solc` with a shift and a mask. solar computes a select on words without a
  branch, as `b + (a - b) * c`, where `c` is the condition as 1 or 0, and `solc`
  branches. The solver must prove that the two forms are equal before it can match the
  terms that use these values. The run can then time out. With this
  option, Concord rewrites the solar forms into the `solc` forms in both
  methods. Each rewrite gives the same value as the form it replaces, so the
  option hides no difference.

`-dynamicBufferShapes true`
: The two compilers can build the same buffer in a different order. For
  example, `solc` writes the zero padding after a copy of `msg.data`, and solar
  writes it before the copy. With this option, Concord proves that such buffers
  are equal from the writes and copies that build them. The option adds no
  assumption.

(equivcheck-solc-vs-solar-sources)=
### Compare the sources to share internal functions

Bytecode files have no internal functions. So Concord compares every method
with the code of its internal functions inline, and a large method can time
out. If you give Concord the source files, it finds the internal functions of
both builds. It proves each pure internal function equal once, and then
replaces it with one function in both methods.

To compare the sources:

1. Install solar 0.3.1 from the
   [releases of solar](https://github.com/paradigmxyz/solar/releases).
2. Copy the source file, and rename the contract in the copy. The two contracts
   must have different names.
3. In {ref}`--compiler_map`, give the original file `solc` and the copy solar.
   The value is the name of an executable on your `PATH`, or the path of the
   solar executable.
4. Add `-returnAddressAboveInternalArgs true` and
   `-detectInternalFunctionsByFrame true` to the Prover arguments.
5. Set {ref}`--solc_evm_version`, because each compiler has its own default
   EVM version.

```json
{
    "files": [
        "Counter.sol:Counter",
        "CounterSolar.sol:CounterSolar"
    ],
    "compiler_map": {
        "Counter.sol": "solc8.30",
        "CounterSolar.sol": "solar"
    },
    "solc_evm_version": "cancun",
    "check_method": "increment(uint256)",
    "prover_args": [
        "-assumeCalldataBound 255",
        "-ignoreRevertData true",
        "-returnAddressAboveInternalArgs true",
        "-detectInternalFunctionsByFrame true"
    ]
}
```

`-returnAddressAboveInternalArgs true`
: Reads the internal functions of the contract that solar built with the
  calling convention of solar. solar pushes the arguments in reverse order and
  then the return address. The contract that `solc` built keeps the `solc`
  convention.

`-detectInternalFunctionsByFrame true`
: Finds the internal functions of the solar build from the push of each return
  address and the jumps that return to it. solar compiles `return f(x)` as a
  jump into `f` that keeps the return address of the caller. It also puts the
  body of a function that has one call site into the block of the caller. The
  source map of the build cannot show these, so the usual detection misses
  such functions.

If the optimizer is on, `certora-cli` replaces the optimizer pipeline of solar
with one that leaves out the passes that inline calls. Concord cannot find a
function that solar inlined. This pipeline matches the solar release 0.3.1. For
any other solar build with the optimizer on, the build stops with an error that
names the revisions that it accepts.

solar has no via-IR mode. If you set {ref}`--solc_via_ir`, the build of the
solar file stops with an error. To compile only the `solc` file with via-IR,
use `solc_via_ir_map` and give the solar file the value `false`:

```json
"solc_via_ir_map": {
    "Counter.sol": true,
    "CounterSolar.sol": false
}
```
 If you set `strict_solc_optimizer`, the pipeline of
solar stays as it is, and the Prover refuses
`-detectInternalFunctionsByFrame`.

`solc` cleans a narrow argument, for example a `uint8`, in the called function,
and solar leaves this to the caller. So Concord compares the two bodies of an
internal function only on arguments in the range of their types. It then
proves, in a separate query, that every call that it replaced passes such
arguments. That query is the rule `Typed arguments of <contract>.<method>`. If
it is violated, a call passes a value out of range, for example a full word
from assembly, and the method fails the comparison.

(equivcheck-solc-vs-solar-all-methods)=
### Check every method of a contract

Concord checks one method per run. To check a contract, start one run for each
of its external methods.

1. List the methods. `solc --hashes` prints the signature of every external
   method under `Function signatures`. The list includes the getters of public
   state variables.

   ```bash
   solc --hashes Counter.sol
   ```

   ```text
   ======= Counter.sol:Counter =======
   Function signatures:
   06661abd: count()
   7cf5dab0: increment(uint256)
   ```

2. Put the signatures in a file, one signature per line, for example
   `methods.txt`.
3. Write one conf for the contract without `check_method`, for example
   `Counter.conf`. Use the conf from
   {ref}`equivcheck-solc-vs-solar-sources`.
4. Start the run of one method, and wait until it ends.

   ```bash
   certoraConcord Counter.conf --check_method "count()" --msg "count()"
   ```

5. Start the runs of the other methods, one after the other. The option
   `--wait_for_results none` returns as soon as the cloud accepts the run.

   ```bash
   while read -r method; do
     certoraConcord Counter.conf --check_method "$method" --msg "$method" \
       --wait_for_results none
   done < methods.txt
   ```

The first run proves the pure internal functions of the contract equal, for
all of the methods. The cloud keeps these proofs. The later runs use the same
files, so they read the proofs and do not prove the functions again. This is
the reason for step 4. Without it, every run does this work.

Each run gives one result:

- If the rule is verified, the two builds of the method are equivalent.
- If the rule is violated, read the explanation of the difference. Then look
  for the cause in {ref}`equivcheck-solc-vs-solar-differences` and in the
  options above. For example, a method that returns a string from storage
  needs `-assumeWordAlignedBuffers true`.
- If the run times out, Concord did not finish the comparison, and the result
  says nothing about the method. Add `-equivalenceNormalizeIdioms true` and
  `-equivalenceStorageBySlot true`, or give the solver more time with
  {ref}`--smt_timeout`.

Keep the options that change what Concord assumes or compares in the confs of
the methods that need them only. These options are `-ignoreRevertData` and
`-assumeWordAlignedBuffers`.

(equivcheck-solc-vs-solar-differences)=
### Expected differences between the builds

In these cases, the two bytecodes really behave differently, so Concord
correctly reports a difference. The options above do not change this.

Methods that create a contract
: A method that creates a contract with `new` holds the creation code of that
  contract, and each compiler puts in its own build. To check the created
  contract, build it with both compilers and compare its methods in separate
  runs.

solar 0.2.0
: Concord starts both methods from the same arbitrary storage. This includes
  storage that the contract never writes itself. On such storage, solar 0.2.0
  differs from `solc` in two ways. It returns an `address` read from storage
  without masking it to 160 bits. If the length word of a string in storage is
  malformed, `solc` reverts with `Panic(0x22)` and solar 0.2.0 does not. Newer
  solar builds behave like `solc` in both cases. The 0.2.0 release also needs
  `-Zcodegen` to emit bytecode.

(equivcheck-limits)=
## Limitations

- Concord compares one method per run.
- The two methods must have the same selector.
- Concord compares storage slot by slot, so the two contracts must use the same
  storage layout.
- Concord does not run a constructor. It compares the deployed code of the two
  contracts.
- In a solar build, a public function that only external calls reach has no
  internal function. Concord compares its code inline.
- With bytecode inputs, counterexamples have no source mapping, and Concord
  cannot use the source to simplify the problem. Large methods can be slower to
  check than the same methods given as source.
