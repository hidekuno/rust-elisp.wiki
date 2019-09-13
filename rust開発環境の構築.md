下記URLよりrust-mode.elを入手し、適切な場所へインストール
```
https://github.com/rust-lang/rust-mode
```

設定ファイル(.emacs.d/init.elか.emacs)に下記内容を追記する
```
(load-file "~/.emacs.d/rust-mode.el")
(setq rust-format-on-save t)
```

プロジェクトの開始
```
cargo init --lib elisp
cargo init --bin glisp
```

プログラムの実行
```
cargo run --bin lisp
```

テストの実行
```
cargo test --lib
```

テストの実行(シングルスレッドを指定,どこで無限ループしているかチェックするため)
```
cargo test -- --test-threads=1
```

プログラムのビルド
```
cargo build --release --lib 
cargo build --release --bin lisp
```

プログラムのビルド(GUIモード)
```
cargo build --release --bin glisp
```

debugの方法
```
RUST_LOG=debug cargo run --bin lisp
```
条件付きコンパイル、テスト、実行
```
cargo run --features thread --bin lisp
cargo test --lib --features thread
```
シリアルでテストを行う(手順に依存するテストを実施する場合
```
cargo test --lib -- --test-threads=1
```
macでwasmの開発環境を構築した

https://rustwasm.github.io/docs/wasm-pack/prerequisites/non-rustup-setups.html

https://wasm-dev-book.netlify.com/tools-and-services.html
```
brew uninstall rust
curl https://sh.rustup.rs -sSf | sh
warning: tool `rustfmt` is already installed, remove it from `/Users/kunohi/.cargo/bin`, then run `rustup update` to have rustup manage this tool.
warning: tool `cargo-fmt` is already installed, remove it from `/Users/kunohi/.cargo/bin`, then run `rustup update` to have rustup manage this tool.

rm /Users/kunohi/.cargo/bin/rustfmt 
rm /Users/kunohi/.cargo/bin/cargo-fmt 
source ~/.cargo/env
rustup update
rustup target add wasm32-unknown-unknown
cargo install --git https://github.com/alexcrichton/wasm-gc

cargo new --lib project_name
cargo build --target=wasm32-unknown-unknown
wasm-gc target/wasm32-unknown-unknown/debug/project_name.wasm project_name.min.wasm
```
デバッガの導入
```
sudo yum install rust-gdb
rust-gdb target/debug/lisp
```

env_loggerの使い方
```
RUST_LOG=weblisp=debug cargo run --bin weblisp
```