package
```
    "@babel/core": "^7.0.0-beta.40",
    "@babel/polyfill": "^7.0.0-beta.40",
    "@babel/preset-env": "^7.0.0-beta.40",
    "@babel/preset-react": "^7.0.0-beta.40",
    "@babel/register": "^7.0.0-beta.40",
    "babel-loader": "^8.0.0-beta.0",
    "@babel/preset-stage-2": "^7.0.0-beta.40"
```
.babelrc
使用usage可以按需加载polyfill，不过还没找到如何将其合并到一起的方法。
```
{
    "presets": [
        [
            "@babel/preset-env",
            {
                "targets": {
                    "browsers": ["last 2 versions", "> 5%", "ie >= 9"],
                    // "browsers": ["chrome >= 56"],
                    "uglify": true
                },
                "modules": false,
                "useBuiltIns": "usage",
                "debug": true
                // "exclude": ["transform-regenerator", "es6.set"]
            }
        ],
        // webpack 现在已经支持原生的 import 语句了, 并且将其运用在 tree-shaking 特性上
        "@babel/preset-react",
        // 转译 React 组件为 JavaScript 代码
        "@babel/preset-stage-2"
    ]
}

```