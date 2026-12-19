# Setting up printers to work reliably

The automatic entries seem to be added by `cups-browsed` but they don't
very reliable and sometimes expose the wrong options, sometimes just stop
working for no apparent reason.  So we'll control it more carefully.

One thing, the vendor drivers are a nightmare of outdated packages, bad
scripting, bad securityk, bad support, and weird half-finished Linux support.
So after much experimentation, I think it's not only better to ignore the
packages they provide, but even to skip the vendor-provided PPD files.

Instead, we just use the more modern IPP Everywhere system, which downloads
a PPD directly from the printer.  However, we'll keep some old vendor PPD
files, and one can always just add them with lpadmin using `-P blah.ppd`
instead of `-m everywhere`.

------------------------------------------------------------------------

## Investigate/cleanup existing queues

Run `lpstat -v` and note which printers have a more specific intentional
printer name and an address like `ipp://xxx.xxx.xxx.xxx/ipp/print` instead of
`dnssd://reallylongweirdstring._pdl-datastream._tcp.local/` (the latter is
probably automatically added).

### Automatic setup

*TODO* In theory, cups-browsed can be disabled via the following command:

```
systemctl disable --now cups-browsed
```

### Remove a previously configured printer

```
lpadmin -x BLABLAHWOOFWOOFPRINTER
```

------------------------------------------------------------------------

## Configure printers via IPP Everywhere

### Tell your router to assign the printer DHCP IP addresses permanently

For example, on an ASUS router: Settings/LAN/IPBinding/IPBindingList/+.

### Manually add desired printers

For example (you can use these commands within the crdrlabs environment):

```
lpadmin -p CRDR_LASER -E -v ipp://192.168.50.232:631/ipp/print -m everywhere -o printer-is-shared=false
lpadmin -p CRDR_COLOR -E -v ipp://192.168.50.12/ipp/print -m everywhere -o printer-is-shared=false
lpadmin -p CRDR_DYESUB -E -v ipp://192.168.50.143/ipp/print -m everywhere -o printer-is-shared=false
```

(So basically all you need to know is the printer IP address and the name you
want to use).

------------------------------------------------------------------------

## Color ICC profiles

TBD
