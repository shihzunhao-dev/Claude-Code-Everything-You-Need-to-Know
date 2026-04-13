---
name: perl-patterns
description: 現代 Perl 5.36+ 慣用語、最佳實踐和慣例，用於建立健壯、可維護的 Perl 應用程式。
origin: ECC
---

# 現代 Perl 開發模式

用於建立健壯、可維護應用程式的慣用 Perl 5.36+ 模式和最佳實踐。

## 使用時機

- 撰寫新的 Perl 程式碼或模組
- 審查 Perl 程式碼的慣用語合規性
- 將舊版 Perl 重構為現代標準
- 設計 Perl 模組架構
- 將 pre-5.36 程式碼遷移到現代 Perl

## 如何運作

將這些模式作為對現代 Perl 5.36+ 預設的偏好：簽名、明確模組、專注的錯誤處理和可測試的邊界。以下範例旨在作為起點複製，然後針對你面前的實際應用程式、依賴堆疊和部署模型進行調整。

## 核心原則

### 1. 使用 `v5.36` Pragma

單一的 `use v5.36` 取代了舊的樣板並啟用了 strict、warnings 和子例程簽名。

```perl
# 好：現代前言
use v5.36;

sub greet($name) {
    say "Hello, $name!";
}

# 壞：舊版樣板
use strict;
use warnings;
use feature 'say', 'signatures';
no warnings 'experimental::signatures';

sub greet {
    my ($name) = @_;
    say "Hello, $name!";
}
```

### 2. 子例程簽名

使用簽名以提高清晰度和自動元數檢查。

```perl
use v5.36;

# 好：帶預設值的簽名
sub connect_db($host, $port = 5432, $timeout = 30) {
    # $host 是必要的，其他有預設值
    return DBI->connect("dbi:Pg:host=$host;port=$port", undef, undef, {
        RaiseError => 1,
        PrintError => 0,
    });
}

# 好：用於可變參數的 slurpy 參數
sub log_message($level, @details) {
    say "[$level] " . join(' ', @details);
}

# 壞：手動參數解包
sub connect_db {
    my ($host, $port, $timeout) = @_;
    $port    //= 5432;
    $timeout //= 30;
    # ...
}
```

### 3. Context 敏感性

理解 scalar vs list context — 這是 Perl 的核心概念。

```perl
use v5.36;

my @items = (1, 2, 3, 4, 5);

my @copy  = @items;            # List context：所有元素
my $count = @items;            # Scalar context：計數（5）
say "Items: " . scalar @items; # 強制 scalar context
```

### 4. 後綴解參考

使用後綴解參考語法以提高巢狀結構的可讀性。

```perl
use v5.36;

my $data = {
    users => [
        { name => 'Alice', roles => ['admin', 'user'] },
        { name => 'Bob',   roles => ['user'] },
    ],
};

# 好：後綴解參考
my @users = $data->{users}->@*;
my @roles = $data->{users}[0]{roles}->@*;
my %first = $data->{users}[0]->%*;

# 壞：環繞解參考（在鏈中較難閱讀）
my @users = @{ $data->{users} };
my @roles = @{ $data->{users}[0]{roles} };
```

### 5. `isa` 運算子（5.32+）

中綴型別檢查 — 取代 `blessed($o) && $o->isa('X')`。

```perl
use v5.36;
if ($obj isa 'My::Class') { $obj->do_something }
```

## 錯誤處理

### eval/die 模式

```perl
use v5.36;

sub parse_config($path) {
    my $content = eval { path($path)->slurp_utf8 };
    die "Config error: $@" if $@;
    return decode_json($content);
}
```

### Try::Tiny（可靠的例外處理）

```perl
use v5.36;
use Try::Tiny;

sub fetch_user($id) {
    my $user = try {
        $db->resultset('User')->find($id)
            // die "User $id not found\n";
    }
    catch {
        warn "Failed to fetch user $id: $_";
        undef;
    };
    return $user;
}
```

### 原生 try/catch（5.40+）

```perl
use v5.40;

sub divide($x, $y) {
    try {
        die "Division by zero" if $y == 0;
        return $x / $y;
    }
    catch ($e) {
        warn "Error: $e";
        return;
    }
}
```

## 使用 Moo 的現代 OO

偏好 Moo 進行輕量、現代的 OO。只有在需要其 metaprotocol 時才使用 Moose。

```perl
# 好：Moo class
package User;
use Moo;
use Types::Standard qw(Str Int ArrayRef);
use namespace::autoclean;

has name  => (is => 'ro', isa => Str, required => 1);
has email => (is => 'ro', isa => Str, required => 1);
has age   => (is => 'ro', isa => Int, default  => sub { 0 });
has roles => (is => 'ro', isa => ArrayRef[Str], default => sub { [] });

sub is_admin($self) {
    return grep { $_ eq 'admin' } $self->roles->@*;
}

sub greet($self) {
    return "Hello, I'm " . $self->name;
}

1;

# 用法
my $user = User->new(
    name  => 'Alice',
    email => 'alice@example.com',
    roles => ['admin', 'user'],
);

# 壞：Blessed hashref（無驗證，無 accessor）
package User;
sub new {
    my ($class, %args) = @_;
    return bless \%args, $class;
}
sub name { return $_[0]->{name} }
1;
```

### Moo Role

```perl
package Role::Serializable;
use Moo::Role;
use JSON::MaybeXS qw(encode_json);
requires 'TO_HASH';
sub to_json($self) { encode_json($self->TO_HASH) }
1;

package User;
use Moo;
with 'Role::Serializable';
has name  => (is => 'ro', required => 1);
has email => (is => 'ro', required => 1);
sub TO_HASH($self) { { name => $self->name, email => $self->email } }
1;
```

### 原生 `class` 關鍵字（5.38+，Corinna）

```perl
use v5.38;
use feature 'class';
no warnings 'experimental::class';

class Point {
    field $x :param;
    field $y :param;
    method magnitude() { sqrt($x**2 + $y**2) }
}

my $p = Point->new(x => 3, y => 4);
say $p->magnitude;  # 5
```

## 正規表達式

### 具名捕獲和 `/x` 旗標

```perl
use v5.36;

# 好：帶 /x 的具名捕獲以提高可讀性
my $log_re = qr{
    ^ (?<timestamp> \d{4}-\d{2}-\d{2} \s \d{2}:\d{2}:\d{2} )
    \s+ \[ (?<level> \w+ ) \]
    \s+ (?<message> .+ ) $
}x;

if ($line =~ $log_re) {
    say "Time: $+{timestamp}, Level: $+{level}";
    say "Message: $+{message}";
}

# 壞：位置捕獲（難以維護）
if ($line =~ /^(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2})\s+\[(\w+)\]\s+(.+)$/) {
    say "Time: $1, Level: $2";
}
```

### 預編譯模式

```perl
use v5.36;

# 好：編譯一次，多次使用
my $email_re = qr/^[A-Za-z0-9._%+-]+\@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/;

sub validate_emails(@emails) {
    return grep { $_ =~ $email_re } @emails;
}
```

## 資料結構

### 參考和安全深度存取

```perl
use v5.36;

# Hash 和 array 參考
my $config = {
    database => {
        host => 'localhost',
        port => 5432,
        options => ['utf8', 'sslmode=require'],
    },
};

# 安全深度存取（如果任何層級缺失則回傳 undef）
my $port = $config->{database}{port};           # 5432
my $missing = $config->{cache}{host};           # undef，無錯誤

# Hash slice
my %subset;
@subset{qw(host port)} = @{$config->{database}}{qw(host port)};

# Array slice
my @first_two = $config->{database}{options}->@[0, 1];

# 多變數 for 迴圈（5.36 中為實驗性，5.40 中穩定）
use feature 'for_list';
no warnings 'experimental::for_list';
for my ($key, $val) (%$config) {
    say "$key => $val";
}
```

## 檔案 I/O

### 三參數 Open

```perl
use v5.36;

# 好：帶 autodie 的三參數 open（核心模組，消除 'or die'）
use autodie;

sub read_file($path) {
    open my $fh, '<:encoding(UTF-8)', $path;
    local $/;
    my $content = <$fh>;
    close $fh;
    return $content;
}

# 壞：兩參數 open（shell injection 風險，參見 perl-security）
open FH, $path;            # 絕不這樣做
open FH, "< $path";        # 仍然是壞的 — 模式字串中的使用者資料
```

### Path::Tiny 用於檔案操作

```perl
use v5.36;
use Path::Tiny;

my $file = path('config', 'app.json');
my $content = $file->slurp_utf8;
$file->spew_utf8($new_content);

# 迭代目錄
for my $child (path('src')->children(qr/\.pl$/)) {
    say $child->basename;
}
```

## 模組組織

### 標準專案佈局

```text
MyApp/
├── lib/
│   └── MyApp/
│       ├── App.pm           # 主模組
│       ├── Config.pm        # 設定
│       ├── DB.pm            # 資料庫層
│       └── Util.pm          # 工具函式
├── bin/
│   └── myapp                # 入口點腳本
├── t/
│   ├── 00-load.t            # 編譯測試
│   ├── unit/                # 單元測試
│   └── integration/         # 整合測試
├── cpanfile                 # 依賴
├── Makefile.PL              # 建置系統
└── .perlcriticrc            # Linting 設定
```

### Exporter 模式

```perl
package MyApp::Util;
use v5.36;
use Exporter 'import';

our @EXPORT_OK   = qw(trim);
our %EXPORT_TAGS = (all => \@EXPORT_OK);

sub trim($str) { $str =~ s/^\s+|\s+$//gr }

1;
```

## 工具

### perltidy 設定（.perltidyrc）

```text
-i=4        # 4 空格縮排
-l=100      # 100 字元行長
-ci=4       # 繼續縮排
-ce         # cuddled else
-bar        # 開括號在同一行
-nolq       # 不縮排長引號字串
```

### perlcritic 設定（.perlcriticrc）

```ini
severity = 3
theme = core + pbp + security

[InputOutput::RequireCheckedSyscalls]
functions = :builtins
exclude_functions = say print

[Subroutines::ProhibitExplicitReturnUndef]
severity = 4

[ValuesAndExpressions::ProhibitMagicNumbers]
allowed_values = 0 1 2 -1
```

### 依賴管理（cpanfile + carton）

```bash
cpanm App::cpanminus Carton   # 安裝工具
carton install                 # 從 cpanfile 安裝依賴
carton exec -- perl bin/myapp  # 使用本地依賴執行
```

```perl
# cpanfile
requires 'Moo', '>= 2.005';
requires 'Path::Tiny';
requires 'JSON::MaybeXS';
requires 'Try::Tiny';

on test => sub {
    requires 'Test2::V0';
    requires 'Test::MockModule';
};
```

## 快速參考：現代 Perl 慣用語

| 舊版模式 | 現代替代 |
|---|---|
| `use strict; use warnings;` | `use v5.36;` |
| `my ($x, $y) = @_;` | `sub foo($x, $y) { ... }` |
| `@{ $ref }` | `$ref->@*` |
| `%{ $ref }` | `$ref->%*` |
| `open FH, "< $file"` | `open my $fh, '<:encoding(UTF-8)', $file` |
| `blessed hashref` | 帶型別的 `Moo` class |
| `$1, $2, $3` | `$+{name}`（具名捕獲） |
| `eval { }; if ($@)` | `Try::Tiny` 或原生 `try/catch`（5.40+） |
| `BEGIN { require Exporter; }` | `use Exporter 'import';` |
| 手動檔案操作 | `Path::Tiny` |
| `blessed($o) && $o->isa('X')` | `$o isa 'X'`（5.32+） |
| `builtin::true / false` | `use builtin 'true', 'false';`（5.36+，實驗性） |

## 反模式

```perl
# 1. 兩參數 open（安全風險）
open FH, $filename;                     # 絕不

# 2. 間接物件語法（解析歧義）
my $obj = new Foo(bar => 1);            # 壞
my $obj = Foo->new(bar => 1);           # 好

# 3. 過度依賴 $_
map { process($_) } grep { validate($_) } @items;  # 難以追蹤
my @valid = grep { validate($_) } @items;           # 更好：分開
my @results = map { process($_) } @valid;

# 4. 停用 strict ref
no strict 'refs';                        # 幾乎總是錯的
${"My::Package::$var"} = $value;         # 改用 hash

# 5. 全域變數作為設定
our $TIMEOUT = 30;                       # 壞：可變全域
use constant TIMEOUT => 30;              # 更好：常數
# 最好：帶預設值的 Moo 屬性

# 6. String eval 用於模組載入
eval "require $module";                  # 壞：程式碼注入風險
eval "use $module";                      # 壞
use Module::Runtime 'require_module';    # 好：安全模組載入
require_module($module);
```

**記住**：現代 Perl 是乾淨、可讀且安全的。讓 `use v5.36` 處理樣板，使用 Moo 處理物件，並偏好 CPAN 久經考驗的模組而非手工解決方案。
