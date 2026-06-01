# SQL 実践問題

> [データベース詳解](データベース詳解) で理論を学んだあとに取り組んでください。データ系採用の選考テストで頻出するクエリパターンを実践形式でまとめています。

---

## 準備：練習用テーブル

以下のテーブルを前提に解説します。

```sql
-- 社員テーブル
CREATE TABLE employees (
  id         INT PRIMARY KEY,
  name       VARCHAR(50),
  dept       VARCHAR(50),
  salary     INT,
  hired_on   DATE
);

-- 売上テーブル
CREATE TABLE sales (
  id          INT PRIMARY KEY,
  employee_id INT,
  amount      INT,
  sold_at     DATE
);
```

---

## 集計・GROUP BY・HAVING

**問題：** 部署ごとの平均給与を求め、平均給与が 400,000 円以上の部署だけを表示してください。

```sql
SELECT
  dept,
  AVG(salary) AS avg_salary
FROM employees
GROUP BY dept
HAVING AVG(salary) >= 400000
ORDER BY avg_salary DESC;
```

**ポイント：** `WHERE` は集計前のフィルタ、`HAVING` は集計後のフィルタです。

---

## サブクエリ

**問題：** 全社員の平均給与より高い給与をもらっている社員を一覧してください。

```sql
SELECT name, salary
FROM employees
WHERE salary > (
  SELECT AVG(salary) FROM employees
);
```

**相関サブクエリ**（外側のクエリを参照するサブクエリ）：

```sql
-- 各社員について、同じ部署内で自分が最高給与かを判定
SELECT name, dept, salary
FROM employees e
WHERE salary = (
  SELECT MAX(salary)
  FROM employees
  WHERE dept = e.dept   -- 外側の e を参照
);
```

---

## CTE（WITH 句）

複雑なクエリをステップごとに分割して読みやすくします。

**問題：** 月別売上合計を求め、前月との差も表示してください。

```sql
WITH monthly_sales AS (
  SELECT
    DATE_FORMAT(sold_at, '%Y-%m') AS month,
    SUM(amount)                   AS total
  FROM sales
  GROUP BY month
)
SELECT
  month,
  total,
  total - LAG(total) OVER (ORDER BY month) AS diff_from_prev
FROM monthly_sales
ORDER BY month;
```

**メリット：** 同じ中間結果を複数回参照できます。サブクエリのネストより読みやすくなります。

---

## 再帰 CTE（WITH RECURSIVE）

通常の CTE は 1 回だけ実行しますが、`WITH RECURSIVE` を使うと結果を繰り返し自分自身に当てはめることができます。**木構造（階層データ）の全祖先・全子孫を取得**するときによく使います。

```sql
-- employees テーブルに manager_id カラムがある想定
-- 「社員 ID=5 の全上司（祖先）を辿る」クエリ
WITH RECURSIVE ancestors AS (
  -- ① 起点：対象の社員を選ぶ（非再帰部分）
  SELECT id, name, manager_id
  FROM employees
  WHERE id = 5

  UNION ALL

  -- ② 繰り返し：直前の結果の manager_id を使って 1 つ上を取得（再帰部分）
  SELECT e.id, e.name, e.manager_id
  FROM employees e
  INNER JOIN ancestors a ON e.id = a.manager_id
)
SELECT * FROM ancestors;
```

**実行イメージ：**

```
ステップ 1：id=5 の行を取得
ステップ 2：id=5 の manager_id を使って、その上司の行を取得
ステップ 3：その上司の manager_id を使って、さらに上の行を取得
  ... manager_id が NULL になるまで繰り返す
```

> 無限ループを防ぐため、PostgreSQL は `CYCLE` 句、MySQL 8.0 は最大再帰回数（デフォルト 1000）で自動停止します。

---

## ウィンドウ関数

集計しながらも行を保持できる強力な機能です。`GROUP BY` と違い、元の行が消えません。

### RANK / DENSE_RANK / ROW_NUMBER

**問題：** 各社員の給与順位を部署内でつけてください。

```sql
SELECT
  name,
  dept,
  salary,
  RANK()       OVER (PARTITION BY dept ORDER BY salary DESC) AS rank,
  DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS dense_rank,
  ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS row_num
FROM employees;
```

| 関数 | 同順位が複数いる場合 |
|------|------------------|
| RANK | 1, 1, 3（2 を飛ばします） |
| DENSE_RANK | 1, 1, 2（飛ばしません） |
| ROW_NUMBER | 1, 2, 3（必ず連番） |

### LAG / LEAD（前後の行を参照）

```sql
SELECT
  employee_id,
  sold_at,
  amount,
  LAG(amount)  OVER (PARTITION BY employee_id ORDER BY sold_at) AS prev_amount,
  LEAD(amount) OVER (PARTITION BY employee_id ORDER BY sold_at) AS next_amount
FROM sales;
```

### SUM / AVG の累積

```sql
-- 月次売上の累積合計
SELECT
  month,
  total,
  SUM(total) OVER (ORDER BY month ROWS UNBOUNDED PRECEDING) AS cumulative
FROM monthly_sales;
```

---

## 自己結合

同じテーブルを 2 つの視点で使います。

**問題：** 上司（manager_id）の名前も一緒に表示してください。

```sql
-- employees テーブルに manager_id カラムがある想定
SELECT
  e.name        AS employee,
  m.name        AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

---

## NULL の扱い

`NULL` は「値がない」ことを表し、通常の比較演算子（`=`, `!=`）では判定できません。

```sql
-- NG：NULL は = で比較できません
WHERE manager_id = NULL

-- OK
WHERE manager_id IS NULL
WHERE manager_id IS NOT NULL

-- NULL を他の値に置き換えます
SELECT COALESCE(manager_id, 0) FROM employees;
```

---

## よく出る面接パターン集

| 問題パターン | 使うもの |
|------------|---------|
| N 番目に高い給与 | DENSE_RANK + HAVING / サブクエリ |
| 連続する X 日間 | LAG / LEAD + 日付差 |
| 各グループのトップ N | ROW_NUMBER + WHERE row_num <= N |
| 重複レコードの検出 | GROUP BY + HAVING COUNT(*) > 1 |
| 木構造の全祖先・全子孫 | WITH RECURSIVE（再帰 CTE） |
| 売上がある月・ない月を両方表示 | LEFT JOIN + COALESCE |

**練習サイト：**
- [SQLZoo](https://sqlzoo.net/) — 段階的な問題、無料
- [HackerRank SQL](https://www.hackerrank.com/domains/sql) — 就活によく使われるレベル
- [LeetCode Database](https://leetcode.com/problemset/database/) — FAANG 系企業の過去問多数

---

← [STEP 25 データベース詳解](データベース詳解) ｜ [ホーム](Home) ｜ [STEP 27 Web / API 設計](WebAPI設計) →
