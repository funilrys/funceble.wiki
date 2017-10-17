The developer is an [Arch Linux](https://wiki.archlinux.org/index.php/Arch_is_the_best) user so all command here may not work correctly on macOS. If you find a better way or even better another way for macOS please feel free to edit this wiki page or submit a new issue [here](https://github.com/funilrys/funceble/issues/new?title=[Wiki]Please%20Update%20Installation.md).

--------------------------------------------------------------------------------

# Table of content

- [Get the script](https://github.com/funilrys/funceble/wiki/Installation#get-the-script)

  - [From GitHub](https://github.com/funilrys/funceble/wiki/Installation#from-github)
  - [From release page](https://github.com/funilrys/funceble/wiki/Installation#from-release-page)

    - [Manual method](https://github.com/funilrys/funceble/wiki/Installation#manual-method)
    - [Automatic mode](https://github.com/funilrys/funceble/wiki/Installation#automatic-mode)

      - [Get the latest `.zip` and decompress into a directory named `funceble`](https://github.com/funilrys/funceble/wiki/Installation#get-the-latest-zip-and-decompress-into-a-directory-named-funceble)
      - [Get the latest `.tar.xz` and decompress into a directory named `funceble`](https://github.com/funilrys/funceble/wiki/Installation#get-the-latest-tarxz-and-decompress-into-a-directory-named-funceble)
      - [Get the latest `.7z` and decompress into a directory named `funceble`](https://github.com/funilrys/funceble/wiki/Installation#get-the-latest-7z-and-decompress-into-a-directory-named-funceble)

- [First steps](https://github.com/funilrys/funceble/wiki/Installation#first-steps)

  - [Test `funceble` execution](https://github.com/funilrys/funceble/wiki/Installation#test-funceble-execution)
  - [Setup `funceble`](https://github.com/funilrys/funceble/wiki/Installation#setup-funceble)

--------------------------------------------------------------------------------

# Get the script

## From GitHub

Execute the following and go the next part

```shell
$ git clone https://github.com/funilrys/funceble.git && cd funceble
```

## From release page

### Manual method

1. Go to the last [release](https://github.com/funilrys/funceble/releases/latest) page
2. Download the `.7z`,`.tar.xz` or `.zip`
3. Decompress and continue to the [next part](https://github.com/funilrys/funceble/wiki/Installation#first-steps-after-you-get-the-script)

### Automatic mode

#### Get the latest `.zip` and decompress into a directory named `funceble`

```shell
$ wget https://github.com/$(wget https://github.com/funilrys/funceble/releases/latest -O - | egrep '/.*/.*/funceble.*zip' -o) && unzip -d funceble funceble-v*.zip && cd funceble
```

#### Get the latest `.tar.xz` and decompress into a directory named `funceble`

```shell
$ mkdir funceble && wget https://github.com/$(wget https://github.com/funilrys/funceble/releases/latest -O - | egrep '/.*/.*/funceble.*tar.xz' -o) && tar xvfJ funceble*.tar.xz --directory=funceble && cd funceble
```

#### Get the latest `.7z` and decompress into a directory named `funceble`

```shell
$ wget https://github.com/$(wget https://github.com/funilrys/funceble/releases/latest -O - | egrep '/.*/.*/funceble.*7z' -o) && 7za -x -ofunceble funceble*.7z && cd funceble
```

--------------------------------------------------------------------------------

**Please note that the following is valid for funceble > 1.4.0.**

# First steps

For this part, we admit that you are under the funceble directory and have _at least_ the following `tree` output.

```
.
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── dir-structure
├── funceble
├── iana-domains-db
├── LICENSE
├── output
│   ├── domains
│   │   ├── ACTIVE
│   │   ├── INACTIVE
│   │   └── INVALID
│   ├── hosts
│   │   ├── ACTIVE
│   │   ├── INACTIVE
│   │   └── INVALID
│   ├── HTTP_Analytic
│   │   ├── ACTIVE
│   │   ├── POTENTIALLY_ACTIVE
│   │   └── POTENTIALLY_INACTIVE
│   ├── logs
│   │   ├── dateFormat
│   │   ├── noReferer
│   │   ├── percentage
│   │   └── whois
│   └── splited
├── README.md
└── tool
```

## Test `funceble` execution

A simple way to test if everything is working correctly is to try to start our new tool.

Let's test `funceble`!

```shell
$ ./funceble
Please run the installation script first.
You can run it with: /home/funilrys/Repository/funceble/tool -i
```

If you get a similar output, congratulation :tada::tada: **Funceble** is working perfectly you can continue to the [next part](https://github.com/funilrys/funceble/wiki/Installation#setup-funceble)!! :clap::clap:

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
date installed  ✔
echo installed  ✔
expect installed  ✔
head installed  ✔
nslookup installed  ✔
sed installed  ✔
sha512sum installed  ✔
tail installed  ✔
touch installed  ✔
tr installed  ✔
whois installed  ✔

Installation of working directory  ✔

Update of iana-domains-db  ✔
Creation of non existant files and directories  ✔

The installation was successfully completed!
You can now use the script with './funceble [-OPTIONS]' or learn how to use it with './funceble --help'
```

If you get the same output, congratulation :tada::tada: **Funceble** is now ready to be used!! :clap::clap:

If not, please fill an issue [here](https://github.com/funilrys/funceble/issues/new?title=`tool`%20not%20working%20correctly).
