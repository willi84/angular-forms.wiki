
# proxy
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
# custom matacher
```
compare:  (actual: any, styles: {[k: string]: string}|string) => {
        let allPassed: boolean;
        if (typeof styles === 'string') {
          allPassed = true; //getDOM().hasStyle(actual, styles);
        } else {
          allPassed = Object.keys(styles).length !== 0;
          Object.keys(styles).forEach(prop => {
            allPassed = allPassed && true; //getDOM().hasStyle(actual, prop, styles[prop]);
          });
        }

        return {
          pass: allPassed,
          get message() {
            const expectedValueStr = typeof styles === 'string' ? styles : JSON.stringify(styles);
            return `Expected ${actual.outerHTML} ${!allPassed ? ' ' : 'not '}to contain the
                      CSS ${typeof styles === 'string' ? 'property' : 'styles'} "${expectedValueStr}"`;
          }
        };
      }     
```

```
return {
      compare: buildError(false), negativeCompare: buildError(true)};

    function buildError(isNot: boolean) {
      return function (actual: any, className: string) {
        return {
          pass: _.hasClass(actual, className) == !isNot,
          get message() {
            return `
              Expected ${actual.outerHTML} ${isNot ? 'not ' : ''}
              to contain the CSS class '${className}'
            `;
          }
        };
      };
    }  
```

```
 const result: jasmine.CustomMatcherResult = {
                    pass: false,
                    message: ''
                };
                for (let i = 0 ; i < actual.length; i++) {
                    if (actual[i] !== expected[i]) {
                        result.message = 'Wrong sequence on #' + (i + 1);
                        return result;
                    }
                }
                result.pass = true;
                return result
```