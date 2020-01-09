[webpack 官网起步指南](https://webpack.js.org/guides/getting-started/)

[webpack 中文起步指南](https://www.webpackjs.com/guides/getting-started/)

中文网的部分配置已经失效，可以参考英文官网：

clean-webpack-plugin

webpack.optimize.CommonsChunkPlugin

tree-shaking

缓存部分

##### 扩展链接：

* [html-webpack-plugin：处理html模版](https://www.npmjs.com/package/html-webpack-plugin)

* [html-withimg-loader：处理html模版中的img标签](https://www.npmjs.com/package/html-withimg-loader)

* [html-withimg-loader和file-loader冲突](https://www.cnblogs.com/webSong/p/12118595.html)

* [使用require方式打包html中的图片](https://www.cnblogs.com/zjfblog/p/11242245.html)

* [webpack图片处理汇总](https://www.jianshu.com/p/7ac68719bac5)

* [多页项目的webpack配置](https://blog.csdn.net/logan_LG/article/details/81110577)

* [令webpack的构建加快十倍、DllPlugin的用法](https://blog.csdn.net/technofiend/article/details/52850596)

Tree Shaking介绍：

https://www.cnblogs.com/wzcsqaws/p/11571945.html

https://www.jianshu.com/p/3bde54807f91

遗留问题：

- html和css在引用同一个小图时，会以重复的base64代码包含在各自的文件里（考虑这类图片单独文件夹并保持链接形式）
- html-withimg-loader不支持ejs，会导致html-webpack-plugin解析变量失败（考虑通过require方式引入图片）


我的webpack-demo配置
```js
// package.json
{
  "scripts": {
    "clean": "rm -rf ./src/static/public",
    "dev": "webpack-dev-server --inline --progress --mode development --config config/webpack.dev.js",
    "build:dev": "npm run clean && webpack --mode development --config config/webpack.dev.js",
    "build:dll": "npm run clean && webpack --mode production --config config/webpack.dll.js",
    "build": "npm run clean && NODE_ENV=production webpack --mode production --config config/webpack.prod.js",
    "lint": "eslint --ext .js --cache --fix dev config",
    "precommit": "npm run lint && npm run build"
  },
  "dependencies": {
    "@babel/runtime": "^7.7.7"
  },
  "devDependencies": {
    "@babel/core": "^7.7.7",
    "@babel/plugin-syntax-dynamic-import": "^7.7.4",
    "@babel/plugin-transform-runtime": "^7.7.6",
    "@babel/preset-env": "^7.7.7",
    "@babel/runtime-corejs3": "^7.7.7",
    "babel-eslint": "^11.0.0-beta.2",
    "babel-loader": "^8.0.6",
    "babel-plugin-transform-remove-console": "^6.9.4",
    "clean-webpack-plugin": "^3.0.0",
    "copy-webpack-plugin": "^5.1.1",
    "css-loader": "^3.4.1",
    "eslint": "^6.8.0",
    "eslint-config-prettier": "^6.9.0",
    "eslint-friendly-formatter": "^4.0.1",
    "eslint-plugin-babel": "^5.3.0",
    "eslint-plugin-import": "^2.19.1",
    "eslint-plugin-prettier": "^3.1.2",
    "extract-text-webpack-plugin": "^3.0.2",
    "file-loader": "^5.0.2",
    "html-webpack-plugin": "^4.0.0-beta.11",
    "html-withimg-loader": "^0.1.16",
    "less": "^3.10.3",
    "less-loader": "^5.0.0",
    "mini-css-extract-plugin": "^0.9.0",
    "optimize-css-assets-webpack-plugin": "^5.0.3",
    "postcss-loader": "^3.0.0",
    "prettier": "^1.19.1",
    "style-loader": "^1.1.2",
    "uglify-es": "^3.3.9",
    "url-loader": "^3.0.0",
    "webpack": "^4.41.5",
    "webpack-cli": "^3.3.10",
    "webpack-dev-server": "^3.10.1",
    "webpack-merge": "^4.2.2",
    "workbox-webpack-plugin": "^4.3.1"
  },
  "sideEffects": true
}
```
```js
// webpack.common.js
const path = require('path');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const CopyWebpackPlugin = require('copy-webpack-plugin');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const loadMinified = require('./load-minified');
const buildlList = require('./buildlList');

function resolve(dir) {
  return path.resolve(__dirname, '..', dir);
}

const devMode = process.env.NODE_ENV !== 'production';

const entry = {};
const plugins = [
  new CleanWebpackPlugin(),
  new CopyWebpackPlugin([
    { from: 'dev/public/favicon.ico', to: '../html' },
  ]),
  // new webpack.DllReferencePlugin({
  //   manifest: require('../dll/vendors-manifest.json'),
  // }),
  new MiniCssExtractPlugin({
    filename: devMode ? '../style/[name].css' : '../style/[name].[hash].css',
    chunkFilename: devMode ? '../style/[id].css' : '../style/[name].[chunkhash:8].css',
  }),
];
buildlList.forEach(function(item) {
  entry[item] = `./dev/${item}/js/index`;
  plugins.push(
    new HtmlWebpackPlugin({
      hash: devMode,
      chunks: [item],
      filename: `../html/${item}.html`,
      template: `html-withimg-loader?min=false!./dev/${item}/index.html`,
      serviceWorkerLoader: `<script>${loadMinified(path.resolve(__dirname, 'service-worker-prod.js'))}</script>`,
      minify: devMode
        ? false
        : {
            collapseWhitespace: true,
            removeComments: true,
            removeAttributeQuotes: true, // TODO:
            removeRedundantAttributes: true,
            removeScriptTypeAttributes: true,
            removeStyleLinkTypeAttributes: true,
            minifyCSS: true,
            minifyJS: true,
          },
    })
  );
});

module.exports = {
  entry,
  output: {
    path: resolve('src/static/public/js'),
    filename: '[name].[chunkhash:8].js',
  },
  resolve: {
    extensions: ['.js', '.json'],
    alias: {
      '@': resolve('dev/public'),
      '@style': resolve('dev/public/style'),
      '@img': resolve('dev/public/img'),
    },
  },
  plugins,
  module: {
    rules: [
      {
        test: /\.js$/,
        include: resolve('dev'),
        exclude: /node_modules/,
        use: [
          {
            loader: 'babel-loader',
            options: {
              presets: ['@babel/preset-env'],
              plugins: ['@babel/transform-runtime'],
            },
          },
        ],
      },
      {
        test: /\.(css|less)$/,
        include: resolve('dev'),
        exclude: /node_modules/,
        use: [
          {
            loader: MiniCssExtractPlugin.loader,
            options: {
              hmr: devMode,
            },
          },
          'css-loader',
          'less-loader',
        ],
      },
      {
        test: /\.(png|gif)$/,
        include: resolve('dev'),
        exclude: /node_modules/,
        use: [
          {
            loader: 'url-loader',
            options: {
              name() {
                if (devMode) return '[path][name].[ext]';
                return '[name].[contenthash:8].[ext]';
              },
              outputPath: (name, resourcePath, context) => {
                const relativePath = path.relative(`${context}/dev`, resourcePath);
                const [pathName] = relativePath.match(/^[^/]+/);
                return `../img/${pathName}/${name}`;
              },
              // publicPath: '../img',
              esModule: false,
              limit: 10000,
              quality: 85,
            },
          },
        ],
      },
      {
        test: /\.(jpe?g|svg|woff|woff2|eot|ttf|otf)$/,
        include: resolve('dev'),
        exclude: /node_modules/,
        use: [
          {
            loader: 'file-loader',
            options: {
              name() {
                if (devMode) return '[path][name].[ext]';
                return '[name].[contenthash:8].[ext]';
              },
              outputPath: (name, resourcePath, context) => {
                const relativePath = path.relative(`${context}/dev`, resourcePath);
                const [pathName] = relativePath.match(/^[^/]+/);
                if (/\.(jpe?g|svg)$/.test(name)) {
                  return `../img/${pathName}/${name}`;
                }
                return `../icon/${pathName}/${name}`;
              },
              // publicPath: '../icon',
              esModule: false,
              quality: 85,
            },
          },
        ],
      },
    ],
  },
};

```
```js
// webpack.dll.js
const path = require('path');
const webpack = require('webpack');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');

module.exports = {
  entry: {
    vendors: [
      'react',
      'react-dom',
      'react-router',
      'react-router-dom',
      'redux',
      'react-loadable',
      'react-helmet',
      'i18next',
      'react-i18next',
    ],
  },
  output: {
    path: path.join(__dirname, '..', 'dll'),
    filename: '[name].dll.js',
    library: '[name]_library',
  },
  plugins: [
    new CleanWebpackPlugin(),
    new webpack.DllPlugin({
      path: path.join(__dirname, '..', 'dll/[name]-manifest.json'),
      name: '[name]_library',
    }),
  ],
};
```
```js
// webpack.prod.js
const merge = require('webpack-merge');
const WorkboxPlugin = require('workbox-webpack-plugin');
const OptimizeCSSAssetsPlugin = require('optimize-css-assets-webpack-plugin');
const common = require('./webpack.common');

module.exports = merge(common, {
  plugins: [
    new WorkboxPlugin.GenerateSW({
      cacheId: 'h5-home',
      importWorkboxFrom: 'local',
      swDest: 'service-worker.js',
      clientsClaim: true,
      skipWaiting: true,
      exclude: [/\.html$/],
    }),
  ],
  optimization: {
    minimizer: [new OptimizeCSSAssetsPlugin({})],
    moduleIds: 'hashed',
    runtimeChunk: 'single',
    splitChunks: {
      minSize: 70000,
      automaticNameDelimiter: '.',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
          reuseExistingChunk: true,
        },
      },
    },
  },
});
```
```js
// webpack.dev.js
const path = require('path');
const merge = require('webpack-merge');
const common = require('./webpack.common');

function resolve(dir) {
  return path.resolve(__dirname, '..', dir);
}

module.exports = merge(common, {
  devtool: 'inline-source-map',
  devServer: {
    contentBase: resolve('src/static/public'),
  },
  optimization: {
    usedExports: true,
  },
});
```