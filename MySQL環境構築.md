# テーブル作成
## Todoテーブル
```
CREATE TABLE `todos` (
  `id` int NOT NULL,
  `title` varchar(50) NOT NULL COMMENT 'タイトル',
  `memo` tinytext CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL COMMENT 'メモ',
  `is_done` tinyint(1) NOT NULL DEFAULT '0' COMMENT '完了時のチェックフラグ',
  `device_id` varchar(50) NOT NULL COMMENT '端末ID',
  `created_at` varchar(50) NOT NULL COMMENT '作成日',
  `updated_at` varchar(50) DEFAULT NULL COMMENT '作成日'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='やることリストテーブル';

ALTER TABLE `todos`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `todos`
  MODIFY `id` int NOT NULL AUTO_INCREMENT;
COMMIT;
```
## deviceテーブル
```
CREATE TABLE `devices` (
  `id` int NOT NULL,
  `device_id` varchar(50) NOT NULL COMMENT '端末ID',
  `device_name` varchar(50) NOT NULL COMMENT '端末名',
  `created_at` varchar(50) NOT NULL COMMENT '作成日'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='端末IDテーブル';

ALTER TABLE `devices`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `devices`
  MODIFY `id` int NOT NULL AUTO_INCREMENT;
COMMIT;
```