# OpenCVのインストール

Python 3がインストールされてる必要がある。ここでPython 3.5を想定しているので、
別のバージョンを使ってる場合は合わせる必要がある。

```sh
wget https://github.com/opencv/opencv/archive/3.1.0.tar.gz
tar xvzf 3.1.0
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..
make
make install
```

`/usr/local/`以外の場所に入れたい場合は`CMAKE_INSTALL_PREFIX`を変えれば良い。

## トラブルシューティング

### `cmake`が失敗する

依存関係の問題なはずだから、エラーメッセージを見てどの依存関係が足りてないのかを確認。

### `pyenv`のPythonではなくシステムのPythonにインストールされる

`cmake`に次のオプションが渡すと強制的にPythonが選べます。
`$PYENV_ROOT`をpyenvがインストールされているパスに変えるか、
```
export PYENV_ROOT=/path/to/pyenv
```
を予め実行するか。

```
-D PYTHON3_PACKAGES_PATH=$PYENV_ROOT/pythons/3.5.2/lib/python3.5/site-packages \
-D PYTHON3_LIBRARY=$PYENV_ROOT/pythons/3.5.2/lib/libpython3.5m.a \
-D PYTHON3_EXECUTABLE=$PYENV_ROOT/pythons/3.5.2/bin/python
-D PYTHON3_NUMPY_INCLUDE_DIRS=$PYENV_ROOT/pythons/3.5.2/lib/python3.5/site-packages/numpy/core/include
```

### `make install`が失敗する

パーミッションの可能性だったら`sudo`で実行。

## `virtualenv`で使う方法

`virtualenv`で使う場合、コンパイルされたPython用の.soファイルをvirtualenv内にコピーするのが一番楽。

OpenCVのインストールが成功したら、使っているPythonの`site-packages` に
`cv2.cpython-XXXXXXX.so`という名前のファイルが生成されるはずなので、そのファイルをvirtualenvの中の`lib/python3.5/site-packages`にコピーすれば動くはず。

Pythonの`site-packages`の場所は
* システムの場合は`/usr/local/lib/python3.5/site-packages`もしくは`/usr/lib/python3.5/site-packages`の可能性が高い
* pyenvの場合は`$PYENV_ROOT/versions/3.5.2/lib/python3.5/site-packages`のはず