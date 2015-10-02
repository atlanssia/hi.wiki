`sudo vi /etc/inputrc` and uncomment these 2 lines to enable history search:

```
# alternate mappings for "page up" and "page down" to search the history
"\e[5~": history-search-backward
"\e[6~": history-search-forward
```