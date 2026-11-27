==============================================
Windows 側のセットアップ：バイナリ版とソース版
==============================================

この章は、自分で用意した Windows PC で事前検証する場合の手順です。ハッカソン当日は、セットアップと AGX ライセンス認証が済んだ会場のシミュレータ PC を使えるため、この作業は不要です。

Windows PC でシミュレータを動かす方法は、2 つあります。配布されたビルド済みプレイヤーを使う方法と、ソースから Unity プロジェクトをビルドする方法です。どちらを選んでもシミュレータの動作は同じですが、ROS の接続先 IP アドレスを変更できるかどうかに、大きな違いがあります。配布バイナリは、ビルド時の設定によって接続先を変更できないことがあります。自分で接続先を設定する必要がある場合は、ルート B を選んでください。

- **ルート A（バイナリ）**：Unity Editorは不要です。配布物を展開するだけで実行できます（AGX ライセンスのアクティベーションが必要です）。
- **ルート B（ソース）**：Unity Editor 2022.3.62f3 と、AGX ライセンスのアクティベーションが必要です。

ルート A：配布バイナリを使う
------------------------------

運営から配布されたビルド済みプレイヤーを展開します。このルートでは、Unity Editor と Unity のライセンスは不要です。

1. **配布物は、フォルダごと展開します。** Windows の Unity プレイヤーは、実行ファイル単体では動きません。 ``UnityPlayer.dll`` と ``<名前>_Data`` フォルダ一式が必要です。exe だけを別の場所にコピーしないでください。展開後のフォルダ構成は、おおむね次のようになります（名前は例です。配布物によって異なります）。

   .. code-block:: text

      OperaSim-AGX\                 ← 配布フォルダをそのまま展開した例
      ├── OperaSim.exe             ← 実行ファイルの例（配布物によって名前は異なります）
      ├── UnityPlayer.dll
      └── OperaSim_Data\
          ├── Managed\
          └── Plugins\
              └── x86_64\          ← AGX Dynamics のネイティブ DLL とランタイムデータ

2. AGX のライセンスファイル（ ``.lfx`` または ``.lic`` ）を、実行ファイルがあるフォルダか、その下のフォルダに置きます。詳しくは :doc:`agx-license` を参照してください。プレイヤーはカレントディレクトリから再帰的にライセンスを探すので、エクスプローラーで exe をダブルクリックするのではなく、exe があるフォルダをカレントディレクトリにして起動するのが確実です。
3. ROS の接続設定が、使う環境に合っているかを確認します。HUD で接続先を入力できず、設定が合わない場合は、ルート B のソースビルドに切り替えてください。
4. PowerShell で実行ファイルのあるフォルダに移動し、プレイヤーを起動します。次の例のフォルダと ``OperaSim.exe`` は、実際の場所とファイル名に置き換えてください。

   .. code-block:: powershell

      Set-Location C:\work\OperaSim-AGX
      .\OperaSim.exe

   セットアップ画面が表示されたら、 :doc:`simulator-operation` に進んでください。

DLL が不足して起動できない場合は、 :doc:`troubleshooting` を参照してください（ ``MSVCP`` や ``VCRUNTIME`` に関するエラーであれば、Visual C++ 再頒布可能パッケージをインストールすると解決することがあります）。

ルート B：ソースからビルドする
--------------------------------

ソースの入手と Unity プロジェクトの起動
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Git for Windows をインストールし、シミュレータ本体の ``hackathon`` ブランチをクローンします。保存先には、日本語や空白を含まない短いパスをおすすめします。

   .. code-block:: powershell

      New-Item -ItemType Directory -Force C:\work | Out-Null
      git clone -b hackathon https://github.com/pwri-opera/OperaSim-AGX.git C:\work\OperaSim-AGX

   ハッカソン運営から別の URL やブランチを指定された場合は、そちらを使ってください。
2. Unity Hub をインストールします（公式サイト： `https://unity.com/download <https://unity.com/download>`_ ）。続いて、Unity **2022.3.62f3** をインストールします（ ``ProjectVersion.txt`` で指定されているバージョンです）。Unity Hub の一覧に表示されない場合は、 `Unity Editor Archive <https://unity.com/releases/editor/archive>`_ から 2022.3.62f3 を入手してください。
3. Unity Hub で「Add」→「Add project from disk」を選び、クローンしたフォルダを追加して、2022.3.62f3 で開きます。初回は、パッケージの解決とインポートに時間がかかります。
4. Unity Editor を使うには、Unity のライセンスが必要です。どのプランや契約形態のライセンスを使えるかは、Unity の契約条件に従います。
5. ``Packages/manifest.json`` にある Git 依存パッケージ（ ``com.unity.robotics.ros-tcp-connector`` と ``com.unity.robotics.urdf-importer`` ）は、自動的に解決されます。バージョンは ``Packages/packages-lock.json`` に固定されているので、更新せずにそのまま使ってください。
6. プロジェクトを開いたら、Project ウィンドウから ``Assets/Scenes/GameScene.unity`` を開きます。 

AGX ライセンスのアクティベーション（エディタ）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

この PC に有効な AGX ライセンスがあるかを :ref:`agx-editor-activation` の手順で確認します。有効なライセンスがなければ、同じ手順でアクティベーションしてください。
