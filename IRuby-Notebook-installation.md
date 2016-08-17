# zeromq info check command (example)
```
otool -L ./.rbenv/versions/2.3.1/lib/ruby/gems/2.3.0/gems/rbczmq-1.7.9/ext/rbczmq/rbczmq_ext.bundle
```

# samples
報告者 | OS | 成否 | zeromq gem | zeromq info | require 'zeromqgem' | Jupyter install | 備考
--- | --- | --- | --- | --- | --- | --- | ---
kozo2 | Mac | 失敗 | ffi-rzmq | homebrew zeromq, /usr/local/Cellar/zeromq/4.1.5/lib/libzmq.5.dylib | 成功 | default python, user local | cell run時にカーネルdie https://gist.github.com/kozo2/9450679ed8caf3cc5bacd9b7b9a87c1c
kozo2 | Mac | 成功 | rb-czmq | homebrew zeromq32 | 成功 | default python, user local | 
kozo2 | Win | 失敗 | ffi-rzmq | conda zeromq | 失敗 | conda install jupyter | 
