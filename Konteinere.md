# [GitHub Packages - ghcr.io](https://docs.github.com/en/packages/working-with-a-github-packages-registry)

```
export CR_PAT=PAT_FOR_GITHUB_PACKAGES
echo $CR_PAT | docker login ghcr.io -u jostyposty --password-stdin

docker pull ghcr.io/jostyposty/test-konteinerbygging:full
docker run -d -p 82:80 ghcr.io/jostyposty/test-konteinerbygging:full
```

