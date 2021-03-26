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
crates(外部パッケージ)の更新
```
cargo update
```
macでwasmの開発環境を構築した

https://rustwasm.github.io/docs/wasm-pack/prerequisites/non-rustup-setups.html

https://wasm-dev-book.netlify.com/tools-and-services.html
```
brew uninstall rust
curl https://sh.rustup.rs -sSf | sh
rm /Users/kunohi/.cargo/bin/rustfmt 
rm /Users/kunohi/.cargo/bin/cargo-fmt 
source ~/.cargo/env
rustup update
rustup target add wasm32-unknown-unknown
cargo install wasm-pack
```

CentOSでwasmの開発環境を構築した
```
curl https://sh.rustup.rs -sSf | sh -s -- -y
rustup target add wasm32-unknown-unknown
# cargo install cargo-generate
cargo install wasm-pack
```

wasm版の実行手順(bundler)
```
cargo new --lib wasmlisp
wasm-pack build
npm install
npm run lisp
```
wasm版の実行手順(web)
```
cargo new --lib wasmlisp
wasm-pack build --target web --out-dir web
sh mweb.sh
cd web
python -m http.server
```

npmへの実行手順
```
cd ${HOME}/rust-elisp/wasmlisp/pkg/
npm publish --access=public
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


ubuntuでのインストール記録(networkがproxy環境)
```
sudo apt-get install rustc
sudo apt-get install cargo
sudo apt-get install libstd-rust-dev-wasm32-cross
sudo apt-get purge cargo
sudo apt-get purge rustc
sudo apt-get autoremove

export http_proxy=192.168.33.4:8080
export https_proxy=192.168.33.4:8080
curl --proxy http://192.168.33.4:8080 https://sh.rustup.rs -sSf | sh -s -- -y
```
cargoのproxy対応
```
# cat ~/.cargo/config
[http]
proxy = "http://192.168.33.4:8080"
#
```

npmのproxy対応
```
npm config list
npm config set proxy http://192.168.33.4:8080
npm config set https-proxy http://192.168.33.4:8080
```

Linux－＞Windowsクロスコンパイル方法
```
cargo install cross
export https_proxy=192.168.33.4:8080
export http_proxy=192.168.33.4:8080
rustup target add x86_64-pc-windows-gnu
RUSTUP_USE_CURL=1 cross build  --target x86_64-pc-windows-gnu --release  --bin lisp
```

Linux ARMクロスコンパイル導入記録
```
sudo apt-get install qemu
sudo apt install qemu-user-static
sudo apt install gcc-arm-linux-gnueabi
arm-linux-gnueabi-gcc a.c
qemu-arm-static  -L /usr/arm-linux-gnueabi a.out

rustup target add arm-unknown-linux-gnueabi
rustc -C linker=arm-linux-gnueabi-gcc --target=arm-unknown-linux-gnueabi hello_world.rs
qemu-arm-static  -L /usr/arm-linux-gnueabi hello_world
```