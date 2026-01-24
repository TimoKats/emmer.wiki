Emmer is a JSON database that's fully operable with an API. This makes the tool flexible, interoperable, and particularly useful for personal projects. Moreover, emmer can write JSON files to different storage providers (local, MinIO, S3, etc).

## Installation

The easiest way to run emmer is through [docker](https://hub.docker.com/r/tiemster/emmer). You can also run emmer on your device using 'go install github.com/TimoKats/emmer', this should work on both Windows and Linux. Note, if you haven't used go install before, please add the following line to your .bashrc. If you don't use bash, use [this blog](https://jvns.ca/blog/2025/02/13/how-to-add-a-directory-to-your-path) to configure the path on your system.

```bash
export PATH="$PATH:$HOME/go/bin"
```

## Basic usage

In simple terms, the API is based on your JSON structure. So the example below is for CRUD-ing `[key1][key2]` in `file.json`. The value (which can be anything) is then added to the body of the request. Moreover, there are helper functions for appending and incrementing values.

```
DELETE/PUT/GET: /api/file/key1/key2/...
```

### Examples
A get request that gets a json key in the file users.json.
<div align="center">
<img width="75%" alt="big-emmer-1 drawio" src="https://github.com/user-attachments/assets/6065eb19-0aec-4a3e-bb97-610a3100dc70" />
</div>

<br />

A put request (using append mode) that adds a city. Note how it turns the value into a list before it appends the value.
<div align="center">
<img width="75%" alt="large-emmer-2 drawio" src="https://github.com/user-attachments/assets/89936b9b-7e86-451e-8534-138b5faca2b4" />
</div>




