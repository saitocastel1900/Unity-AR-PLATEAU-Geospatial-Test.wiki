Plateauとは、国土交通省が主導する日本全国の3D都市モデルの設備・オープンデータ化プロジェクトのことらしい。  

- 方法1:G空間情報センターで公開されている、PlateauProjectの3D都市モデルを入手する(fbx,objなど色々な形式がある)  
https://www.geospatial.jp/ckan/dataset/plateau  

- Zip形式データの中身  
blog：建物データ  
│  
├─lod1：テクスチャ無  
|  
├─lod2：テクスチャ有  
brind：後援、歩道橋など  
|  
dem：地面の起伏データ  
|  
metadata  
|  
train：道路のデータ  

- 方法2:PLATEAU-SDK-for-Unityを使って、都市データをインポートする  
![スクリーンショット 2023-05-12 043846](https://github.com/saitocastel1900/Unity-AR-PLATEAU-Geospatial-Test/assets/96648305/c3236a19-bb0d-4d0b-b559-d9fcb97616f8)  
[https://synesthesias.github.io/PLATEAU-SDK-for-Unity/index.html]