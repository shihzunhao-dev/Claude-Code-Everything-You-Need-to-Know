---
name: perl-security
description: 全面的 Perl 安全性，涵蓋 taint 模式、輸入驗證、安全程序執行、DBI 參數化查詢、web 安全性（XSS/SQLi/CSRF）和 perlcritic 安全策略。
origin: ECC
---

# Perl 安全性模式

Perl 應用程式的全面安全指南，涵蓋輸入驗證、注入防護和安全程式碼實踐。

## 使用時機

- 在 Perl 應用程式中處理使用者輸入
- 建立 Perl web 應用程式（CGI、Mojolicious、Dancer2、Catalyst）
- 審查 Perl 程式碼的安全漏洞
- 使用使用者提供的路徑執行檔案操作
- 從 Perl 執行系統命令
- 撰寫 DBI 資料庫查詢

## 如何運作

從 taint 感知的輸入邊界開始，然後向外移動：驗證和 untaint 輸入，保持檔案系統和程序執行受限，並在所有地方使用參數化 DBI 查詢。以下範例展示了此 skill 期望你在發布接觸使用者輸入、shell 或網路的 Perl 程式碼之前應用的安全預設值。

## Taint 模式

Perl 的 taint 模式（`-T`）追蹤來自外部來源的資料，並防止它在未經明確驗證的情況下用於不安全的操作。

### 啟用 Taint 模式

```perl
#!/usr/bin/perl -T
use v5.36;

# Tainted：來自程式外部的任何內容
my $input    = $ARGV[0];        # Tainted
my $env_path = $ENV{PATH};      # Tainted
my $form     = <STDIN>;         # Tainted
my $query    = $ENV{QUERY_STRING}; # Tainted

# 早期 sanitize PATH（在 taint 模式中必要）
$ENV{PATH} = '/usr/local/bin:/usr/bin:/bin';
delete @ENV{qw(IFS CDPATH ENV BASH_ENV)};
```

### Untainting 模式

```perl
use v5.36;

# 好：使用特定 regex 驗證和 untaint
sub untaint_username($input) {
    if ($input =~ /^([a-zA-Z0-9_]{3,30})$/) {
        return $1;  # $1 是 untainted
    }
    die "Invalid username: must be 3-30 alphanumeric characters\n";
}

# 好：驗證和 untaint 檔案路徑
sub untaint_filename($input) {
    if ($input =~ m{^([a-zA-Z0-9._-]+)$}) {
        return $1;
    }
    die "Invalid filename: contains unsafe characters\n";
}

# 壞：過度寬鬆的 untainting（違背目的）
sub bad_untaint($input) {
    $input =~ /^(.*)$/s;
    return $1;  # 接受任何內容 — 毫無意義
}
```

## 輸入驗證

### 允許列表優於封鎖列表

```perl
use v5.36;

# 好：允許列表 — 明確定義允許的內容
sub validate_sort_field($field) {
    my %allowed = map { $_ => 1 } qw(name email created_at updated_at);
    die "Invalid sort field: $field\n" unless $allowed{$field};
    return $field;
}

# 好：使用特定模式驗證
sub validate_email($email) {
    if ($email =~ /^([a-zA-Z0-9._%+-]+\@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})$/) {
        return $1;
    }
    die "Invalid email address\n";
}

sub validate_integer($input) {
    if ($input =~ /^(-?\d{1,10})$/) {
        return $1 + 0;  # 強制轉為數字
    }
    die "Invalid integer\n";
}

# 壞：封鎖列表 — 總是不完整
sub bad_validate($input) {
    die "Invalid" if $input =~ /[<>"';&|]/;  # 遺漏編碼攻擊
    return $input;
}
```

### 長度限制

```perl
use v5.36;

sub validate_comment($text) {
    die "Comment is required\n"        unless length($text) > 0;
    die "Comment exceeds 10000 chars\n" if length($text) > 10_000;
    return $text;
}
```

## 安全的正規表達式

### ReDoS 防護

巢狀量詞在重疊模式上會導致災難性回溯。

```perl
use v5.36;

# 壞：容易受到 ReDoS 攻擊（指數回溯）
my $bad_re = qr/^(a+)+$/;           # 巢狀量詞
my $bad_re2 = qr/^([a-zA-Z]+)*$/;   # 類別上的巢狀量詞
my $bad_re3 = qr/^(.*?,){10,}$/;    # 重複的貪婪/懶惰組合

# 好：不使用巢狀重寫
my $good_re = qr/^a+$/;             # 單一量詞
my $good_re2 = qr/^[a-zA-Z]+$/;     # 類別上的單一量詞

# 好：使用 possessive 量詞或 atomic group 防止回溯
my $safe_re = qr/^[a-zA-Z]++$/;             # Possessive（5.10+）
my $safe_re2 = qr/^(?>a+)$/;                # Atomic group

# 好：對不受信任的模式強制逾時
use POSIX qw(alarm);
sub safe_match($string, $pattern, $timeout = 2) {
    my $matched;
    eval {
        local $SIG{ALRM} = sub { die "Regex timeout\n" };
        alarm($timeout);
        $matched = $string =~ $pattern;
        alarm(0);
    };
    alarm(0);
    die $@ if $@;
    return $matched;
}
```

## 安全的檔案操作

### 三參數 Open

```perl
use v5.36;

# 好：三參數 open、詞法檔案句柄、檢查回傳
sub read_file($path) {
    open my $fh, '<:encoding(UTF-8)', $path
        or die "Cannot open '$path': $!\n";
    local $/;
    my $content = <$fh>;
    close $fh;
    return $content;
}

# 壞：帶使用者資料的兩參數 open（命令注入）
sub bad_read($path) {
    open my $fh, $path;        # 如果 $path = "|rm -rf /"，則執行命令！
    open my $fh, "< $path";   # Shell metacharacter 注入
}
```

### TOCTOU 防護和路徑遍歷

```perl
use v5.36;
use Fcntl qw(:DEFAULT :flock);
use File::Spec;
use Cwd qw(realpath);

# 原子檔案建立
sub create_file_safe($path) {
    sysopen(my $fh, $path, O_WRONLY | O_CREAT | O_EXCL, 0600)
        or die "Cannot create '$path': $!\n";
    return $fh;
}

# 驗證路徑保持在允許的目錄內
sub safe_path($base_dir, $user_path) {
    my $real = realpath(File::Spec->catfile($base_dir, $user_path))
        // die "Path does not exist\n";
    my $base_real = realpath($base_dir)
        // die "Base dir does not exist\n";
    die "Path traversal blocked\n" unless $real =~ /^\Q$base_real\E(?:\/|\z)/;
    return $real;
}
```

使用 `File::Temp` 建立臨時檔案（`tempfile(UNLINK => 1)`）和 `flock(LOCK_EX)` 防止競態條件。

## 安全的程序執行

### 列表形式的 system 和 exec

```perl
use v5.36;

# 好：列表形式 — 無 shell 插值
sub run_command(@cmd) {
    system(@cmd) == 0
        or die "Command failed: @cmd\n";
}

run_command('grep', '-r', $user_pattern, '/var/log/app/');

# 好：使用 IPC::Run3 安全捕獲輸出
use IPC::Run3;
sub capture_output(@cmd) {
    my ($stdout, $stderr);
    run3(\@cmd, \undef, \$stdout, \$stderr);
    if ($?) {
        die "Command failed (exit $?): $stderr\n";
    }
    return $stdout;
}

# 壞：字串形式 — shell 注入！
sub bad_search($pattern) {
    system("grep -r '$pattern' /var/log/app/");  # 如果 $pattern = "'; rm -rf / #"
}

# 壞：帶插值的反引號
my $output = `ls $user_dir`;   # Shell 注入風險
```

也可以使用 `Capture::Tiny` 安全地捕獲外部命令的 stdout/stderr。

## SQL Injection 防護

### DBI Placeholder

```perl
use v5.36;
use DBI;

my $dbh = DBI->connect($dsn, $user, $pass, {
    RaiseError => 1,
    PrintError => 0,
    AutoCommit => 1,
});

# 好：參數化查詢 — 始終使用 placeholder
sub find_user($dbh, $email) {
    my $sth = $dbh->prepare('SELECT * FROM users WHERE email = ?');
    $sth->execute($email);
    return $sth->fetchrow_hashref;
}

sub search_users($dbh, $name, $status) {
    my $sth = $dbh->prepare(
        'SELECT * FROM users WHERE name LIKE ? AND status = ? ORDER BY name'
    );
    $sth->execute("%$name%", $status);
    return $sth->fetchall_arrayref({});
}

# 壞：SQL 中的字串插值（SQLi 漏洞！）
sub bad_find($dbh, $email) {
    my $sth = $dbh->prepare("SELECT * FROM users WHERE email = '$email'");
    # 如果 $email = "' OR 1=1 --"，則回傳所有使用者
    $sth->execute;
    return $sth->fetchrow_hashref;
}
```

### 動態欄位允許列表

```perl
use v5.36;

# 好：針對允許列表驗證欄位名稱
sub order_by($dbh, $column, $direction) {
    my %allowed_cols = map { $_ => 1 } qw(name email created_at);
    my %allowed_dirs = map { $_ => 1 } qw(ASC DESC);

    die "Invalid column: $column\n"    unless $allowed_cols{$column};
    die "Invalid direction: $direction\n" unless $allowed_dirs{uc $direction};

    my $sth = $dbh->prepare("SELECT * FROM users ORDER BY $column $direction");
    $sth->execute;
    return $sth->fetchall_arrayref({});
}

# 壞：直接插值使用者選擇的欄位
sub bad_order($dbh, $column) {
    $dbh->prepare("SELECT * FROM users ORDER BY $column");  # SQLi！
}
```

### DBIx::Class（ORM 安全性）

```perl
use v5.36;

# DBIx::Class 產生安全的參數化查詢
my @users = $schema->resultset('User')->search({
    status => 'active',
    email  => { -like => '%@example.com' },
}, {
    order_by => { -asc => 'name' },
    rows     => 50,
});
```

## Web 安全性

### XSS 防護

```perl
use v5.36;
use HTML::Entities qw(encode_entities);
use URI::Escape qw(uri_escape_utf8);

# 好：對 HTML context 編碼輸出
sub safe_html($user_input) {
    return encode_entities($user_input);
}

# 好：對 URL context 編碼
sub safe_url_param($value) {
    return uri_escape_utf8($value);
}

# 好：對 JSON context 編碼
use JSON::MaybeXS qw(encode_json);
sub safe_json($data) {
    return encode_json($data);  # 處理轉義
}

# Template 自動轉義（Mojolicious）
# <%= $user_input %>   — 自動轉義（安全）
# <%== $raw_html %>    — 原始輸出（危險，只用於受信任內容）

# Template 自動轉義（Template Toolkit）
# [% user_input | html %]  — 明確 HTML 編碼

# 壞：HTML 中的原始輸出
sub bad_html($input) {
    print "<div>$input</div>";  # 如果 $input 包含 <script> 則為 XSS
}
```

### CSRF 防護

```perl
use v5.36;
use Crypt::URandom qw(urandom);
use MIME::Base64 qw(encode_base64url);

sub generate_csrf_token() {
    return encode_base64url(urandom(32));
}
```

驗證 token 時使用常數時間比較。大多數 web 框架（Mojolicious、Dancer2、Catalyst）提供內建 CSRF 防護 — 偏好使用那些而非手工實作。

### Session 和 Header 安全性

```perl
use v5.36;

# Mojolicious session + headers
$app->secrets(['long-random-secret-rotated-regularly']);
$app->sessions->secure(1);          # 僅 HTTPS
$app->sessions->samesite('Lax');

$app->hook(after_dispatch => sub ($c) {
    $c->res->headers->header('X-Content-Type-Options' => 'nosniff');
    $c->res->headers->header('X-Frame-Options'        => 'DENY');
    $c->res->headers->header('Content-Security-Policy' => "default-src 'self'");
    $c->res->headers->header('Strict-Transport-Security' => 'max-age=31536000; includeSubDomains');
});
```

## 輸出編碼

始終對輸出進行 context 編碼：HTML context 使用 `HTML::Entities::encode_entities()`，URL 使用 `URI::Escape::uri_escape_utf8()`，JSON 使用 `JSON::MaybeXS::encode_json()`。

## CPAN 模組安全性

- **固定版本**在 cpanfile 中：`requires 'DBI', '== 1.643';`
- **偏好維護的模組**：在 MetaCPAN 上查看最近的發布
- **最小化依賴**：每個依賴都是攻擊面

## 安全工具

### perlcritic 安全策略

```ini
# .perlcriticrc — 以安全為重點的設定
severity = 3
theme = security + core

# 要求三參數 open
[InputOutput::RequireThreeArgOpen]
severity = 5

# 要求檢查系統呼叫
[InputOutput::RequireCheckedSyscalls]
functions = :builtins
severity = 4

# 禁止 string eval
[BuiltinFunctions::ProhibitStringyEval]
severity = 5

# 禁止反引號運算子
[InputOutput::ProhibitBacktickOperators]
severity = 4

# 要求 CGI 中的 taint 檢查
[Modules::RequireTaintChecking]
severity = 5

# 禁止兩參數 open
[InputOutput::ProhibitTwoArgOpen]
severity = 5

# 禁止裸詞檔案句柄
[InputOutput::ProhibitBarewordFileHandles]
severity = 5
```

### 執行 perlcritic

```bash
# 檢查一個檔案
perlcritic --severity 3 --theme security lib/MyApp/Handler.pm

# 檢查整個專案
perlcritic --severity 3 --theme security lib/

# CI 整合
perlcritic --severity 4 --theme security --quiet lib/ || exit 1
```

## 快速安全檢查清單

| 檢查 | 驗證內容 |
|---|---|
| Taint 模式 | CGI/web 腳本上的 `-T` 旗標 |
| 輸入驗證 | 允許列表模式、長度限制 |
| 檔案操作 | 三參數 open、路徑遍歷檢查 |
| 程序執行 | 列表形式 system、無 shell 插值 |
| SQL 查詢 | DBI placeholder，絕不插值 |
| HTML 輸出 | `encode_entities()`、template 自動轉義 |
| CSRF token | 產生、在狀態更改請求中驗證 |
| Session 設定 | Secure、HttpOnly、SameSite cookie |
| HTTP header | CSP、X-Frame-Options、HSTS |
| 依賴 | 固定版本、已審計的模組 |
| Regex 安全性 | 無巢狀量詞、固定模式 |
| 錯誤訊息 | 不向使用者洩漏堆疊追蹤或路徑 |

## 反模式

```perl
# 1. 帶使用者資料的兩參數 open（命令注入）
open my $fh, $user_input;               # 關鍵漏洞

# 2. 字串形式 system（shell 注入）
system("convert $user_file output.png"); # 關鍵漏洞

# 3. SQL 字串插值
$dbh->do("DELETE FROM users WHERE id = $id");  # SQLi

# 4. 帶使用者輸入的 eval（程式碼注入）
eval $user_code;                         # 遠端程式碼執行

# 5. 不 sanitizing 就信任 $ENV
my $path = $ENV{UPLOAD_DIR};             # 可能被操控
system("ls $path");                      # 雙重漏洞

# 6. 不驗證就停用 taint
($input) = $input =~ /(.*)/s;           # 懶惰 untaint — 違背目的

# 7. HTML 中的原始使用者資料
print "<div>Welcome, $username!</div>";  # XSS

# 8. 未驗證的重新導向
print $cgi->redirect($user_url);         # 開放重新導向
```

**記住**：Perl 的靈活性很強大但需要紀律。對面向 web 的程式碼使用 taint 模式，使用允許列表驗證所有輸入，對每個查詢使用 DBI placeholder，並對所有輸出進行 context 編碼。縱深防禦 — 永遠不要依賴單一層。
