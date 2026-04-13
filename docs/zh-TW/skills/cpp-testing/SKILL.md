---
name: cpp-testing
description: 只有在撰寫/更新/修復 C++ 測試、設定 GoogleTest/CTest、診斷失敗或不穩定的測試，或新增覆蓋率/sanitizer 時才使用。
origin: ECC
---

# C++ 測試（Agent Skill）

使用 CMake/CTest 搭配 GoogleTest/GoogleMock 的現代 C++（C++17/20）以 agent 為中心的測試工作流程。

## 何時使用

- 撰寫新的 C++ 測試或修復現有測試
- 為 C++ 元件設計單元/整合測試覆蓋率
- 新增測試覆蓋率、CI 把關或迴歸保護
- 設定 CMake/CTest 工作流程以一致執行
- 調查測試失敗或不穩定行為
- 為記憶體/競態診斷啟用 sanitizer

### 何時不使用

- 實作新的產品功能而不變更測試
- 與測試覆蓋率或失敗無關的大規模重構
- 不需要驗證測試迴歸的效能調整
- 非 C++ 專案或非測試任務

## 核心概念

- **TDD 循環**：紅 → 綠 → 重構（測試優先，最小修復，然後清理）。
- **隔離**：偏好依賴注入和假物件，而非全域狀態。
- **測試佈局**：`tests/unit`、`tests/integration`、`tests/testdata`。
- **Mock vs fake**：mock 用於互動，fake 用於有狀態行為。
- **CTest 探索**：使用 `gtest_discover_tests()` 進行穩定的測試探索。
- **CI 信號**：先執行子集，然後執行完整套件並帶 `--output-on-failure`。

## TDD 工作流程

遵循紅 → 綠 → 重構循環：

1. **紅**：撰寫捕獲新行為的失敗測試
2. **綠**：實作通過測試所需的最小變更
3. **重構**：測試保持綠色時進行清理

```cpp
// tests/add_test.cpp
#include <gtest/gtest.h>

int Add(int a, int b); // 由生產程式碼提供。

TEST(AddTest, AddsTwoNumbers) { // 紅
  EXPECT_EQ(Add(2, 3), 5);
}

// src/add.cpp
int Add(int a, int b) { // 綠
  return a + b;
}

// 重構：測試通過後簡化/重新命名
```

## 程式碼範例

### 基本單元測試（gtest）

```cpp
// tests/calculator_test.cpp
#include <gtest/gtest.h>

int Add(int a, int b); // 由生產程式碼提供。

TEST(CalculatorTest, AddsTwoNumbers) {
    EXPECT_EQ(Add(2, 3), 5);
}
```

### Fixture（gtest）

```cpp
// tests/user_store_test.cpp
// 虛擬程式碼存根：將 UserStore/User 替換為專案型別。
#include <gtest/gtest.h>
#include <memory>
#include <optional>
#include <string>

struct User { std::string name; };
class UserStore {
public:
    explicit UserStore(std::string /*path*/) {}
    void Seed(std::initializer_list<User> /*users*/) {}
    std::optional<User> Find(const std::string &/*name*/) { return User{"alice"}; }
};

class UserStoreTest : public ::testing::Test {
protected:
    void SetUp() override {
        store = std::make_unique<UserStore>(":memory:");
        store->Seed({{"alice"}, {"bob"}});
    }

    std::unique_ptr<UserStore> store;
};

TEST_F(UserStoreTest, FindsExistingUser) {
    auto user = store->Find("alice");
    ASSERT_TRUE(user.has_value());
    EXPECT_EQ(user->name, "alice");
}
```

### Mock（gmock）

```cpp
// tests/notifier_test.cpp
#include <gmock/gmock.h>
#include <gtest/gtest.h>
#include <string>

class Notifier {
public:
    virtual ~Notifier() = default;
    virtual void Send(const std::string &message) = 0;
};

class MockNotifier : public Notifier {
public:
    MOCK_METHOD(void, Send, (const std::string &message), (override));
};

class Service {
public:
    explicit Service(Notifier &notifier) : notifier_(notifier) {}
    void Publish(const std::string &message) { notifier_.Send(message); }

private:
    Notifier &notifier_;
};

TEST(ServiceTest, SendsNotifications) {
    MockNotifier notifier;
    Service service(notifier);

    EXPECT_CALL(notifier, Send("hello")).Times(1);
    service.Publish("hello");
}
```

### CMake/CTest 快速入門

```cmake
# CMakeLists.txt（節錄）
cmake_minimum_required(VERSION 3.20)
project(example LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
# 優先使用專案鎖定版本。如果使用 tag，請依專案政策使用固定版本。
set(GTEST_VERSION v1.17.0) # 調整至專案政策。
FetchContent_Declare(
  googletest
  # Google Test framework（官方 repository）
  URL https://github.com/google/googletest/archive/refs/tags/${GTEST_VERSION}.zip
)
FetchContent_MakeAvailable(googletest)

add_executable(example_tests
  tests/calculator_test.cpp
  src/calculator.cpp
)
target_link_libraries(example_tests GTest::gtest GTest::gmock GTest::gtest_main)

enable_testing()
include(GoogleTest)
gtest_discover_tests(example_tests)
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j
ctest --test-dir build --output-on-failure
```

## 執行測試

```bash
ctest --test-dir build --output-on-failure
ctest --test-dir build -R ClampTest
ctest --test-dir build -R "UserStoreTest.*" --output-on-failure
```

```bash
./build/example_tests --gtest_filter=ClampTest.*
./build/example_tests --gtest_filter=UserStoreTest.FindsExistingUser
```

## 除錯失敗

1. 使用 gtest filter 重新執行單一失敗的測試。
2. 在失敗的斷言周圍新增範圍日誌。
3. 啟用 sanitizer 重新執行。
4. 找到根本原因後擴展至完整套件。

## 覆蓋率

偏好目標層級設定而非全域標誌。

```cmake
option(ENABLE_COVERAGE "Enable coverage flags" OFF)

if(ENABLE_COVERAGE)
  if(CMAKE_CXX_COMPILER_ID MATCHES "GNU")
    target_compile_options(example_tests PRIVATE --coverage)
    target_link_options(example_tests PRIVATE --coverage)
  elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    target_compile_options(example_tests PRIVATE -fprofile-instr-generate -fcoverage-mapping)
    target_link_options(example_tests PRIVATE -fprofile-instr-generate)
  endif()
endif()
```

GCC + gcov + lcov：

```bash
cmake -S . -B build-cov -DENABLE_COVERAGE=ON
cmake --build build-cov -j
ctest --test-dir build-cov
lcov --capture --directory build-cov --output-file coverage.info
lcov --remove coverage.info '/usr/*' --output-file coverage.info
genhtml coverage.info --output-directory coverage
```

Clang + llvm-cov：

```bash
cmake -S . -B build-llvm -DENABLE_COVERAGE=ON -DCMAKE_CXX_COMPILER=clang++
cmake --build build-llvm -j
LLVM_PROFILE_FILE="build-llvm/default.profraw" ctest --test-dir build-llvm
llvm-profdata merge -sparse build-llvm/default.profraw -o build-llvm/default.profdata
llvm-cov report build-llvm/example_tests -instr-profile=build-llvm/default.profdata
```

## Sanitizer

```cmake
option(ENABLE_ASAN "Enable AddressSanitizer" OFF)
option(ENABLE_UBSAN "Enable UndefinedBehaviorSanitizer" OFF)
option(ENABLE_TSAN "Enable ThreadSanitizer" OFF)

if(ENABLE_ASAN)
  add_compile_options(-fsanitize=address -fno-omit-frame-pointer)
  add_link_options(-fsanitize=address)
endif()
if(ENABLE_UBSAN)
  add_compile_options(-fsanitize=undefined -fno-omit-frame-pointer)
  add_link_options(-fsanitize=undefined)
endif()
if(ENABLE_TSAN)
  add_compile_options(-fsanitize=thread)
  add_link_options(-fsanitize=thread)
endif()
```

## 不穩定測試防護措施

- 絕不使用 `sleep` 進行同步；使用條件變數或 latch。
- 讓每個測試的暫存目錄保持唯一，並始終清理。
- 避免單元測試中對真實時間、網路或檔案系統的依賴。
- 對隨機輸入使用確定性種子。

## 最佳實踐

### 應做

- 保持測試確定性和隔離性
- 偏好依賴注入而非全域
- `ASSERT_*` 用於前置條件，`EXPECT_*` 用於多重檢查
- 在 CTest 標籤或目錄中分開單元 vs 整合測試
- 在 CI 中執行 sanitizer 以偵測記憶體和競態

### 不應做

- 不要在單元測試中依賴真實時間或網路
- 當可以使用條件變數時，不要用 sleep 作為同步
- 不要過度 mock 簡單的值物件
- 不要對非關鍵日誌使用脆弱的字串匹配

### 常見陷阱

- **使用固定的暫存路徑** → 每個測試生成唯一的暫存目錄並清理。
- **依賴掛鐘時間** → 注入時鐘或使用假時間來源。
- **不穩定的並發測試** → 使用條件變數/latch 和有界等待。
- **隱藏的全域狀態** → 在 fixture 中重置全域狀態或移除全域。
- **過度 mock** → 對有狀態行為偏好 fake，只 mock 互動。
- **缺少 sanitizer 執行** → 在 CI 中新增 ASan/UBSan/TSan build。
- **只在 debug build 上的覆蓋率** → 確保覆蓋率目標使用一致的標誌。

## 選擇性附錄：模糊測試 / 屬性測試

只有在專案已支援 LLVM/libFuzzer 或屬性測試程式庫時才使用。

- **libFuzzer**：最適合 I/O 最少的純函式。
- **RapidCheck**：用於驗證不變量的屬性測試。

最小的 libFuzzer 測試框架（虛擬程式碼：替換 ParseConfig）：

```cpp
#include <cstddef>
#include <cstdint>
#include <string>

extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    std::string input(reinterpret_cast<const char *>(data), size);
    // ParseConfig(input); // 專案函式
    return 0;
}
```

## GoogleTest 的替代方案

- **Catch2**：header-only，表達性 matcher
- **doctest**：輕量級，最小編譯開銷
