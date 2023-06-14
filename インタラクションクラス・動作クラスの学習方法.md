Welcome to the iSpace-Project wiki!

# ディレクトリの場所
デスクトップにあるozaki8をクリックする事で、以下の画像のようなホームディレクトリが開きます。<br>
その中で「iSpace-Project」をクリックしてください。<br><br>
![home-dir](https://github.com/ozaki-hr8/iSpace-Project/assets/126661780/745b9b05-fd1d-4221-a2ae-ff09d89ec57e)

このディレクトリでここから作業を進めていきます。<br><br>
![ispace-dir](https://github.com/ozaki-hr8/iSpace-Project/assets/126661780/5269f434-d69a-4129-b835-1e2505902177)


# インタラクションデータ(.csv)作成
## csvファイルの作成(初期化)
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
まず、`interaction_init_2d.py`をテキストエディタで開いてください<br>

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

`/iSpace-Project/training_csv/`に空の.csvファイルが生成されていれば成功です。

## 学習データの収集
### コードの編集
学習用のプログラムである`interaction_pre_2d.py`を実行する前に、コードを書き換える必要があります。

まず、`interaction_pre_2d.py`をテキストエディタで開いてください。<br>

40行目以降が以下のようになっているので、class_name変数に、学習内容が入るようコメントを外してください。
```python
#Book
# class_name ="Holding Book"
# class_name ="Reading Book"
# class_name ="None"

#Botttle
class_name ="Holding Bottle"
# class_name ="Drinking"
# class_name ="None"

...

```

250行目以降が以下のようになっているので、インタラクションする物体の部分のコメントを外してください。

```python
# if obj == '67': #cell phone
#     x = float(xyxy[0]) / wval
#     y = float(xyxy[1]) / hval
#     w = float(xyxy[2] - xyxy[0]) / wval
#     h = float(xyxy[3] - xyxy[1]) / hval
# if obj == '73': #book
#     x = float(xyxy[0]) / wval
#     y = float(xyxy[1]) / hval
#     w = float(xyxy[2] - xyxy[0]) / wval
#     h = float(xyxy[3] - xyxy[1]) / hval
#     z = round(dataset.depth_frame.get_distance(round(wval*(x+w/2)), round(hval*(y+h/2)))*100)
# if obj == '66': #keyboard
# x = float(xyxy[0]) / wval
# y = float(xyxy[1]) / hval
# w = float(xyxy[2] - xyxy[0]) / wval
# h3= float(xyxy[3] - xyxy[1]) / hval
if obj == '1': #bottle
    x = float(xyxy[0]) / wval
    y = float(xyxy[1]) / hval
    w = float(xyxy[2] - xyxy[0]) / wval
    h = float(xyxy[3] - xyxy[1]) / hval
...
```
337行目以降が以下のようになっているので、`training_csv/bottle_2d.csv`の部分のcsvファイル名を物体に応じて書き換えてください。

```python
with open('training_csv/bottle_2d.csv',mode='a' ,newline='') as f:
    if(x!=0 or class_name=='None'):
        csv_writer =csv.writer(f, delimiter=',',quotechar='"',quoting=csv.QUOTE_MINIMAL)
        csv_writer.writerow(row)
```


全ての書き換えが終わったら、**コードの保存**を忘れないようにしてください。

### コードの実行

**カメラに対象の物体が一切映らないように、片付けを行ってください**

ディレクトリ内を右クリックし、端末を開いてください。その後、端末に以下のコマンドを入力してください<br>

```
python3 interaction_pre_2d.py --source 6 --classes 9 1
```

|  引数名  |  説明  |
| ---- | ---- |
|  --source  |  カメラ番号の指定。異なるカメラからの映像が出た場合、2、4などに変更して対応してください。  |
|  --classes  |  検知するターゲットのクラス番号。9がperson、1がbottleです。1の方を物に応じて変更してください。  |

以下のような画面が出てきたら成功です。
対象とのインタラクションを10秒ほど行った後に、「q」キーを押して画面を閉じてください。

![capture](https://github.com/ozaki-hr8/iSpace-Project/assets/126661780/58c20c68-adfd-4487-8742-acccd7709e03)

変数class_nameを編集し、同様の作業を対象の物体の全てのインタラクションについて行ってください。