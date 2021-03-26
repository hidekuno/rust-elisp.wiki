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
sh makeweb.sh
cd web
python3 -m http.server
```

npmへの実行手順
```
cd ${HOME}/rust-elisp/wasmlisp/pkg/
npm publish --access=public
```

npmのproxy対応
```
npm config list
npm config set proxy http://192.168.33.4:8080
npm config set https-proxy http://192.168.33.4:8080
```
