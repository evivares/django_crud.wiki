## Error:
Cannot define multiple listeners on the same ip:port

## Resolution:
### When using Python 2.x,
`$ sudo apt-get update`

`$ sudo apt-get install python-pip apache2 libapache2-mod-wsgi`

### When using Python 3.x,
`$ sudo apt-get update`

`$ sudo apt-get install python3-pip apache2 libapache2-mod-wsgi-py3`
 

## Related Issues:
* - Invalid command 'WSGIDaemonProcess', perhaps misspelled or defined by a module not included in the server configuration
* - Apache is showing a different Python version on the error message
