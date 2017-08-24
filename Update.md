# Table of Content

- [Check your version](https://github.com/funilrys/funceble/wiki/Update#check-your-version)
- [Update for version less or equal to 1.3.2](https://github.com/funilrys/funceble/wiki/Update#update-for-version-less-or-equal-to-132)

  - [Script from Git (Not GitHub Release(s) page(s))](https://github.com/funilrys/funceble/wiki/Update#script-from-git-not-github-releases-pages)
  - [Script from Release page](https://github.com/funilrys/funceble/wiki/Update#script-from-release-page)

- [Update for version greater than 1.3.2](https://github.com/funilrys/funceble/wiki/Update#update-for-version-greater-than-132)

# Check your version

- If you execute and get the following, you are in a [version less or equal to 1.3.2](https://github.com/funilrys/funceble/wiki/Update#update-for-version-less-or-equal-to-132).

  ```bash
  $ ./tool -v
  Unknown option: -v
  ```

- If you execute and get the following, you are in a [version greater than 1.3.2](https://github.com/funilrys/funceble/wiki/Update#update-for-version-greater-than-132).

  ```bash
  $ ./tool -v
  Current Version: 1.xx.xx
  ```

# Update for version less or equal to 1.3.2

## Script from Git (NOT GitHub [Release(s) page(s)](https://github.com/funilrys/funceble/releases))

```bash
$ git checkout master
$ git pull origin master
```

## Script from Release page

We consider that you have at least the following `tree` output and you are under the `funceble` directory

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

```bash
# The following will get the most recent tool and update funceble.
# The most recent tool is the best tool ever written for funceble at this time.
$ curl -s https://raw.githubusercontent.com/funilrys/funceble/master/tool -o tool && chmod +x tool && ./tool -u
```

# Update for version greater than 1.3.2

We consider that you have at least the following `tree` output and you are under the `funceble` directory.

```
.
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── funceble
├── iana-domains-db
├── LICENSE
├── outputthan
│   ├── hosts
│   │   ├── ACTIVE
│   │   ├── INACTIVE
│   │   └── INVALID
│   ├── logs
│   │   ├── dateFormat
│   │   ├── install.log
│   │   ├── noReferer
│   │   ├── percentage
│   │   └── whois
│   └── splited
├── README.md
└── tool
```

Simply execute the following!

```bash
$ ./tool -u
```
