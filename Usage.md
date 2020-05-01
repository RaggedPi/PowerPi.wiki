PowerPi Wiki
============
## Usage
<b>PowerPi</b> has default values supplied allows for an initial usage as
```
$ python3 /opt/powerpi/powerpi.py
```
<i>Note: Though not required, a proper ip address for a classic is needed.</i>

See more on [Command-line Arguments](command-line-args.md) for usage options.

### Advanced Usage
To connect to a custom broker:
```
$ python3 /opt/powerpi/powerpi.py -b 192.168.0.102
```
To connect to a custom broker and a classic and changing the default root topic:
```
$ python3 /opt/powerpi/powerpi.py -b 192.168.0.102 -ch 192.168.0.101 -t "thedata/"
```