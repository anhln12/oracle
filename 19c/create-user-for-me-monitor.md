Tạo user for me monitor 19C Oracle RAC
```
CONN / AS SYSDBA
ALTER SESSION SET "_ORACLE_SCRIPT"=true;

-- 1. Tạo user monitor (thay mật khẩu mạnh của bạn)
CREATE USER appmon IDENTIFIED BY "MatKhauManh#2026";

-- 2. Cấp quyền đăng nhập & đọc toàn bộ view giám sát (V$, GV$, DBA_*)
GRANT CREATE SESSION TO appmon;
GRANT SELECT_CATALOG_ROLE TO appmon;

-- 3. Cấp trực tiếp các view cụm RAC (khuyến nghị cho ManageEngine Applications Manager)
GRANT SELECT ON sys.gv_$database TO appmon;
GRANT SELECT ON sys.gv_$instance TO appmon;
GRANT SELECT ON sys.gv_$parameter TO appmon;
GRANT SELECT ON sys.gv_$osstat TO appmon;
GRANT SELECT ON sys.gv_$cluster_interconnects TO appmon;
ALTER USER appmon DEFAULT ROLE ALL;
GRANT SELECT ANY DICTIONARY TO appmon;

-- 4. (Tùy chọn) Tạo profile không hết hạn mật khẩu sau 180 ngày
CREATE PROFILE mon_profile LIMIT PASSWORD_LIFE_TIME UNLIMITED;
ALTER USER appmon PROFILE mon_profile;

-- 5. Trả tham số về mặc định
ALTER SESSION SET "_ORACLE_SCRIPT"=false;
```

Test trực tiếp bằng chính user appmon trong SQL*Plus / SQL Developer xem có đọc được tablespace không
```
SELECT tablespace_name, status FROM dba_tablespaces;
SELECT tablespace_name, ROUND(SUM(bytes)/1024/1024, 2) AS free_mb FROM dba_free_space GROUP BY tablespace_name;
```

