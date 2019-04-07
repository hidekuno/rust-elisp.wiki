前準備と実行
```
yum search  valgrind
sudo yum install  valgrind
cargo install cargo-profiler
export PATH=$PATH:/home/kunohi/.cargo/bin
cargo build --release --bin lisp
cargo profiler callgrind --bin ./target/release/lisp -n 10
```
結果
```
[kunohi@centos7-dev-docker rust-elisp]$ cargo profiler callgrind --bin ./target/release/lisp -n 10

Profiling lisp with callgrind...

Total Instructions...2,731,409,398

633,636,270 (23.2%) ???:_int_free
-----------------------------------------------------------------------
510,459,686 (18.7%) ???:_int_malloc
-----------------------------------------------------------------------
344,019,525 (12.6%) ???:malloc
-----------------------------------------------------------------------
164,101,047 (6.0%) ???:elisp::lisp
-----------------------------------------------------------------------
137,607,664 (5.0%) ???:free
-----------------------------------------------------------------------
82,400,824 (3.0%) ???:<T
-----------------------------------------------------------------------
71,402,233 (2.6%) ???:_ZN81_..std..collections..hash..map..DefaultHasher..as..core..hash..Hasher..5write17h256b4b09e89f3eadE.llvm.80E369D3
-----------------------------------------------------------------------
68,801,153 (2.5%) ???:core::ptr
-----------------------------------------------------------------------
66,002,046 (2.4%) ???:_ZN81_..std..collections..hash..map..DefaultHasher..as..core..hash..Hasher..6finish17hcf07eb2d41359962E.llvm.9E22DF09
-----------------------------------------------------------------------
60,203,374 (2.2%) alloc.rs:__rdl_alloc
-----------------------------------------------------------------------

[kunohi@centos7-dev-docker rust-elisp]$ 
```
