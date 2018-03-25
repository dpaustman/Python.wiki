Welcome to the Python wiki!
ALTER TABLE `config_param`
ADD COLUMN `cotain_gray`  bit(1) NULL AFTER `release_status`;

ALTER TABLE `operat_history`
ADD COLUMN `release_level`  varchar(16) NULL AFTER `operator`;

CREATE TABLE `version_type` (
`id`  bigint(11) NOT NULL ,
`gmt_create`  datetime NOT NULL ,
`gmt_modified`  datetime NOT NULL ,
`scene_id`  bigint(11) NOT NULL ,
`cotain_gray`  bit(1) NOT NULL ,
PRIMARY KEY (`id`)
)
;

ALTER TABLE `config_history`
ADD COLUMN `release_level`  varchar(26) NULL AFTER `operator`;

ALTER TABLE `config_param`
ADD COLUMN `origin`  varchar(16) NULL AFTER `remark`;