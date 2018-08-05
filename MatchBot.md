# Database Usage

|| Command / method                   || Table         || Currently set to database ||
|| !challenge                         || tblTeam       || local ||
|| MatchGame.getTeamID()              || tblTeam       || local ||
|| MatchGame.createGameRecord()       || tblMatch      || local ||
|| MatchGame.storeGameResult()        || tblMatch      || local ||
|| MatchLogger.createLogRecord()      || tblMatchLog   || local ||
|| MatchPlayer.storePlayerResult()    || tblMatchRoundUser[[BR]]tblMatchRoundUserShip || local ||
|| MatchRound.storeRoundResult()      || tblMatchRound || local ||
|| MatchTeam.populateCaptainList()    || tblUser[[BR]]tblTeamUser[[BR]]tblUserRank || local ||
|| MatchTeam.checkPlayerIPMID()       || tblAliasSuppression[[BR]]tblUser[[BR]]tblTWDPlayerMID || local ||