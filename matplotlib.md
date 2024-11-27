# matplotlibcpp セットアップ (Ubuntu)

このドキュメントでは、Ubuntu環境で`matplotlibcpp`をセットアップしてC++プロジェクトで利用する方法を説明します。

---

## 必要な環境

1. **Python3** と開発ライブラリ
2. Python用ライブラリ:
   - `matplotlib`
   - `numpy`
3. **pybind11** (Python-C++バインディング用)
4. **matplotlibcpp.h** ヘッダファイル

---

## セットアップ手順

### 1. Python3と必要なライブラリをインストール

以下のコマンドでPython3と関連ライブラリをインストールします。

```bash
sudo apt update
sudo apt install python3 python3-pip python3-dev
```

次に、Pythonライブラリをインストールします。

```bash
pip3 install matplotlib numpy
```

`pybind11`もインストールします。

```bash
sudo apt install pybind11-dev
```

---

### 2. `matplotlibcpp.h` を取得

`matplotlibcpp`リポジトリをクローンし、必要なヘッダファイルをプロジェクトにコピーします。

```bash
git clone https://github.com/lava/matplotlib-cpp.git
cp matplotlib-cpp/matplotlibcpp.h /your/project/include/
```

`/your/project/include/` はプロジェクトのインクルードディレクトリに置き換えてください。

---

### 3. コードのコンパイルとリンク

#### **CMakeを使用する場合**

以下を`CMakeLists.txt`に追加します。

```cmake
cmake_minimum_required(VERSION 3.10)
project(MatplotlibCppExample)

find_package(Python3 COMPONENTS Development NumPy REQUIRED)
find_package(pybind11 REQUIRED)

include_directories(${Python3_INCLUDE_DIRS})
include_directories(/path/to/your/include)

add_executable(example main.cpp)
target_link_libraries(example ${Python3_LIBRARIES})
```

#### **手動でコンパイルする場合**

以下のコマンドでコンパイルします。

```bash
g++ -std=c++17 main.cpp -o example -I/path/to/your/include -lpython3.8
```

`-lpython3.8`はシステムのPythonバージョンに応じて変更してください（例: `-lpython3.10`）。

---

## サンプルコード

以下を`main.cpp`として保存してください。

```cpp
#include <matplotlibcpp.h>
#include <vector>

namespace plt = matplotlibcpp;

int main() {
    // データ
    std::vector<double> x = {1, 2, 3, 4, 5};
    std::vector<double> y = {1, 4, 9, 16, 25};

    // プロット
    plt::plot(x, y, "r-");
    plt::title("サンプルプロット");
    plt::show();

    return 0;
}
```

次に、以下のコマンドでコンパイル＆実行します。

```bash
g++ -std=c++17 main.cpp -o example -I/path/to/your/include -lpython3.8
./example
```

---

## トラブルシューティング

### **1. Pythonバージョンの問題**
Pythonのバージョンを確認し、適切なバージョンをリンクしているか確認してください。

```bash
python3 --version
```

### **2. 必要なPythonライブラリが見つからない**
以下のコマンドでライブラリを再インストールしてください。

```bash
pip3 install matplotlib numpy
```

### **3. pybind11が見つからない**
以下のコマンドでインストールしてください。

```bash
pip3 install pybind11
```

---

これでUbuntu環境で`matplotlibcpp`を利用する準備が整います！





```
# 最低限必要なCMakeのバージョンを指定
cmake_minimum_required(VERSION 3.22)

# プロジェクトの設定
project(KEKAR2023 VERSION 1.0)

# 使用するC++の標準を指定
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# ビルド成果物の出力ディレクトリを`.build`以下に設定
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/obj)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/obj)

# ヘッダーファイル用のインクルードディレクトリ
include_directories(${CMAKE_SOURCE_DIR}/include)

# ROOTを探す
find_package(ROOT REQUIRED COMPONENTS Spectrum MathMore EG Minuit Gui)
if(ROOT_FOUND)
    include_directories(${ROOT_INCLUDE_DIRS})
else()
    message(FATAL_ERROR "ROOT not found. Please ensure ROOT is installed and accessible.")
endif()

# Python と関連ライブラリを探す
find_package(Python3 COMPONENTS Development NumPy REQUIRED)
find_package(pybind11 REQUIRED)

# Python のヘッダーファイルとライブラリをインクルード
if(Python3_FOUND)
    include_directories(${Python3_INCLUDE_DIRS})
else()
    message(FATAL_ERROR "Python3 not found. Please ensure Python3 is installed and accessible.")
endif()

# 共有コード（sharedディレクトリ）を収集
file(GLOB SHARED_SRC "${CMAKE_SOURCE_DIR}/src/shared/*.cpp")

# 各ソースファイルに対して実行ファイルを作成
file(GLOB EXECUTABLE_SOURCES "${CMAKE_SOURCE_DIR}/src/*.cpp")
foreach(EXECUTABLE_SOURCE ${EXECUTABLE_SOURCES})
    # 実行ファイル名を取得
    get_filename_component(EXECUTABLE_NAME ${EXECUTABLE_SOURCE} NAME_WE)

    # 実行ファイルを作成し、共有コードをリンク
    add_executable(${EXECUTABLE_NAME} ${EXECUTABLE_SOURCE} ${SHARED_SRC})

    # 実行ファイルをbinディレクトリに出力
    set_target_properties(${EXECUTABLE_NAME} PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin
        ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/obj
        LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/obj
    )

    # # ROOTライブラリをリンク
    # target_link_libraries(${EXECUTABLE_NAME} PRIVATE ${ROOT_LIBRARIES})
    
    # ROOTライブラリとPythonライブラリをリンク
    target_link_libraries(${EXECUTABLE_NAME} PRIVATE ${ROOT_LIBRARIES} Python3::Python Python3::NumPy)


    message(STATUS "Executable created: ${EXECUTABLE_NAME}")
endforeach()

# # クリーンターゲットを追加
# add_custom_target(clean-all
#     COMMAND ${CMAKE_COMMAND} -E remove_directory ${CMAKE_BINARY_DIR}
#     COMMAND ${CMAKE_COMMAND} -E echo "[success] Cleaned build directory."
# )

```
