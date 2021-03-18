### Build using docker
The `receipt-parser-server` image get build automatically using docker hub. You can find the latest image at [docker hub](https://hub.docker.com/r/monolidth/receipt-parser). The installation becomes very simple. 

1. First, pull the **docker image** from docker hub 
2. After, run the image with the `-i -t` flag.
```
docker pull monolidth/receipt-parser:latest
docker run -i -t -p [YOUR-IP]:8721:8721  monolidth/receipt-parser
```

If you want to execute the container in the background. Please add the `-d` flag.
```
docker run -i -t -d -p [YOUR-IP]:8721:8721  monolidth/receipt-parser
```

### Verify
If you do all steps correctly. The server is running at `https://[YOUR-IP]:8721`. 

<p align="center">
  <img src="https://i.imgur.com/xcwvmYa.png">
</p>

If you encounter any problems. Please let me know.