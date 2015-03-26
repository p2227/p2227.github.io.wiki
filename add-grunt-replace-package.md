## 增加包 grunt-replace

### 背景
* 项目使用：angular,grunt
* 项目已经在跑，有一个配置项，开发的时候与生产环境不一样，经常需要在svn更新后修改，很麻烦
* 参考文章： http://segmentfault.com/blog/houxiyang/1190000002538772

### 过程重点记录
第一次运行`grunt replace:development`的时候报错 

```
Running "replace:development" (replace) task
Warning: Destination is not defined! If you want to overwrite files, then make sure to set overwrite: true. If you don't wish to overwrite, then make sure to set a destination Use --force to continue.

Aborted due to warnings.
```

把错误google,发现几乎是在描述一个叫`grunt-text-replace`的包，意识到应该是名字冲突了
修改`Gruntfile.js`
```javascript
  grunt.loadNpmTasks('grunt-replace');
  grunt.renameTask('replace','gruntReplace');
```
就没事了


### 体会
1. generator-env-config 这个包只是用来生成development.json、config.js这些文件，也可以手动去添加这些文件的
1. 但也说明，有些命令可以帮你生成好项目的种子框架
1. 参考文章中的yo也是要安装的 `npm install yo -g`
1. 执行`npm install grunt-replace --save-dev`，会自动修改`package.json`

### 最后结果
到最后，还是决定把开发变量`__DEV__`加到window下就好了，不用angular的constant

目录结构如下
```
│  const.js
│
└─environments
        development.json
        production.json
```

const.js
```javascript
!function(){
    window.__DEV__ = !!'@@dev';
}();
```


development.json
```javascript
{
  "dev": 1
}
```


production.json
```javascript
{
  "dev": ""
}
```

以后 if(``__DEV__``) 就说明是开发环境