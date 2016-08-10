```sql
--
-- Database: `search_engine`
--
CREATE DATABASE IF NOT EXISTS `search_engine` DEFAULT CHARACTER SET latin1 COLLATE latin1_swedish_ci;
USE `search_engine`;

DELIMITER $$
--
-- Procedures
--
CREATE DEFINER=`root`@`localhost` PROCEDURE `ADD_PAGE_CACHE` (IN `_PATH_ID` BIGINT UNSIGNED, IN `_PAGE_DATA` LONGBLOB)  BEGIN
	START TRANSACTION;
		DELETE FROM page_cache
        WHERE path_id = _PATH_ID;
        
        INSERT INTO page_cache(
			path_id,
            page_data
        ) VALUES (
			_PATH_ID,
            COMPRESS(_PAGE_DATA)
        );
    COMMIT;
END$$

CREATE DEFINER=`root`@`localhost` PROCEDURE `ADD_URL` (IN `_IS_HTTPS` TINYINT, IN `_DOMAIN_NAME` VARCHAR(100), IN `_PATH` VARCHAR(250))  BEGIN
	SET @R_IS_HTTPS := NULL;
	SET @DOMAIN_ID := NULL;
	SET @PATH_ID := NULL;

	SELECT is_https, domain_id
	INTO @R_IS_HTTPS, @DOMAIN_ID
	FROM domains
	WHERE domain_name = _DOMAIN_NAME
	LIMIT 1;
	
	IF(@DOMAIN_ID IS NULL OR @DOMAIN_ID <= 0)
		THEN BEGIN
			INSERT INTO domains(
				is_https,
				domain_name
			) VALUES(
				(SELECT _IS_HTTPS),
				(SELECT _DOMAIN_NAME)
			);
			SET @DOMAIN_ID := LAST_INSERT_ID();
		END;
	ELSE
		BEGIN
			IF(_IS_HTTPS != @R_IS_HTTPS AND _IS_HTTPS = 1)
				THEN BEGIN
					UPDATE domains
					SET is_https = 1
					WHERE domain_id = @DOMAIN_ID;
				END;
			END IF;
		END;
	END IF;
	
	SET @PATH_ID := (
		SELECT path_id
		FROM paths
		WHERE domain_id = @DOMAIN_ID
		AND path = _PATH
		LIMIT 1
	);
	
	IF(@PATH_ID IS NULL OR @PATH_ID <= 0)
		THEN BEGIN
			INSERT INTO paths(
				domain_id,
				path
			) VALUES(
				@DOMAIN_ID,
				_PATH
			);
		END;
	END IF;
END$$

CREATE DEFINER=`root`@`localhost` PROCEDURE `GET_CACHED_PAGE` (OUT `_PATH_ID` BIGINT UNSIGNED, OUT `_DATA` LONGBLOB)  BEGIN
	START TRANSACTION;
		SELECT path_id,
			   UNCOMPRESS(page_data)
		INTO   _PATH_ID,
			   _DATA
		FROM page_cache
        LIMIT 1
        FOR UPDATE;
        IF(_PATH_ID IS NOT NULL)
			THEN BEGIN
				DELETE FROM page_cache
                WHERE path_id = _PATH_ID;
                DELETE FROM keyword_ranking
                WHERE path_id = _PATH_ID;
            END;
		END IF;
    COMMIT;
END$$

CREATE DEFINER=`root`@`localhost` PROCEDURE `GET_URL_TO_CRAWL` (OUT `_IS_HTTPS` TINYINT, OUT `_DOMAIN_NAME` VARCHAR(100), OUT `_PATH_ID` BIGINT, OUT `_PATH` VARCHAR(250))  BEGIN
	START TRANSACTION;
    
	SELECT
		domains.is_https,
        domains.domain_name,
        paths.path_id,
        paths.path
        INTO _IS_HTTPS,
			 _DOMAIN_NAME,
             _PATH_ID,
             _PATH
    FROM paths
    JOIN domains ON paths.domain_id = domains.domain_id
    WHERE paths.last_update_time < NOW() - INTERVAL 1 WEEK OR paths.last_update_time IS NULL
    LIMIT 1
    LOCK IN SHARE MODE;
        
    IF(_PATH_ID IS NOT NULL)
		THEN BEGIN
			UPDATE paths
			SET last_update_time = NOW()
			WHERE path_id = _PATH_ID;
        END;
	END IF;
    
    COMMIT;
END$$

DELIMITER ;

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
  `last_update_time` datetime DEFAULT '0000-00-00 00:00:00'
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
  ADD UNIQUE KEY `domain_name_UNIQUE` (`domain_name`),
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
  ADD UNIQUE KEY `paths_unique_check` (`path`,`domain_id`),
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
  ADD CONSTRAINT `paths_ibfk_1` FOREIGN KEY (`domain_id`) REFERENCES `domains` (`domain_id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `vulnerability_testing_history`
--
ALTER TABLE `vulnerability_testing_history`
  ADD CONSTRAINT `vulnerability_testing_history_ibfk_1` FOREIGN KEY (`domain_id`) REFERENCES `domains` (`domain_id`) ON DELETE CASCADE ON UPDATE CASCADE;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```