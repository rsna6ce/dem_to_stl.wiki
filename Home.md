# dem_to_stl

Lunar/LROC::QuickMapのDEM標高マップの、スクショ画像から3Dモデルを生成するプログラムを作ってみました。

![sample](https://github.com/user-attachments/assets/36b8a3d0-b385-4f24-aa1b-294d1b3cf3c4)

## プログラムの実行

### git cloneしてVisualStudioでビルドする場合
* プログラミングしている人向け (詳細は省略)
  * git clone
  * visual studio 2019でビルド
  * 実行

### ダウンロード
* [トップページ](https://github.com/rsna6ce/dem_to_stl)の緑の`<> Code`ボタンを押す
* Download ZIPを押す
* ダウンロードしたzipファイルをすべて展開する
* dem_to_stl-mainフォルダの中の`build.bat`をダブルクリックして起動する
    * Windows によって PC が保護されましたと出た場合は、詳細からの実行ボタンを押す
    * Windows10/11環境ならビルドできるはず（エラーが出たらごめんなさい）
* `dem_to_stl\bin\Release`フォルダの中の`dem_to_stl.exe`をダブルクリックして実行する

## 使い方
* Quickmapにアクセス　https://quickmap.lroc.asu.edu/ \
![image](https://github.com/user-attachments/assets/2d74a73d-7633-47e8-9a5e-5e085f517b69)

* 好きな地形をダブルクリックしながら拡大していく（有名なコペルニクスクレーターの例） \
![image](https://github.com/user-attachments/assets/13a10fee-41f5-4da0-bf21-b9a729c6e095)

* Filter layers -> LRO LOLA -> SLDEM2015(+LOLA) をチェックしてレイヤー有効可 \
![image](https://github.com/user-attachments/assets/b464d3a1-8e06-4333-9177-234e2e8bca17)

* Windowsキー＋Shift＋Sを押して、矩形スクリーンショットを取ります \
![image](https://github.com/user-attachments/assets/e65f8bdb-21b5-4baa-91ce-a9b2b1066b71)

* Windowsペイントソフトなどに貼り付けてpngファイルとして保存します \
![image](https://github.com/user-attachments/assets/797f0f39-82d8-4be8-a297-2cdb22702413)

* dem_to_stl.exeを起動、input fileの `...`ボタンを押して、pngファイルを読み込む \
![image](https://github.com/user-attachments/assets/7760aa3a-78d2-46e7-bcea-51edbb9b415f)

* output fileの`...`ボタンを押して、保存するstlファイル名を登録する \
![image](https://github.com/user-attachments/assets/d050a442-91ab-45ba-80b2-d7dc013abe50)

* generate STLボタンを押してSTLファイルを実行、終わったらfinishedと表示される
![image](https://github.com/user-attachments/assets/7ade9a5f-d7a2-4d25-aaa7-a7f5db476e46)

* 生成されたSTLファイルをダブルクリックするとWindows規定のプログラムで起動して観察できる \
（もしプログラムがなければ、Microsftストアで3Dbuilderや3Dviewerをインストールできる（無料）） \
![image](https://github.com/user-attachments/assets/a9363383-865e-4f8b-a96b-121add8ba277)
