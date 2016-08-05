```sql
-- phpMyAdmin SQL Dump
-- version 4.5.1
-- http://www.phpmyadmin.net
--
-- Host: 127.0.0.1
-- Generation Time: Aug 05, 2016 at 11:43 PM
-- Server version: 10.1.13-MariaDB
-- PHP Version: 7.0.8

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `search_engine`
--
CREATE DATABASE IF NOT EXISTS `search_engine` DEFAULT CHARACTER SET latin1 COLLATE latin1_swedish_ci;
USE `search_engine`;

-- --------------------------------------------------------

--
-- Table structure for table `domains`
--

CREATE TABLE `domains` (
  `domain_id` bigint(20) UNSIGNED NOT NULL,
  `is_https` tinyint(1) DEFAULT '0',
  `domain_name` varchar(100) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `domain_vulnerabilities`
--

CREATE TABLE `domain_vulnerabilities` (
  `dv_id` bigint(20) UNSIGNED NOT NULL,
  `exploit_id` smallint(5) UNSIGNED NOT NULL,
  `domain_id` bigint(20) UNSIGNED NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `exploits`
--

CREATE TABLE `exploits` (
  `exploit_id` smallint(6) UNSIGNED NOT NULL,
  `name` varchar(50) NOT NULL,
  `human_readable_name` varchar(50) NOT NULL,
  `version` varchar(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `keywords`
--

CREATE TABLE `keywords` (
  `keyword_id` bigint(20) UNSIGNED NOT NULL,
  `keyword` varchar(35) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `keyword_ranking`
--

CREATE TABLE `keyword_ranking` (
  `ranking_id` bigint(20) UNSIGNED NOT NULL,
  `keyword_id` bigint(20) UNSIGNED NOT NULL,
  `path_id` bigint(20) UNSIGNED NOT NULL,
  `rank` double UNSIGNED NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `page_cache`
--

CREATE TABLE `page_cache` (
  `cache_id` bigint(20) UNSIGNED NOT NULL,
  `path_id` bigint(20) UNSIGNED NOT NULL,
  `page_data` longblob NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `page_details`
--

CREATE TABLE `page_details` (
  `title_id` bigint(20) UNSIGNED NOT NULL,
  `path_id` bigint(20) UNSIGNED NOT NULL,
  `title` varchar(150) NOT NULL,
  `description` varchar(160) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `paths`
--

CREATE TABLE `paths` (
  `path_id` bigint(20) UNSIGNED NOT NULL,
  `domain_id` bigint(20) UNSIGNED NOT NULL,
  `path` varchar(250) DEFAULT NULL,
  `last_update_time` datetime DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `vulnerability_testing_history`
--

CREATE TABLE `vulnerability_testing_history` (
  `vth_id` bigint(20) UNSIGNED NOT NULL,
  `domain_id` bigint(20) UNSIGNED NOT NULL,
  `tested_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `domains`
--
ALTER TABLE `domains`
  ADD PRIMARY KEY (`domain_id`),
  ADD KEY `domain_name` (`domain_name`);

--
-- Indexes for table `domain_vulnerabilities`
--
ALTER TABLE `domain_vulnerabilities`
  ADD PRIMARY KEY (`dv_id`),
  ADD KEY `exploit_id` (`exploit_id`),
  ADD KEY `domain_id` (`domain_id`);

--
-- Indexes for table `exploits`
--
ALTER TABLE `exploits`
  ADD PRIMARY KEY (`exploit_id`);

--
-- Indexes for table `keywords`
--
ALTER TABLE `keywords`
  ADD PRIMARY KEY (`keyword_id`),
  ADD UNIQUE KEY `keyword_UNIQUE` (`keyword`),
  ADD KEY `keyword` (`keyword`);

--
-- Indexes for table `keyword_ranking`
--
ALTER TABLE `keyword_ranking`
  ADD PRIMARY KEY (`ranking_id`),
  ADD KEY `keyword_id` (`keyword_id`),
  ADD KEY `path_id` (`path_id`);

--
-- Indexes for table `page_cache`
--
ALTER TABLE `page_cache`
  ADD PRIMARY KEY (`cache_id`),
  ADD KEY `page_cache_ibfk_1` (`path_id`);

--
-- Indexes for table `page_details`
--
ALTER TABLE `page_details`
  ADD PRIMARY KEY (`title_id`),
  ADD UNIQUE KEY `title_id_UNIQUE` (`title_id`),
  ADD UNIQUE KEY `path_id_UNIQUE` (`path_id`);

--
-- Indexes for table `paths`
--
ALTER TABLE `paths`
  ADD PRIMARY KEY (`path_id`),
  ADD KEY `path` (`path`),
  ADD KEY `domain_id` (`domain_id`);

--
-- Indexes for table `vulnerability_testing_history`
--
ALTER TABLE `vulnerability_testing_history`
  ADD PRIMARY KEY (`vth_id`),
  ADD KEY `domain_id` (`domain_id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `domains`
--
ALTER TABLE `domains`
  MODIFY `domain_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `domain_vulnerabilities`
--
ALTER TABLE `domain_vulnerabilities`
  MODIFY `dv_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `exploits`
--
ALTER TABLE `exploits`
  MODIFY `exploit_id` smallint(6) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `keywords`
--
ALTER TABLE `keywords`
  MODIFY `keyword_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `keyword_ranking`
--
ALTER TABLE `keyword_ranking`
  MODIFY `ranking_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `page_cache`
--
ALTER TABLE `page_cache`
  MODIFY `cache_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `page_details`
--
ALTER TABLE `page_details`
  MODIFY `title_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `paths`
--
ALTER TABLE `paths`
  MODIFY `path_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT for table `vulnerability_testing_history`
--
ALTER TABLE `vulnerability_testing_history`
  MODIFY `vth_id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- Constraints for dumped tables
--

--
-- Constraints for table `domain_vulnerabilities`
--
ALTER TABLE `domain_vulnerabilities`
  ADD CONSTRAINT `domain_vulnerabilities_ibfk_1` FOREIGN KEY (`exploit_id`) REFERENCES `exploits` (`exploit_id`) ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT `domain_vulnerabilities_ibfk_2` FOREIGN KEY (`domain_id`) REFERENCES `domains` (`domain_id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `keyword_ranking`
--
ALTER TABLE `keyword_ranking`
  ADD CONSTRAINT `keyword_ranking_ibfk_1` FOREIGN KEY (`path_id`) REFERENCES `paths` (`path_id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `page_cache`
--
ALTER TABLE `page_cache`
  ADD CONSTRAINT `page_cache_ibfk_1` FOREIGN KEY (`path_id`) REFERENCES `paths` (`path_id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `page_details`
--
ALTER TABLE `page_details`
  ADD CONSTRAINT `page_details_ibfk_1` FOREIGN KEY (`path_id`) REFERENCES `paths` (`path_id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `paths`
--
ALTER TABLE `paths`
  ADD CONSTRAINT `paths_ibfk_1` FOREIGN KEY (`domain_id`) REFERENCES `domains` (`domain_id`);

--
-- Constraints for table `vulnerability_testing_history`
--
ALTER TABLE `vulnerability_testing_history`
  ADD CONSTRAINT `vulnerability_testing_history_ibfk_1` FOREIGN KEY (`domain_id`) REFERENCES `domains` (`domain_id`) ON DELETE CASCADE ON UPDATE CASCADE;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```