# How to Build webviewko

1. Clone
```shell
git clone https://github.com/Winterreisender/webviewko
cd webviewko
```

2. Build Multiplatform Maven packages
```shell
gradle publishToMavenLocal
```
Then you could find maven packages in `~\.m2\repository\com\github\winterreisender\`

3. Build FatJar
```shell
gradle shadowJar
```