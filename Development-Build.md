You can build client JavaScript as a developer build, and also able to watch file modified easily.

## Build as a development mode

To avoid minifying JavaScript files, specify `NODE_ENV=development` on executing the build command.

```
$ NODE_ENV=development npm run build
```

## Watch the modification event

When you are writing the code, you can build these files immediately by `build watch` command.

```
$ NODE_ENV=development npm run build watch
```