Welcome to the iSpace-Project wiki!

# ディレクトリの場所
デスクトップにあるozaki8をクリックする事で、以下の画像のようなホームディレクトリが開きます。<br>
その中で「iSpace-Project」をクリックしてください。<br><br>
![home-dir](https://github.com/ozaki-hr8/iSpace-Project/assets/126661780/745b9b05-fd1d-4221-a2ae-ff09d89ec57e)

このディレクトリでここから作業を進めていきます。<br><br>
![ispace-dir](https://github.com/ozaki-hr8/iSpace-Project/assets/126661780/5269f434-d69a-4129-b835-1e2505902177)


# インタラクションデータ(.pkl)作成
## csvファイルの作成
### csvファイル名について
学習したい物とのインタラクションに対応したcsvファイルを作成する必要があります。
ファイル名は以下の表の通りです。

|  インタラクション対象物体  |  csvファイル名  |
| ---- | ---- |
|  本  |  book_2d.csv  |
|  ボトル  |  bottle_2d.csv  |
|  クッション  |  cushion_2d.csv  |
|  携帯  |  cellphone_2d.csv  |

csvファイルは、`interaction_init_2d.py`ファイルを編集した後に、実行する事で`/iSpace-Project/training_csv/`に生成されます。<br>

### コードの編集
まず、`interaction_init_2d.py`をテキストエディタで開いてください<br><br>
<img src="https://github.com/ozaki-hr8/iSpace-Project/assets/126661780/e5cc0c44-981b-46da-8ee8-9343c12a1ec7" width="640"><br>

以下のように、コードの40行目にある`with open('training_csv/bottle_2d.csv',...`の、`bottle_2d.csv`の部分を学習する物体に応じて、書き換えて**保存**してください。

```python
with open('training_csv/bottle_2d.csv',mode='w' ,newline='') as f:  #ここを書き換える
    csv_writer =csv.writer(f, delimiter=',',quotechar='"',quoting=csv.QUOTE_MINIMAL)
    csv_writer.writerow(landmarks)
break
```

### コードの実行
ディレクトリ内を右クリックし、端末を開いてください。その後、端末に以下のコマンドを入力してください<br>

```
python3 interaction_init_2d.py
```

入力して数秒待つと、カメラ映像が表示されます。**自分がカメラに映っている状態で**「q」キーを押してプログラムを終了させてください。<br>

![camera](https://github.com/ozaki-hr8/iSpace-Project/assets/126661780/beef9ec5-f610-43e7-b0cd-b4b2c6361f32)
