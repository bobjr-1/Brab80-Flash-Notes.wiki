
<html>

<head>
<title>Board viewer</title>
<link href="https://sites.google.com/site/rdwikicentral/chess-material/style.css?attredirects=0&d=1" type="text/css" rel="stylesheet"></link>
<link href="https://sites.google.com/site/rdwikicentral/chess-material/pgn4web.css?attredirects=0&d=1" type="text/css" rel="stylesheet"></link>
<script src="https://sites.google.com/site/rdwikicentral/chess-material/pgn4web.js?attredirects=0&d=1" type="text/javascript"></script>
<script src="https://sites.google.com/site/rdwikicentral/chess-material/engine.js?attredirects=0&d=1" type="text/javascript"></script>

<script type="text/javascript">
   SetImagePath(""); // use "" path if images are in the same folder as this javascript file
// SetImageType("png");
   SetHighlightOption(false); // true or false
// SetGameSelectorOptions(" ...", false, false, 9, 0, 15, 15, 0, 10); // (head, num, chEvent, chSite, chRound, chWhite, chBlack, chResult, chDate);
   SetCommentsIntoMoveText(true);
   SetCommentsOnSeparateLines(false);
   SetAutoplayDelay(2500); // milliseconds
   SetAutostartAutoplay(false);
   SetAutoplayNextGame(false); // if set, move to the next game at the end of the current game during autoplay
   SetInitialGame(1); // number of game to be shown at load, from 1 (default); values (keep the quotes) of "first", "last", "random" are also accepted
   SetInitialHalfmove(0,false); // halfmove number to be shown at load, 0 (default) for start position; values (keep the quotes) of "start", "end", "random" and "comment" (go to first comment) are also accepted. Second parameter if true applies the setting to every selected game instead of startup only (default)
   SetShortcutKeysEnabled(true);
// SetLiveBroadcast(0, false, false); // set live broadcast; parameters are delay (refresh delay in minutes, 0 means no broadcast, default 0) alertFlag (if true, displays debug error messages, default false) demoFlag (if true starts broadcast demo mode, default false)
</script>
</head>

<body>

<h3>Partie Test : Système de Leningrad</h3>

<p>Dans la <strong>Nimzo-Indienne</strong></p> 

<!-- paste your PGN below and make sure you dont specify an external source with SetPgnUrl() -->
<form style="display: none;"><textarea style="display: none;" id="pgnText">[Event "World Chess Team Championship"]

[Event ""]
[Site ""]
[Date "2016.12.16"]
[Round ""]
[White "Wolpert"]
[Black "Shpikene"]
[Result "*"]
[ECO ""]
[Opening ""]
[Variation ""]

1. d4 Nf6 2. c4 e6 3. Nc3 Bb4 4. Bg5 h6 5. Bh4 c5 6. d5 g5 7. Bg3 Ne4 8. Qc2
Qf6 9. Rc1 *

</textarea></form>

<table border=0 cellspacing=0 cellpadding=0><tr><td valign=TOP align=CENTER>
<table border=0 cellspacing=0 cellpadding=0>
<tr valign=top align=LEFT>
<td colspan=3>
<div id="GameSelector"></div>
<div id="GameSearch"></div>
<div id="GameBoard"></div>
</td></tr>

<tr><td colspan=3><img src="/spacer.gif" width=8 height=8></td></tr>

<tr>
<td colspan=3><div id="GameButtons"></div></td>
</tr>

<tr><td colspan=3>

<table border=0 cellpadding=4 cellpading=0><tr>
<td><img src="/spacer.gif" width="32" height="1"></td>
<td>To move:</td><td><div id="GameSideToMove"></div></td>
<td><img src="/spacer.gif" width="16<table border=0 cellpadding=4 cellpading=0 " height="1"></td>
<td>Last move:</td><td align="LEFT"><div id="GameLastMove"></div></td>
</tr>
</table>

</td></tr>
</table>

<table border=0 cellpadding=8 cellpading=0 width=499><tr><td>
<div style="font-size: 100%; text-align: justify;" id="GameText"></div>
</td></tr></table>

</body>

</html>
