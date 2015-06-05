# Welcome to the ACGCard-for-Unity3D wiki!

# 关于数据库
数据库格式


/*
Navicat MySQL Data Transfer

Source Server         : 本机
Source Server Version : 50621
Source Host           : localhost:3306
Source Database       : acgcard

Target Server Type    : MYSQL
Target Server Version : 50621
File Encoding         : 65001

Date: 2015-06-05 18:32:19
*/

SET FOREIGN_KEY_CHECKS=0;

-- ----------------------------
-- Table structure for account
-- ----------------------------
DROP TABLE IF EXISTS `account`;
CREATE TABLE `account` (
  `Uid` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `Account` varchar(255) NOT NULL,
  `Password` varchar(255) NOT NULL,
  `MacAddress` varchar(255) DEFAULT NULL,
  `EmailAddress` varchar(255) DEFAULT NULL,
  `LastLogin` bigint(20) DEFAULT NULL,
  `UUID` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`Uid`)
) ENGINE=InnoDB AUTO_INCREMENT=1002 DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for card
-- ----------------------------
DROP TABLE IF EXISTS `card`;
CREATE TABLE `card` (
  `CardId` smallint(5) unsigned NOT NULL AUTO_INCREMENT,
  `CardName` varchar(255) NOT NULL,
  `CardRarity` tinyint(4) NOT NULL DEFAULT '1' COMMENT '稀有度',
  `BaseHealth` int(11) NOT NULL,
  `GrowHealth` int(11) NOT NULL,
  `BaseEnergy` int(11) NOT NULL,
  `GrowEnergy` int(11) NOT NULL,
  `BaseAttack` int(11) NOT NULL,
  `GrowAttack` int(11) NOT NULL,
  `BaseSpeed` int(11) NOT NULL,
  `GrowSpeed` int(11) NOT NULL,
  PRIMARY KEY (`CardId`)
) ENGINE=InnoDB AUTO_INCREMENT=73 DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for cardinventory
-- ----------------------------
DROP TABLE IF EXISTS `cardinventory`;
CREATE TABLE `cardinventory` (
  `Id` int(11) NOT NULL AUTO_INCREMENT,
  `CardId` smallint(6) NOT NULL,
  `CardOwnerId` int(11) NOT NULL,
  `CardLevel` int(11) NOT NULL DEFAULT '1',
  `CardOwnSkill` varchar(255) NOT NULL DEFAULT '[]',
  `SpecialHealth` int(11) NOT NULL,
  `SpecialEnergy` int(11) NOT NULL,
  `SpecialAttack` int(11) NOT NULL,
  `SpecialSpeed` int(11) NOT NULL,
  PRIMARY KEY (`Id`)
) ENGINE=InnoDB AUTO_INCREMENT=11 DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for playerinfo
-- ----------------------------
DROP TABLE IF EXISTS `playerinfo`;
CREATE TABLE `playerinfo` (
  `Uid` int(11) NOT NULL,
  `PlayerName` varchar(11) DEFAULT NULL,
  `Level` int(11) DEFAULT NULL,
  `Coin` int(11) DEFAULT NULL,
  `Gem` int(11) DEFAULT NULL,
  `VipExpire` date DEFAULT NULL,
  PRIMARY KEY (`Uid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for task
-- ----------------------------
DROP TABLE IF EXISTS `task`;
CREATE TABLE `task` (
  `TaskID` int(11) NOT NULL,
  `TaskName` int(11) DEFAULT NULL,
  `TaskDes` longtext,
  `TaskExpire` date DEFAULT NULL,
  PRIMARY KEY (`TaskID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;