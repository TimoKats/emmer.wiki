Emmer is a self-hosted API for CRUD-ing JSON data on different storage providers (local, S3, azure blob, ...). Typical use-cases are quick data storage tasks in personal projects, and creating/mocking APIs. Advantages are:
- Simplicity: Run 'go install' to start (with sensible defaults). No config needed.
- Interoperability: Creates JSON files that other programs can interact with, an API that all programming languages can interact with, multiple storage providers, etc.
- Performance: Caching system, written in GO, minimalist design.

## Installation

You can install emmer using `go install`. After that, you can run `emmer` to start hosting your API. The default connector will be your local filesystem (which is in home or .local, depending on whether you have XDG configured).

```console
foo@bar:~$ go install github.com/TimoKats/emmer@latest
foo@bar:~$ emmer -p 2112
2025/12/30 11:20:57 INFO set credentials: username=***********
2025/12/30 11:20:57 INFO set credentials: password=***********
2025/12/30 11:20:57 INFO cache strategy set: commits=1
2025/12/30 11:20:57 INFO access set: level=2
2025/12/30 11:20:57 INFO selected local fs: folder=/***/***/.local/share/emmer
2025/12/30 11:20:57 INFO started emmer: port=http://localhost:2112/

```

## Usage

In simple terms, the API is based on your JSON structure. So the example below is for CRUD-ing `[key1][key2]` in `file.json`. The value (which can be anything) is then added to the body of the request. Moreover, there are helper functions for appending and incrementing values.

```
DELETE/PUT/GET: /api/file/key1/key2/...
```