You are welcome to contribute on this library ;)

## Install packages

1. Open **/lib** folder and run `npm install` and later
2. Open **/example** folder and again, `npm install`.

## Development mode
1. Open example library and run `npm start` to start development with watch mode, rebuilding new changes after saving files.
2. Open [localhost:8000](http://localhost:8000) in a browser to see the example application.

## Build in aot/release mode:

### Build library only
Run next commands in your shell:

```bash
$ cd lib
$ npm run build
```

### Build example and library
Run next commands in your shell:

```bash
$ cd example
$ npm run build:release
```

After the build, you can start a server to test built application with:

```bash
$ npm run serve
```

You should be able to open [localhost:8000](http://localhost:8000) in a browser and see the demo after some seconds.