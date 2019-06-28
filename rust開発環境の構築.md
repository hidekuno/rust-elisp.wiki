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
