dsidl supports simplistic scripts to download multiple files by creating your QR with JSON data. Either JSON arrays or objects are supported, with arrays simply being a list of URLs that it prompts the user for location/name like normal and objects allowing you to set both the URL and the output path.

## Examples
```json
[
    "It'll print anything that doesn't start 'http'",
    "https://example.com",
    "http://uwu.xn--rck9c.xn--tckwe",
    "Thanks for downloading!"
]
```
![Example QR of the above JSON](https://user-images.githubusercontent.com/41608708/173997689-21b1bd77-4ac2-4b2f-bbe7-d13520376d03.png)

```json
{
    "sd:/example.html": "https://example.com",
    "": "Comments still work",
    "sd:/uwu.html": "http://uwu.xn--rck9c.xn--tckwe"
}
```
![Example QR of the above JSON](https://user-images.githubusercontent.com/41608708/173997762-4bd3107e-095c-46ce-822a-1d05326c9e74.png)
