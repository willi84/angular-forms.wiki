```
[{
    "context": [
      "/path1/",
      "/path2/"
    ],
    "target": "https://www.domain.de/",
    "secure": false
  }
]


[{
  "/path3/*": {
    "target": "https://www.domain.de",
    "secure": false,
    "logLevel": "debug",
    "changeOrigin": true
  }
},{
  "/path4/*": {
    "target": "https://www.domain.de",
    "secure": false,
    "logLevel": "debug",
    "changeOrigin": true
  }
}]
```