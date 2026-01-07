Emmer is a self-hosted API for CRUD-ing JSON data on different storage providers (local, S3, azure blob, ...). Typical use-cases are quick data storage tasks in personal projects, and creating/mocking APIs. Advantages are:
- Simplicity: Run 'go install' to start (with sensible defaults). No config needed.
- Interoperability: Creates JSON files that other programs can interact with, an API that all programming languages can interact with, multiple storage providers, etc.
- Performance: Caching system, written in GO, minimalist design.

## Installation

You can install emmer using `go install`. After that, you can run `emmer` to start hosting your API. The default connector will be your local filesystem.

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

Note, if you haven't used go install before, please add the following line to your .bashrc. If you don't use bash, use [this blog](https://jvns.ca/blog/2025/02/13/how-to-add-a-directory-to-your-path) to configure the path on your system.

```bash
export PATH="$PATH:$HOME/go/bin"
```

## Usage

In simple terms, the API is based on your JSON structure. So the example below is for CRUD-ing `[key1][key2]` in `file.json`. The value (which can be anything) is then added to the body of the request. Moreover, there are helper functions for appending and incrementing values.

```
DELETE/PUT/GET: /api/file/key1/key2/...
```

### Examples
A get request that gets a json key in the file users.json.
<div align="center">
<img width="60%" alt="big-emmer-1 drawio" src="https://github.com/user-attachments/assets/6065eb19-0aec-4a3e-bb97-610a3100dc70" />
</div>


A put request (using append mode) that adds a city. Note how it turns the value into a list before it appends the value.
<div align="center">
<img width="60%" alt="large-emmer-2 drawio" src="https://github.com/user-attachments/assets/89936b9b-7e86-451e-8534-138b5faca2b4" />
</div>




