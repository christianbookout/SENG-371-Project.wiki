In order to standardize the build and running processes for Flask and Node across all devices (Windows, MacOS, Linux), Docker is used. 

## Location

The respective Dockerfiles are added by [this PR](https://github.com/christianbookout/SENG-371-Project/pull/3). All relevant files are found in the `website` directory.

## How to use

Ensure you're in `website` directory. 

### MacOS/Linux

```sh
./build-dockers.sh
```

### Windows

```sh
./build-dockers.bat
```

---

This will spin up two docker containers - one for Flask and one for Node.

TODO what port, ip?