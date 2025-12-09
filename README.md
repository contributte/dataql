![](https://heatbadger.vercel.app/github/readme/contributte/dataql/?deprecated=1)

<p align=center>
    <a href="https://bit.ly/ctteg"><img src="https://badgen.net/badge/support/gitter/cyan"></a>
    <a href="https://bit.ly/cttfo"><img src="https://badgen.net/badge/support/forum/yellow"></a>
    <a href="https://contributte.org/partners.html"><img src="https://badgen.net/badge/sponsor/donations/F96854"></a>
</p>

<p align=center>
    Website 🚀 <a href="https://contributte.org">contributte.org</a> | Contact 👨🏻‍💻 <a href="https://f3l1x.io">f3l1x.io</a> | Twitter 🐦 <a href="https://twitter.com/contributte">@contributte</a>
</p>

## Disclaimer

| :warning: | This project is no longer being maintained.
|---|---|

| Composer | [`dataql/dataql`](https://packagist.org/packages/dataql/dataql) |
|---|------------------------------------------------------------|
| Version | ![](https://badgen.net/packagist/v/dataql/dataql)      |
| PHP | ![](https://badgen.net/packagist/php/dataql/dataql)    |
| License | ![](https://badgen.net/github/license/contributte/dataql)   |

## About

DataQL is a simple concurrent for well designed GraphQL format. Main purpose for this is to provide alternative approach and only API-needed functionality.

Main parts are:

- **Schema** - It defines backend architecture and relations between entities on server side.
- **Structure** - Parsed input from client side.
- **Types** - Various list from basic scalar types to objects. It's tiniest part to build whole Schema.
- **Parser** - Handles raw user input from client side and creates structure.

## Install

```sh
composer require dataql/dataql
```

## Syntax

### Selecting
```
photos
photos{id,filename,created_at,updated_at}
```

### Limiting
```
photos<10>
photos<20,10>
```

### Ordering
```
photos[>id]
photos[>created_at,<id]
```

### Filtering
```
photos(id>10)
photos(id<10)
photos(id<=10)
photos(id>=10)
photos(id=10)
photos(id!=10)
photos(id=null)
photos(id!=null)
photos(filename%=yoda)
photos(filename=%yoda)
photos(filename%=%yoda)
photos(filename*%=%yoda)
photos(id=[1,2,3])
photos(id!=[1,2,3])
photos(filename="")
photos(filename!="")
```

### Full Example

```
photos(id>1000)<0,10>[>created_at]{filename}
```

### Nested Queries

```
photos{filename, author{firstname,surname}}
photos{filename, category(author=Felix)[>id]{name}}
```

## Development

This package was maintained by these authors.

<a href="https://github.com/f3l1x">
  <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/538058?v=3&s=80">
</a>

-----

Consider to [support](https://contributte.org/partners.html) **contributte** development team.
Also thank you for using this package.
