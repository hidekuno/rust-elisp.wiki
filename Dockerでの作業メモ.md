buildのやり方
```
cd docker
docker build --target=glisp -t hidekuno/rust-elisp --file=../Dockerfile .
docker login
docker push hidekuno/rust-elisp
docker logout
```
