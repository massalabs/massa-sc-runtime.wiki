# Table Of Content

## 1. SPECS WebAssembly 101

## 1.0 What is WebAssembly?

- State of the art of WASM implementation

Archeology : asm.js

---

## 1.1 WASM TOOLING (like wabt / emscriptten) -> user usage

How to produce a WASM/WAT

from Rust ? (wasi32 == WASI VS WasmBindgen == wasm-pack)
from AssemblyScript ?

from C ? from Go ?

To go further : Swift / Kotlin / Grain

Emscrippten : LLVM -> WASM

#### 1.2 - VM TOOLING : WasmTime (bytecode alliance) VS Wasmer (méchante startup) -> dev usage

Calling in from another language with an embeded engine ?

How to embed a VM? Wasmer API / WasmTime API (tooling)

## 2. SMART-CONTRACT in Context of Smart Contract ?

What others do ? ETH ? Solana ? Avalanche ? ... ?

Example of Smart Contrat / DApps usages ?

Problems to tacles :

- Metering?
- Pass complex values (define custom ABI)
- Determinism?
- Portability?
- Light/small programs?

## 3. ASYNC -> async excution model

TODO

## 4. FAQ Open Question / Research

an serde backend for AssemblyScript

an spec for passing function arg thrgouh WASI

a way to embark / call versionned interpreter on WASM (quickjs / rustpython / ect ..)

what tooling to produce wasm in context of Massa

REtro-compatibility / spec contract -> what do we expose /

How do we contribute upstream / to the official spec / be part of the wasm design working group

--

# WASM VM

We want to use smart contracts encoded as WASM byte code.

## State of the art of WASM implementation

### WebAssembly 101

1) [Introduction - Rust and WebAssembly](https://rustwasm.github.io/docs/book/)
2) [Lin Clark, Author at Mozilla Hacks - the Web developer blog](https://hacks.mozilla.org/author/lclarkmozilla-com/)

The same folks at the Mozilla Hacks blog (including Alon Zakai who made emscripten which is a bit of a prequel to wasm) all talked to this conf last year: [WebAssembly Summit 2020](https://www.youtube.com/playlist?list=PL6ed-L7Ni0yQ1pCKkw1g3QeN2BQxXvCPK)

The thing that we will undoubtedly use is [Wasmer - The Universal WebAssembly Runtime](https://wasmer.io/) (because it is the most complete / adapted to our needs if I understand correctly what we are trying to do: "a decentralized AWS Lambda-like")

Official tools/docs could be found [here](https://github.com/WebAssembly)!

[Understanding WebAssembly text format](https://developer.mozilla.org/en-US/docs/WebAssembly/Understanding_the_text_format) from Mozilla

### ByteCode Alliance works

[ByteCode Alliance](https://bytecodealliance.org/) also maintains some nice tools:

Runtimes (that could be embedded):

- [WasmTime](https://wasmtime.dev/), a small and efficient runtime for WebAssembly & WASI
- [WebAssembly Micro Runtime](https://github.com/bytecodealliance/wasm-micro-runtime)
- [Lucet](https://github.com/bytecodealliance/lucet/), the Sandboxing WebAssembly Compiler

ABI Bindings (with our Massa crate)

- [Experimental WASI API bindings for Rust](https://crates.io/crates/wasi)

### Specs

#### WASM

- https://www.w3.org/TR/wasm-core/
- https://github.com/sunfishcode/wasm-reference-manual/blob/master/WebAssembly.md#type-section

#### WASI

https://wasi.dev/
> Note that everything here is a prototype, and while a lot of stuff works, there are numerous missing features and some rough edges. For example, networking support is incomplete.

#### WASM Interfaces Types

https://hacks.mozilla.org/2019/08/webassembly-interface-types/


https://github.com/WebAssembly/interface-types/blob/main/proposals/interface-types/Explainer.md
> Note: This repository is now archived. The interface types proposal has changed quite a lot since this was first implemented and the trajectory of the proposal and the implementation within wasmtime no longer aligns with this repository.

https://hacks.mozilla.org/2019/08/webassembly-interface-types/ <-- Cool Mozilla introduction post

Also it's worth nothing that we have temporarily removed interface types support, but stay tuned to https://github.com/bytecodealliance/wasmtime/issues/677 for future updates!

https://github.com/bytecodealliance/wasmtime/pull/1292



PERFECT SOLUTION -> https://github.com/bytecodealliance/wit-bindgen


#### WITX

https://github.com/WebAssembly/WASI/blob/main/docs/witx.md

### Wasmer

https://wasmer.io/

- WASI: https://docs.rs/wasmer-wasi/ & https://github.com/wasmerio/wasmer/blob/master/examples/wasi.rs
- Interfaces Types: https://github.com/wasmerio/interface-types

```rust
use wasmer::{imports, Function, Instance, Module, Store, Value};

type Address = u64;
type Amount = u64;

fn main() -> anyhow::Result<()> {
    let module_wat = r#"1.1 WASM TOOLING (like wabt / emscriptten) -> 
    ;; TODO: put some Python interpreter here!
    (module
    (type $t0 (func (param i32) (result i32)))
    (func $add_one (export "add_one") (type $t0) (param $p0 i32) (result i32)
        get_local $p0
        i32.const 1
        i32.add))
    "#;

    let store = Store::default();
    let module = Module::new(&store, &module_wat)?;

    // The module could import any massa specific API calls
    let import_object = imports! {
        "env" => {
            "massa_get_balance" => Function::new_native(&store, massa_get_balance)
        },
    };

    fn massa_get_balance(_: Address) -> Amount {
        todo!()
    }

    let instance = Instance::new(&module, &import_object)?;
    // this will execute the smart-contract "add-one"
    let add_one = instance.exports.get_function("add_one")?;
    // the context passed here is `&[Value::I32(42)]`
    let result = add_one.call(&[Value::I32(42)])?;
    assert_eq!(result[0], Value::I32(43));

    Ok(())
}
```

Tools

- https://wapm.io
- https://webassembly.sh/
- https://github.com/wasienv/wasienv

## How to pass/receive Rust types to/from wasm?

https://github.com/adrien-zinger/wasm-simulation/issues/2

### Solution A: use AssemblyScript little overhead

- https://github.com/adrien-zinger/wasmer-as
- https://github.com/near/assemblyscript-json

### Solution B: use WasiEnv

TODO

### Solution C: use WasmBindgen

TODO

## Massa ABI design proposal

```rust
struct Context(CallStack, BlockInfo);

trait API {

    fn random(seeds) -> u62;

    fn readDB(Address, key); -> impl Iter // key in sense of key-value store (like Redis)

    fn writeDB(Address, key, value);

    fn createData() -> Address;

    fn exec(Address, function_name: &str, args: [Value]) -> Value;

    fn time(Slot);
}
```

### Open questions

- how do we handle ABI versioning?! depreciation?! how to make it evolve?!

- can we break/invalidate an SC? in the test net? do we have to be always retro-compatible?

- how do we enable deterministic execution in Wasmer? metering?

### FAQ

**Q: Does anyone have the list of syscalls exposed by browsers to wasm VMs running in the browser on hand?**

V8 in chrome gives access to the same browser APIs whether it is JS code or WASM code! (but as the opposite, the syscalls offered by Node and Wasmtime are quite different) since we can call any JS function from loaded WASM code https://developer.mozilla.org/en-US/docs/WebAssembly/Using_the_JavaScript_API logically we have any browser API available in JS which can be called in WASM, i.e. https://developer.mozilla.org/en-US/docs/Web/API (for Firefox and obviously in Chrome it's noticeably different, welcome to the wonderful world of web programming)

This is the usage of call: https://github.com/sunfishcode/wasm-reference-manual/blob/master/WebAssembly.md#call on functions defined in the `import` function zone: https://github.com/sunfishcode/wasm-reference-manual/blob/master/WebAssembly.md#import-section

**Q: is the browser API specified somewhere?**

- web API (exhibition of web syscalls on the WASM side): https://www.w3.org/TR/wasm-web-api/
- JS interface (as seen on the JS side in the browser): https://www.w3.org/TR/wasm-js-api/

**Q: Have you any SC (Smart Contracts) examples of DApps?**

- https://ethereum.org/fr/developers/tutorials/erc20-annotated-code/
- https://www.cryptokitties.co/technical-details
- https://docs.uniswap.org/protocol/reference/smart-contracts

**Q: any article to go further?**

- https://bnjjj.medium.com/why-and-how-we-wrote-a-compiler-in-rust-blog-post-series-1-x-the-context-e2f83b10edb9
- https://radu-matei.com/blog/wasm-api-witx/
- https://frehberg.wordpress.com/webassembly-and-dynamic-memory/
- https://rustinblockchain.org/newsletters/rust-and-smart-contracts/
- https://medium.com/oasislabs/blockchain-flavored-wasi-50e3612b8eba

---

# Python: How do we do?

**Q: what Python interpreter?**

- https://github.com/pyodide/pyodide
- https://github.com/RustPython/RustPython

the issue: https://rpython.readthedocs.io/en/latest/faq.html#could-we-use-llvm

**Q: Python SC?**

- [Iodide: an experimental tool for scientific communication and exploration on the web Mozilla Hacks - the Web developer blog](https://hacks.mozilla.org/2019/03/iodide-an-experimental-tool-for-scientific-communicatiodide-for-scientific-communication-exploration-on-the-web/) (Python VM on WASM)
- [The RPython Toolchain — RPython Documentation](https://rpython.readthedocs.io/en/latest/translation.html)
- [WebAssembly runtime for Python](https://github.com/wasmerio/wasmer-python)

## Solution A: embark an interpreter in an SC

### Glue

- how do we pass a full python project (multi-file) to an interpreter?

```rust
fn load(path) -> String
```

### Interpreter

- what interpreter do we choose?
- how do we surcharge the interpreter?

#### User code

```python
# moncode.py
call()
```

#### Interpreter Python:

```rust
// rustpython/lib.rs -> `rustpython/lib.wasm
extern fn call(); // how does that is turn in WASM?
```

#### Wasmer inside Massa

```rust
// execute.rs
import!{ "call" }
```

- **CONs:** require that the python interpreter do not depend on WASI, do not support multifile SC or external dependencies since Python does dynamic environment loading at runtime
- **PROs**: this solution could work well with other languages like ECMAScript-based ones that could be used with a bundler

## Solution B: meta programming in Python that generates wasm SC at runtime

We have a `massa-sc` python module defining every SC possible instruction.

When we run a python program, the `sc_*` instructions will generate a `wasm` SC.

The execution of the SC generated is a determinist event if the execution of the generator isn't.

```python
blob = false
if sc_balance(address) > 1000:
  sc_buy()
else:
  sc_sell()

# WASM output: (sell ...)
```

VS

```python
sc_if_else(blob, sc_buy, sc_sell)

# WASM output: (if_else blob (buy ...) (sell ...))
```

- **PROs:** smaller SC / more flexible solution easy to extend and to make evolve
- **CONs:** little mental overhead of writing a generator of SC rather than an SC directly

## Solution C: Massa-script

Create a **Massa-script** language that is just a mini-programming language that looks a lot like Python.

**PROs**: not a hack, have full control on what construct we want to offer to user \o/

> * just on the computer of the developer, and it generates a pure WASM SC? if so, how to make sure all branches are explored?

Python could be seen in this solution as a macro system for our SC.

There is also a **Solution D:** accept SC written in python and run them in a sandboxed environment.

https://stackoverflow.com/questions/44761748/compiling-python-to-webassembly

## Python on WASM

- `pyiodide` it's complicated because it's a big thing with a lot of JS in it and I don't quite understand how to extract the WASM engine (targetting browser APIs) from all that
 - `rust-python` it's complicated because it's based on `WASI`! `wasmer` support this ABI https://docs.rs/wasmer-wasi/2.0.0/wasmer_wasi/ but it raises sandboxing questions

This morning I'm going to explore on the side of that: https://github.com/soIu/rpython and https://github.com/micropython/micropython/tree/master/ports/javascript

Some things have been done for Emscripten that I have to try to see if it compiles with `WASM=1`!

## JavaScript on WASM

JavaScript/TypeScript are more popular than Python https://insights.stackoverflow.com/survey/2021#section-most-popular-technologies-programming-scripting-and-markup-languages

- https://github.com/Starlight-JS/starlight
- https://www.assemblyscript.org/

I would advise choosing AssemblyScript for the same reason I trust PyPy more than rust-python: because there is a precise spec of the supported RPython subset, while rust-python is just an experimental WIP subject to broken changes ...

## X on WASM

- https://github.com/tweag/asterius (Haskell :heart: )
- https://grain-lang.org/ (syntax that looks like python)

**P.S.** I'm learning some fun stuff about CPython during my journey https://en.m.wikipedia.org/wiki/CPython#Unladen_Swallow and on PyPy https://rpython.readthedocs.io/en/latest/faq.html#could-we-use-llvm

I also often talk about Emscripten and I would like to link this presentation http://kripken.github.io/mloc_emscripten_talk/ even if it's a bit old and talks about `asm.js` (WASM prehistory)

https://wapm.io/package/python 

https://wapm.io/package/rustpython
> RustPython is in a development phase and should not be used in production or a fault intolerant setting.

---

# Example of DApps

https://spookyswap.finance/
https://www.spiritswap.finance/
https://paintswap.finance/
http://zoocoin.cash/
http://tomb.finance/
http://mowsepack.com/
http://popsicle.finance/
https://justyours.me/
http://reaper.farm/
http://app.grim.finance/
https://anyswap.exchange/#/bridge
https://ftm.hyperjump.app/
http://ape.tax/

---

# Offer a high level programmable interface?

I know we choose to use https://github.com/adrien-zinger/wasmer-as to read strings in the context of running SC written in https://www.assemblyscript.org/

But it is worth also offering a high-level programmable interface based on  https://wasi.dev/ as I experimented here https://github.com/massalabs/sc-runtime/tree/wasi-env to let people try (at their own risks) to embark small interpreter like https://bellard.org/quickjs/ on SC runtime provided, even if it will be slower and hackier.

My question could be also reformulated as:

- we could offer an easy-to-use and fast solution that constraint **90% of our beginner users** to use AssemblyScript
- do we offer a solution more "language-agnostic" slower (maybe that could cost more gas) solution for **10% of our advanced users** (stats are wrongly approximated) than could produce by themselves a `wasm` binary targetting `WASI` and let the choice to users to use Rust or a bundled interpreter or whatever custom solution they want?


# async like AWS lambda

https://docs.aws.amazon.com/lambda/latest/dg/with-sns-example.html