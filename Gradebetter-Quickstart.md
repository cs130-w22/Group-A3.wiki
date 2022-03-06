Getting started running Gradebetter is easy.

1. Download the latest release of the project for your architecture from the [releases](https://github.com/cs130-w22/Group-A3/releases) tab.
2. Once downloaded, unpack the server to the directory you would like to serve from.
3. Run `./gradebetter` and visit `localhost:8080`!

Shell commands to complete the above are provided (assuming you have `curl` installed):

```sh
mkdir gradebetter
cd gradebetter
curl -s https://github.com/cs130-w22/Group-A3/releases/download/v0.1.0/gradebetter-linux-arm.tar.gz > gb.tar.gz
tar xf gb.tar.gz
rm gz.tar.gz
chmod u+x gradebetter
./gradebetter
```