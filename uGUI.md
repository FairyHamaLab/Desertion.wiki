## uGUIとは
チャットやボタンなど、画面上のUIを作成するための機能。もともとGUIという同じ機能を提供するものがあったが、改変されてより使いやすいuGUIが新しく登場した。比較的新しい機能のため、uGUIを調べていたらGUIの記事が混じっていた...ということがあるので注意

## uGUIの使い方
uGUIには、ButtonやTextや入力欄のInputFieldなどがある。これらは「2D画面」役のCanvasと呼ばれるオブジェクトの子オブジェクトとして追加していく。  
だからまず、Hierarchy > Create > UI > Canvasを作る。それからボタンやテキストを追加していく。  
なお、いきなりテキストを追加してもCanvasが作成される。
UIをスクリプトで操作するときは、  
public Text test;  
test.text = "string";  
などもあるし、  
GetComponent<Text>().text = "string";  
とかもある。