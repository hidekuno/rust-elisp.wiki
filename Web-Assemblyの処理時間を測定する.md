## 準備用 program code
```
(load-url "z-learning/wasm-sicp.scm")
(load-url "z-learning/wasm-sicp-data.scm")
(define fish
  (beside (below (rotate270 (flip-vert fish2)) (flip-horiz fish2))(below (flip-vert fish2)(rotate90 (flip-vert fish2)))))
```

## 測定用 program code 
```
(wasm-time ((square-limit fish 4) frame))
```
<img src="https://user-images.githubusercontent.com/22115777/69016811-6c752a00-09e5-11ea-9da3-9aa2d2514e54.png" width=60%>

## 測定結果
| OS   | Browser | result |
|--------|--------| --------|
| centos | firefox | 9.400(s) |
| centos | chrome | 10.403(s) |
| macos | firefox |8.786(s)|
| macos | chrome | 9.280(s)|