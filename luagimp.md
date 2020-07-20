By using this variable, you can access every function, variable and module included in luaGIMP library. For example:
```
luagimp.file.new({})
```
This and many other library tables also has its own fields, such as variables field, which shouldn't be affected by you.

<h1>Usage:</h1>

```
luagimp
```

<hr>
<h1>Modules:</h1>
<ul>
<li>[[file|luagimp.file]]</li>
<li>[[layer|luagimp.layer]]</li>
<li>[[view|luagimp.view]]</li>
</ul>
<h1>Functions:</h1>
<ul>
<li>[[help()|luagimp.help()]]</li>
<li>[[init()|luagimp.init()]]</li>
<li>[[log()|luagimp.log()]]</li>
<li>[[set_log_output()|luagimp.set_log_output()]]</li>
</ul>
<h1>Fields (safe to use):</h1>
<ul>
<li>[[_DEBUG|luagimp._DEBUG]]</li>
</ul>
<h1>Fields (read-only):</h1>
<ul>
<li>[[variables.active_file|luagimp.variables.active_file]]</li>
</ul>