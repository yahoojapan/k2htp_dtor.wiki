# 概要説明 [![To English](../wiki/images/jp.png)](Overview)
K2HTPDTORの説明ををします。

以下の例は、K2HASHデータの操作のトランザクションを [CHMPX](https://github.com/yahoojapan/chmpx/) を利用して、他ホストに転送し、[K2HASH](https://github.com/yahoojapan/k2hash/) データの複製を作成するモデルです。

![Overview](../wiki/images/k2htpdtor_overview.png)


上記の図のトランザクションの転送の流れを説明します。

1. アプリケーションがK2HASHデータを操作します。
2. K2HASHライブラリによりK2HASHデータの操作をトランザクションのデータとしてK2HTPDTORに引き渡されます。
3. K2HTPDTORは、CHMPXプログラム（スレーブノード）を使い、CHMPXプログラム（サーバーノード）にトランザクションデータを送ります。
4. CHMPXプログラム（サーバーノード）がトランザクションデータを受け取り、そのデータをK2HTPDTORSVRに引き渡します。
5. K2HTPDTORSVRによりK2HASHにトランザクションデータの示す操作が行われ、K2HASHの複写ができます。

この例では、K2HTPDTORSVRプログラム（本K2HTPDTORと一緒に公開されている受信専用プログラム）を利用して、K2HASHデータの複製を行っています。

K2HTPDTORプログラム（シェアードライブラリ）は、設定によりトランザクションのフィルタリングができ、またトランザクションからK2HASHデータのアーカイブデータを出力できます。  
K2HTPDTORSVRプログラムも、設定により、トランザクションからK2HASHデータのアーカイブデータを出力、指定した外部プログラムを起動してトランザクションデータを引き渡したり、CHMPXを利用して再転送したりできます。

トランザクションデータの転送には、CHMPXを利用していますので、転送の際に多重化、ブロードキャスト、選択的な転送などもCHMPXの設定でできます。
