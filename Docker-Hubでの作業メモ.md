簡単に動かすやり方(Linux)
```
docker pull hidekuno/rust-elisp
xhost + local:dd9847ccf5c7
docker run --name rust-elisp -e DISPLAY=172.16.43.12:0.0 hidekuno/rust-elisp /root/rust-elisp/glisp/target/release/glisp
```
簡単に動かすやり方(macos)
```
docker pull hidekuno/rust-elisp
docker run --name rust-elisp -e DISPLAY=docker.for.mac.localhost:0 hidekuno/rust-elisp /root/rust-elisp/glisp/target/release/glisp
```

Macでdockerを用いて起動する方法
```
docker build --tag=rust-elisp --file=Dockerfile .
docker run -e DISPLAY=docker.for.mac.localhost:0 --name glisp  rust-elisp /root/rust-elisp/glisp/target/release/glisp
```

サンプルプログラムの動かした(例)
```
(load-file "/root/rust-elisp/glisp/samples/sicp/abstract-data.scm")
(load-file "/root/rust-elisp/glisp/samples/sicp/painter.scm")
(load-file "/root/rust-elisp/glisp/samples/sicp/wave.scm")
(load-file "/root/rust-elisp/glisp/samples/sicp/roger.scm")
(load-file "/root/rust-elisp/glisp/samples/sicp/demo.scm")
(load-file "/root/rust-elisp/glisp/samples/sicp/fractal.scm")
((square-limit wave 4) frame)
((square-limit roger 4) gframe)
```