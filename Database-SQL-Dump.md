```sql
SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

CREATE DATABASE IF NOT EXISTS `search_engine` DEFAULT CHARACTER SET latin1 COLLATE latin1_swedish_ci;
USE `search_engine`;

CREATE TABLE `domains` (
  `domain_id` bigint(20) UNSIGNED NOT NULL,
  `is_https` tinyint(1) DEFAULT '0',
  `domain_name` varchar(100) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `keyword_ranking` (
  `ranking_id` bigint(20) UNSIGNED NOT NULL,
  `keyword_id` bigint(20) UNSIGNED NOT NULL,
  `path_id` bigint(20) UNSIGNED NOT NULL,
  `rank` double UNSIGNED NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `keywords` (
  `keyword_id` bigint(20) UNSIGNED NOT NULL,
  `keyword` varchar(35) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `page_cache` (
  `cache_id` bigint(20) UNSIGNED NOT NULL,
  `path_id` bigint(20) UNSIGNED NOT NULL,
  `page_data` longblob NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `page_details` (
  `title_id` bigint(20) NOT NULL,
  `path_id` bigint(20) NOT NULL,
  `title` varchar(150) NOT NULL,
  `description` varchar(160) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `paths` (
  `path_id` bigint(20) UNSIGNED NOT NULL,
  `domain_id` bigint(20) UNSIGNED NOT NULL,
  `path` varchar(250) DEFAULT NULL,
  `last_update_time` datetime DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


ALTER TABLE `domains`
  ADD PRIMARY KEY (`domain_id`),
  ADD KEY `domain_name` (`domain_name`);

ALTER TABLE `keyword_ranking`
  ADD PRIMARY KEY (`ranking_id`);

ALTER TABLE `keywords`
  ADD PRIMARY KEY (`keyword_id`),
  ADD UNIQUE KEY `keyword_UNIQUE` (`keyword`),
  ADD KEY `keyword` (`keyword`);

ALTER TABLE `page_cache`
  ADD PRIMARY KEY (`cache_id`),
  ADD KEY `page_cache_ibfk_1` (`path_id`);

ALTER TABLE `page_details`
  ADD PRIMARY KEY (`title_id`),
  ADD UNIQUE KEY `title_id_UNIQUE` (`title_id`),
  ADD UNIQUE KEY `path_id_UNIQUE` (`path_id`);

ALTER TABLE `paths`
  ADD PRIMARY KEY (`path_id`),
  ADD KEY `path` (`path`),
  ADD KEY `domain_id` (`domain_id`);


ALTER TABLE `domains`
  MODIFY `domain_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
ALTER TABLE `keyword_ranking`
  MODIFY `ranking_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
ALTER TABLE `keywords`
  MODIFY `keyword_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
ALTER TABLE `page_cache`
  MODIFY `cache_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
ALTER TABLE `page_details`
  MODIFY `title_id` bigint(20) NOT NULL AUTO_INCREMENT;
ALTER TABLE `paths`
  MODIFY `path_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;

ALTER TABLE `paths`
  ADD CONSTRAINT `paths_ibfk_1` FOREIGN KEY (`domain_id`) REFERENCES `domains` (`domain_id`);

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```