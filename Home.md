このwikiではツールで作成したグラフに対して独自の処理を実行する時に使える関数などについてまとめていきます。  
なお、これらのクラスはSystemフォルダにあるので、具体的な処理はそちらを参照してください。


# Processクラス
独自処理を管理するクラスです。  

## void run()
ここに記述された処理が「runボタンが押されたときに実行される処理」となります。  
デフォルトではmyProcess.cppに記述してあります。  

## std::vector<Node*> mNode
グラフの点のポインタのリストです。  
C++11以降なら`for (auto node : mNode)`のように一つ一つの要素に対してループ処理を書くことができます。

## std::vector<Edge*> mEdge
グラフの辺のポインタのリストです。

## void setString(std::string str)
Runボタンの横に引数strに指定された文字列を表示します。



# Nodeクラス
点のクラスです。Process::mNodeの要素一つ一つの関数の処理を呼び出せます。  
例:
```cpp
int id = mNode[0]->GetId(); // 0番目のidを返す
```

## Get~系

### int GetId()
点の識別番号を返します。  
識別番号は0から順に重複の無いように自動的に割り当てられています。

### int GetX()
点のx座標を返します。

### int GetY()
点のy座標を返します。

### std::vector<Node*> GetNextNode()
点に繋がっている点のリストを返します。

### std::vector<Edge*> GetConnectedEdge()
点に繋がっている辺のリストを返します。

### std::string GetValue()
点に割り当てられた値を返します。

### int GetNodeColor()
点の色を返します。

## Set~系

### void SetX(int x)
点のx座標を引数xに設定します。

### void SetY(int y)
点のy座標を引数yに設定します。

### void SetValue(std::string value);
点の値を引数valueに設定します。

### void SetColor(int r, int g, int b);
点の色をRGB値で設定します。r:赤 g:緑 b:青

※現在は点を作成したり削除したりする処理はProcessクラス側では行えません。



# Edgeクラス
線のクラスです。

## Get~系

### int GetId()
線の識別番号を返します。  
識別番号は0から順に重複の無いように自動的に割り当てられています。

### Node* getNode(int i)
線の両端にある点のポインタを返します。  
引数iに0か1を指定することで、片側の点のポインタが得られます。

### std::string GetValue()
線に割り当てられた値を返します。

### int GetEdgeColor()
線の色を返します。

## Set~系

### void SetValue(std::string value);
線の値を引数valueに設定します。

### void SetColor(int r, int g, int b);
点の色をRGB値で設定します。r:赤 g:緑 b:青

