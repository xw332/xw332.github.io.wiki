* [webpack 官网起步指南](https://webpack.js.org/guides/getting-started/)

* [webpack 中文起步指南](https://www.webpackjs.com/guides/getting-started/)

中文网的部分配置已经失效，可以参考英文官网：
clean-webpack-plugin
webpack.optimize.CommonsChunkPlugin
tree-shaking
缓存

* [令webpack的构建加快十倍、DllPlugin的用法](https://blog.csdn.net/technofiend/article/details/52850596)

Tree Shaking介绍：

https://www.cnblogs.com/wzcsqaws/p/11571945.html

https://www.jianshu.com/p/3bde54807f91


我的webpack-demo配置
```js
// webpack.common.js
const path = require('path');
const webpack = require('webpack');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const CopyWebpackPlugin = require('copy-webpack-plugin');

module.exports = {
  entry: {
    index: path.resolve(__dirname, '..', 'src/index'),
  },
  output: {
    filename: '[name].[contenthash:8].js',
    path: path.resolve(__dirname, '..', 'dist'),
  },
  resolve: {
    extensions: ['.js', '.json', '.jsx'],
    alias: {
      '@': path.resolve(__dirname, '..', 'src'),
    },
  },
  module: {
    rules: [
      {
        test: /\.(js|jsx)$/,
        include: path.resolve(__dirname, '..', 'src'),
        use: 'babel-loader',
      },
      {
        test: /\.(css|less)$/,
        include: path.resolve(__dirname, '..', 'src'),
        use: [
          { loader: 'style-loader' },
          {
            loader: 'css-loader',
            options: {
              modules: true,
            },
          },
          { loader: 'less-loader' },
        ],
      },
      {
        test: /\.(png|svg|jpg|gif)$/,
        include: path.resolve(__dirname, '..', 'src'),
        use: ['file-loader'],
      },
      {
        test: /\.(woff|woff2|eot|ttf|otf)$/,
        include: path.resolve(__dirname, '..', 'src'),
        use: ['file-loader'],
      },
    ],
  },
  plugins: [
    new CleanWebpackPlugin(),
    new webpack.DllReferencePlugin({
      manifest: require('../dll/vendors-manifest.json'),
    }),
    new CopyWebpackPlugin([
      { from: 'dll/vendors.dll.js', to: '' },
    ]),
  ],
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
      'antd',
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
const path = require('path');
const merge = require('webpack-merge');
const WorkboxPlugin = require('workbox-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const loadMinified = require('./load-minified');
const common = require('./webpack.common');
const workbox = require('./workbox');

module.exports = merge(common, {
  plugins: [
    new WorkboxPlugin.GenerateSW(workbox),
    new HtmlWebpackPlugin({
      template: './src/index.html',
      inject: true,
      minify: {
        removeComments: true,
        collapseWhitespace: true,
        removeAttributeQuotes: true,
      },
      serviceWorkerLoader: `<script>${loadMinified(path.resolve(__dirname, 'service-worker-prod.js'))}</script>`,
    }),
  ],
  optimization: {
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