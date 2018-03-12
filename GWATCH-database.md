### Table 'genes':
CREATE TABLE IF NOT EXISTS `genes` (
  `build` int(8) NOT NULL,
  `chr` int(8) NOT NULL,
  `posstart` int(11) NOT NULL,
  `posend` int(11) NOT NULL,
  `strand` int(11) NOT NULL,
  `gene` varchar(255) CHARACTER SET latin1 NOT NULL,
  KEY `chr` (`chr`,`posstart`,`posend`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;