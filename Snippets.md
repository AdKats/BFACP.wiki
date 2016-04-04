Update chatlog table so that players with nulls for logPlayerID field can be updated.

```SQL
UPDATE `tbl_chatlog` AS a 
SET 
    a.`logPlayerID` = (SELECT 
            b.`PlayerID`
        FROM
            `tbl_server`
                INNER JOIN
            `tbl_games` ON `tbl_server`.`GameID` = `tbl_games`.`GameID`
                INNER JOIN
            `tbl_playerdata` AS b ON `tbl_games`.`GameID` = b.`GameID`
        WHERE
            b.`SoldierName` = a.logSoldierName
                AND `tbl_server`.`ServerID` = a.ServerID
        LIMIT 1)
WHERE
    a.logPlayerID IS NULL
        AND a.logSoldierName != 'Server'
```