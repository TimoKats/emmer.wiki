# **introduction**

Emmer is a self-hosted API for CRUD-ing JSON data on different storage providers (local, S3, azure blob, ...). Typical use-cases are quick data storage tasks in personal projects, and creating/mocking APIs. Advantages are:
- Simplicity: Run `go install github.com/TimoKats/emmer@latest` to start (with sensible defaults). No config needed.
- Interoperability: Creates JSON files that other programs can interact with, an API that all programming languages can interact with, multiple storage providers, etc.
- Performance: Caching system, written in GO, minimalist design.

## Usage

In simple terms, the API is based on your JSON structure. So the example below is for CRUD-ing `[key1][key2]` in `file.json`. The value (which can be anything) is then added to the body of the request. Moreover, there are helper functions for appending and incrementing values.

```
DELETE/PUT/GET: /api/file/key1/key2/...
```

This introduction is enough to start using emmer. However, for advanced usage (other connectors, caching, user access, making contributions) please read the remainder of this wiki page.