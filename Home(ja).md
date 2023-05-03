# アプリケーションについて

このページでは、googletest_guiについて説明します。  
googletest_guiは、googletestフレームワークを使用しているテストの実行、結果の確認、および表示を行います。

# 使い方

この章では、googletest_guiの使い方を説明します。

1. **参照**ボタンをクリックして、テストを実行するための **.exe**ファイルを選択します。  
選択するファイルは、googletestフレームワークを使用したプログラムになります。

<a href="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_002.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_002.png" width="30%"/></a><br>

**.exe**ファイルを選択すると、以下のようにアプリケーションの画面が表示されます。

<a href="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_003.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_003.png" width="30%"/></a><br>

2. 実行するテストケースを、左側のチェックボックスをチェックを有効にして、実行するテストケースを選択します。

<a href="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_004.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_004.png" width="30%"/></a><br>

3. 実行用ボタンが表示されるので、これをクリックします。

4. 選択したテストの実行が完了すると、*結果*列に、実行結果が表示されます。  
パス(出力と期待値が一致)している場合には「OK」が、パスしていない場合には*「NG」*が表示されます。

<a href="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_005.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_005.png" width="30%"/></a><br>

5. **詳細**ボタンをクリックすると、下図のような詳細情報画面が表示されます。

<a href="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_006.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/googletest_gui/wiki/images/google_test_gui/google_test_gui_screen_short_006.png" width="30%"/></a><br>

# テストの実行結果

googletest_guiは、ログファイルをレポートファイルを生成します。  
これらのファイルは、**log**ディレクトリに出力されます。  
**log**ディレクトリは、以下のような構造になっています。  

+ log
    + "TestFileName(WithoutExtention)"
        + "output"
        + "report"

「output」ディレクトリには、プログラム実行中に標準出力に表示された内容を、テキスト形式で保存したファイルが出力されます。ファイルは、テスト関数単位で出力されます。
「report」ディレクトリには、googletestが出力するXML形式のレポートが出力されます。このxmlふぃあるは、googletestフレームワークの"xml:_path_to_output_file_"オプションを指定して出力されるものになります。
生成されるXMLファイルの詳細は<a href="https://google.github.io/googletest/">google_test</a>、<a href="https://google.github.io/googletest/advanced.html#generating-an-xml-report">Generating an XML Report</a>のサイトを参照してください。
