build
```
cd ${HOME}/rust-elisp/docker/glisp
docker build --target=glisp -t hidekuno/rust-elisp --file=./Dockerfile .
docker login
docker push hidekuno/rust-elisp
docker logout
```

build for web assembly
```
cd ${HOME}/rust-elisp/docker/wasmlisp
docker build -t hidekuno/rust-elisp-wasm --file=./Dockerfile .
docker run --name wasmlisp -p 18080:8080 -d hidekuno/rust-elisp-wasm

docker login
docker push hidekuno/rust-elisp-wasm
docker logout
```
