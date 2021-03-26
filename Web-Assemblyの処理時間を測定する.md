## 測定用 program code 
```
(wasm-time ((square-limit fish 4) frame))
```
<img src="https://user-images.githubusercontent.com/22115777/69016811-6c752a00-09e5-11ea-9da3-9aa2d2514e54.png" width=60%>

## 測定結果
| OS   | CPU |Browser | result |
|--------|--------| --------|--------|
| macos | Intel(R) Core(TM) i5-5250U CPU @ 1.60GHz|firefox |8.786(s)|
| macos | Intel(R) Core(TM) i5-5250U CPU @ 1.60GHz|chrome | 9.280(s)|
|windows10 |Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz|chrome|4.716(s)|
|windows10 |Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz|firefox|4.480(s)|