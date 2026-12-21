# Go Horse - I'm learning Golang

> Source: https://go.dev/doc/tutorial/call-module-code

## Steps:

1. Created `greetings` and `hello` directories
2. Init both modules **under their respective directories**:
    * `cd <dir> && go init example/<dir>`
3. The damn thing fails. "example" means basically nothing now, so you replace it with an path that **exist on your filesystem**, but only for the top-level (hello), in this case: 
    * `go mod edit -replace example/greetings=../greetings`
4. Linter yells at me because I didn't ran `go mod tidy` on top level. After I ran it, error is gone.
5. Go adds a funny line at the mod.go: `require example/greetings v0.0.0-00010101000000-000000000000`
6. Now at the top level (hello) I can run it:
```sh
$ go run .
Hi, Gladys. Welcome!
```