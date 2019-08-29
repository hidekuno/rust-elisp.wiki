buildのやり方
```
docker build --target=glisp -t hidekuno/rust-elisp --file=Dockerfile .
docker login
docker push hidekuno/rust-elisp
docker logout
```

簡単に動かすやり方(Linux)
```
docker pull hidekuno/rust-elisp
xhost + local:dd9847ccf5c7
docker run --name glisp -e DISPLAY=172.16.43.12:0.0 hidekuno/rust-elisp /root/glisp
```
簡単に動かすやり方(macos)
```
docker pull hidekuno/rust-elisp
docker run --name glisp -e DISPLAY=docker.for.mac.localhost:0 hidekuno/rust-elisp /root/glisp
```

サンプルプログラムの動かした(例)
```
(load-file "/root/sicp/abstract-data.scm")
(load-file "/root/sicp/painter.scm")
(load-file "/root/sicp/wave.scm")
(load-file "/root/sicp/roger.scm")
(load-file "/root/sicp/demo.scm")
(load-file "/root/sicp/fractal.scm")
(demo)
```