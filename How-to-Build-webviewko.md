# How to Build webviewko

## Clone
```shell
git clone https://github.com/Winterreisender/webviewko
cd webviewko
```

## Build Multiplatform Maven packages

```shell
gradle publishToMavenLocal
```

Then you could find maven packages in `~\.m2\repository\com\github\winterreisender\`

## Build FatJar

```shell
gradle shadowJar
```