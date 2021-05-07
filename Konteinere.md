# GitHub Packages - ghcr.io

```
export CR_PAT=YOUR_TOKEN
echo $CR_PAT | docker login ghcr.io -u jostyposty --password-stdin

docker pull ghcr.io/jostyposty/test-konteinerbygging:full
docker run -d -p 82:80 ghcr.io/jostyposty/test-konteinerbygging:full
```

