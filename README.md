# YousList

[![CI](https://github.com/yous/YousList/actions/workflows/ci.yml/badge.svg)](https://github.com/yous/YousList/actions/workflows/ci.yml)

Block filter for advertisements, mainly on Korean sites. This works with
[Adblock Plus][], [uBlock Origin][], [1Blocker][] (prior to v6), [AdAway][],
[AdGuard][], and [wBlock][].

[Adblock Plus]: https://adblockplus.org/
[uBlock Origin]: https://github.com/gorhill/uBlock
[1Blocker]: https://1blocker.com/
[AdAway]: https://adaway.org/
[AdGuard]: https://adguard.com/
[wBlock]: https://skula.me/project/wblock/

## Usage

```
https://github.com/yous/YousList/raw/master/youslist.txt
```

### Adblock Plus ([Subscribe](https://subscribe.adblockplus.org/?location=https%3A%2F%2Fgithub.com%2Fyous%2FYousList%2Fraw%2Fmaster%2Fyouslist.txt&title=YousList))

Install the browser extension of Adblock Plus and add a subscription as 'YousList' with the above URL.

### uBlock Origin ([Subscribe](https://subscribe.adblockplus.org/?location=https%3A%2F%2Fgithub.com%2Fyous%2FYousList%2Fraw%2Fmaster%2Fyouslist.txt&title=YousList))

Install the browser extension of uBlock Origin and import the above URL.

### 1Blocker (prior to v6)

Go to [the latest release page](https://github.com/yous/YousList/releases/latest)
and click the "Download Rules.1blockpkg" link. Select 1Blocker from the "Open
In" menu. To update to the newer version, you have to remove previous rules and
then import the new rules.

### AdAway

Add the following URL as a host source.

```
https://raw.githubusercontent.com/yous/YousList/master/hosts.txt
```

### AdGuard ([Subscribe](https://subscribe.adblockplus.org/?location=https%3A%2F%2Fgithub.com%2Fyous%2FYousList%2Fraw%2Fmaster%2Fyouslist.txt&title=YousList))

Enable YousList on the filter list.

The following is the DNS filter:

```
https://cdn.jsdelivr.net/gh/adguardteam/HostlistsRegistry@main/assets/filter_15.txt
```

### wBlock ([Subscribe](https://subscribe.adblockplus.org/?location=https%3A%2F%2Fgithub.com%2Fyous%2FYousList%2Fraw%2Fmaster%2Fyouslist.txt&title=YousList))

Add the above URL as a filter list.

## Testing

For the tests of your filter, make a temporary subscription served by your local machine by:

``` sh
ruby -run -ehttpd . -p8000
```

Add a filter using `http://localhost:8000/youslist.txt`.

## Contributing

New issues and pull requests are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for further details.

## License

Content of the YousList is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).
