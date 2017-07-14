The developer is an [Arch Linux](https://wiki.archlinux.org/index.php/Arch_is_the_best) user so all command here may not work correctly on macOS. If you find a better way or even another way for macOS please feel free to edit this wiki page.

# Get the script

## From Github

Execute the following and go the next part

```shell
$ git clone https://github.com/funilrys/funceble.git && cd funceble
```

## From release page

### Linux (and macOS ?)

#### Manual method

1. Go to the last [release](https://github.com/funilrys/funceble/releases/latest) page
2. Download the `.7z`,`.tar.xz` or `.zip`
3. Decompress and continue to the next part

#### Automatic mode

##### Get the latest `.zip` and decompress into a directory named `funceble`into a directory named `funceble`

```shell
$ wget https://github.com/$(wget https://github.com/funilrys/funceble/releases/latest -O - | egrep '/.*/.*/funceble.*zip' -o) && unzip -d funceble funceble-v*.zip && cd funceble
```

##### Get the latest `.tar.xz` and decompress into a directory named `funceble`

```shell
$ mkdir funceble && wget https://github.com/$(wget https://github.com/funilrys/funceble/releases/latest -O - | egrep '/.*/.*/funceble.*tar.xz' -o) && tar xvfJ funceble*.tar.xz --directory=funceble && cd funceble
```

##### Get the latest `.7z` and decompress into a directory named `funceble`

```shell
$ wget https://github.com/$(wget https://github.com/funilrys/funceble/releases/latest -O - | egrep '/.*/.*/funceble.*7z' -o) && 7za -x -ofunceble funceble*.7z && cd funceble
```

--------------------------------------------------------------------------------

# First step(s) after you get the script

For this part, we admit that you are under the funceble directory and have _at least_ the following `tree` output.

```
.
|-- LICENSE
|-- README.md
|-- funceble
|-- iana-domains-db
|-- output
|   |-- hosts
|   |   |-- ACTIVE
|   |   |-- INACTIVE
|   |   `-- INVALID
|   |-- logs
|   |   |-- dateFormat
|   |   |-- percentage
|   |   `-- whois
|   `-- splited
`-- tool
```

## Test `funceble` execution

A simple way to test if everything is working correctly is to try to start our new tool.

Let's test `funceble`!

```shell
$ ./funceble
Please run the installation script first.
You can run it with: /home/funilrys/Repository/funceble/tool -i
```

If you get a similar output, Congratulation :tada::tada: **Funceble** is working perfectly you can continue!! :clap::clap:

If not, please fill an issue [here](https://github.com/funilrys/funceble/issues/new?title=`funceble`%20not%20working%20correctly) or try to continue in order to try to locate where the problem is.

## Setup `funceble`

In order to simplify operations, `funceble` comes with `tool` an awesome script that helps a lot!!

To start the setup of `funceble` execute the following.

```shell
$ ./tool -i
Script exist  ✔
Script readable  ✔
Script executable  ✔

awk installed  ✔
curl installed  ✔
expect installed  ✔
sed installed  ✔
sha512sum installed  ✔
whois installed  ✔

Installation of working directory  ✔

The installation was successfully completed!
You can now use the script with './funceble [-OPTIONS]' or learn how to use it with './funceble --help'
```

If you get the same output, Congratulation :tada::tada: **Funceble** is now ready to be used!! :clap::clap:

If not, please fill an issue [here](https://github.com/funilrys/funceble/issues/new?title=`tool`%20not%20working%20correctly).
