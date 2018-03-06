### General

- `pop`
- `dup`


### Integer arithmetic

- `i32.load`, `i64.load`
- `i32.add_s`, `i32.add_u`, `i64.add_s`, `i64.add_u
- `sub`
- `mul`
- `div` - integer division
- `mod` - modulus


### Floating point arithmetic

For now, there is no support for floating point arithmetic. It is difficult to ensure the reproducibility of floating point arithmetic, and any accidental differences may cause the blockchain to split. Moreover, fixed point arithmetic tends to work at least as well for most purposes, although many programmers are in the habit of using floating point by default.


### Cryptography

- `sha3_224`
- `sha3_256`
- `sha3_384`
- `sha3_512`
- `shake_128`
- `shake_256`


### Special

- `load_code` - load the code from a specified address
- `load_data` - load the (latest) data from a specified address