HatSploit has its own REST API that can be used to manipulate sessions and handler through HTTP requests.

## Reference

There are all available HatSploit REST API options.

### `/sessions`

* `/sessions?list=[all|<platform>]` - List all sessions or sessions on specified platform.
* `/sessions?count=[all|<platform>]` - Count all sessions or sessions on specified platform.
* `/sessions?command=<command>&output=[yes|no]&id=0` - Execute command on session by session ID.
* `/sessions?download=<path>&path=<path>&id=0` - Download remote file and save it.
* `/sessions?upload=<path>&path=<path>&id=0` - Upload local file and save it.
* `/sessions?close=0` - Close session by session ID.