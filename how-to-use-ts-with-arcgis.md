# 前期准备

## 前言

为了充分利用`Accessor`和自定义小部件开发的优势，您首先需要了解如何设置开发环境以使用`TypeScript`。 本指南提供了一些可用于设置。

`TypeScript`开发环境的基本步骤。这不是一个`TypeScript`教程。强烈建议您查看一些可用的教程资料。

## 初始化项目

```sh
# init project
cnpm init --yes

# must install dependent
cnpm i @types/arcgis-js-api typescript --S

# option install dependent
cnpm i dojo-typings --S
cnpm i tslint
```

# 实际编码

## 编写index.html

编写测试主页，文件路径`./index.html`

```html
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="initial-scale=1, maximum-scale=1,user-scalable=no" />
    <title>ArcGIS JSAPI 4.7 TypeScript Demo</title>
    <style>
        html,
        body,
        #viewDiv {
            padding: 0;
            margin: 0;
            height: 100%;
            width: 100%;
        }
    </style>
    <link rel="stylesheet" href="https://js.arcgis.com/4.7/esri/css/main.css">
</head>
<body>
    <div id="viewDiv"></div>
</body>
<script>
    const locationPath = location.pathname.replace(/\/[^\/]+$/, "");
    window.dojoConfig = {
        packages: [
            {
                name: "app",
                location: locationPath + "/app"
            }
        ]
    };
</script>
<script src="https://js.arcgis.com/4.7"></script>
<script>require(["build/main"]);</script>
</html>
```

## 编写main.ts

编写测试ts代码，文件路径`./src/main.ts`

```javascript
import EsriMap = require("esri/Map");
import MapView = require("esri/views/MapView");

const map = new EsriMap({
    basemap: "osm"
});

const view = new MapView({
  container: "viewDiv",
  map,
  scale: 50, // Sets the initial scale to 1:50,000,000
  center: [114.40845006666666, 30.456864444444443] // Sets the center point of view with lon/lat
});
```

## 编写tsconfig.json

编写typescript 编译配置文件，文件路径`./tsconfig.json`

```json
{
  "compilerOptions": {
    "module": "amd",
    "noImplicitAny": true,
    "sourceMap": true,
    "target": "es5",
    "experimentalDecorators": true,
    "preserveConstEnums": true,
    "suppressImplicitAnyIndexErrors": true,
    "outDir":"./build",
    "declaration":true,
    "declarationDir":"./src"
  },
  "include": [
    "./src/*.ts"
  ],
  "exclude": [
    "node_modules"
  ]
}
```

> 配置说明

|属性|说明|
|:---|:---|
|`compilerOptions.module` |指定模块的代码生成: `"None"`, `"CommonJS"`, `"AMD"`, `"System"`, `"UMD"`, `"ES6"`, `"ES2015"` 或者 `"ESNext"`.<br>► 只有 `"AMD"` 和 `"System"` 的可以结合`--outFile`使用,<br>► 设置为`"ES6"` 和 `"ES2015"` 的时候可能使用的 `"ES5"` 或更低。|
|`compilerOptions.noImplicitAny` |使用隐含的“any”类型在表达式和声明上引发错误。|
|`compilerOptions.sourceMap` |生成相应的`.map`的文件。|
|`compilerOptions.target` |输出到ES5以跨所有受支持的浏览器工作。|
|`compilerOptions.experimentalDecorators` |支持对ES装饰器的实验支持。|
|`compilerOptions.preserveConstEnums` |不要删除生成代码中的const enum声明。 可以从 [const enums 说明文档](https://github.com/Microsoft/TypeScript/blob/master/doc/spec.md#94-constant-enum-declarations) 看更多细节|
|`compilerOptions.suppressImplicitAnyIndexErrors` |对于没有索引签名的索引对象，抑制`—noImplicitAny`错误。可以从 [issue #1232](https://github.com/Microsoft/TypeScript/issues/1232#issuecomment-64510362) 看更多细节|
|`compilerOptions.outDir` |将输出结构重定向到目录。|
|`compilerOptions.declaration` |生成相应的`.d.ts` 文件。|
|`compilerOptions.declarationDir` |生成声明文件的输出目录。|
|`include` |要编译的文件数组。可以使用类似全局的文件模式。|
|`"noImplicitUseStrict": true.` |可以看[Mozilla 严格模式说明文档](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Strict_mode) 有关在严格模式下工作的进一步信息。|

## 修改package.json

添加项目相关指令，完整代码如下，文件路径`./package.json`

```json
{
  "name": "arcgis-4.0.0-ts",
  "version": "1.0.0",
  "description": "A arcgis V4 demo by using typescript",
  "scripts": {
    "dev": "tsc -w --listFiles --noUnusedParameters",
    "build":"tsc",
    "lint": "tslint './src/*.ts'",
    "test": "tsc -V"
  },
  "repository": {
    "type": "git",
    "url": "git+{{your project github ssh}}"
  },
  "keywords": [
    "typescript",
    "arcgis 4.0"
  ],
  "author": "{{your information}}",
  "license": "MIT",
  "bugs": {
    "url": "{{your project github url}}/issues"
  },
  "homepage": "{{your project github url}}#readme",
  "devDependencies": {
    "tslint": "^4.2.0"
  },
  "dependencies": {
    "typescript": "^2.4.1",
    "@types/arcgis-js-api": "^4.7.0"
  }
}
```

# 测试效果

```sh
# 开启开发模式，默认支持保存自动热加载
npm run dev
# 当你在编辑器中修改相关文件，这边会自动重新编译
# 同时在默认严格模式下，岁哦有编译发现有错误的代码，将直接抛异常

# 如果只是想将 *.ts文件编译成 *.js
npm run build

# 执行代码检测
npm run lint

# 测试 typescript 是否安装成功
npm run test
```

# 编码总结

## 完整文件结构

> [完整demo](https://github.com/mowatermelon/learn-arcgis/tree/arcgisV4-TS)

```text
├── build                             // 编译生成文件夹
│   │   ├── main.js                   //编译生成的js文件
│   │   ├── main.js.map               //编译生成的js.map文件
├── service                           //服务相关配置文件夹
│   │   ├── dev.js                    // 启动web服务文件
├── src                               // 未编译代码文件夹
│   │   ├── main.ts                   // 原始未编译的main.ts
│   │   ├── main.d.ts                 // 原始未编译的main.d.ts
├── package.json                      // 项目相关介绍文件
├── README.md                         // 项目说明文件
├── tsconfig.json                     // typescript 编译配置文件
├── index.html                        // 项目默认主页
```