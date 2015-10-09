## string cannot be nil
```go
str := someFunc()
if str == nil { // error here: 
    dosth()
}
```
the error information maybe:
```
xxx.go:22: invalid operation: str == nil (mismatched types string and nil)
```
correct it:
```go
if str == "" {
```