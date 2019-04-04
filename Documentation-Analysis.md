### /src/

DeploymentController.vb
* Has summary documentation for the overall functionality of the class.
* Sufficient summary documentation with additional remarks for: HandleDeploymentInput(), DoDeployClick(), DrawDeployment() and GetShipMouseIsOver(). 
* No functions without good documentation.

DiscoveryController.vb
* Has summary documentation for the overall functionality of the class.
* Sufficient summary documentation with additional remarks for: HandleDiscoveryInput(), DoAttack(), DrawDiscovery().
* No functions without good documentation.

EndingGameController.vb
* Has summary documentation for the overall functionality of the class.
* Sufficient summary documentation with additional remarks for: DrawEndOfGame(), HandleEndOfGameInput()
* No functions without good documentation.

GameController.vb
* Has summary documentation for the overall functionality of the class.
* Sufficient summary documentation with additional remarks for: CurrentState(), HumanPlayer(), ComputerPlayer(), AttackCompleted(), EndDeployment(), Attack(), AIAttack(), CheckAttackResult(), HandleUserInput(), DrawScreen(), AddNewState(), SwitchState(), EndCurrentState(), SetDifficulty()
* Additional inline documentation for: ComputerPlayer(), StartGame(), EndDeployment(), HandleUserInput()
* No documentation for: PlayHitSequence(), PlayMissSequence()
* Much more inline documentation in this class, however it had some functions with no documentation at all.

GameLogic.vb
* No overall class summary. Small class, it's main class that game itself runs off. 
* While it doesn't have any class summary, it has inline documentation explaining what most of the lines of code do.

GameResources.vb
* No overall class summary.
* No summary for LoadFonts(), LoadImages(), LoadSounds(), LoadMusic(). Makes sense considering the names of the functions are fairly meta.
* Summary documentation for GameFont(), GameImage(), GameSound(), GameMusic(), LoadResources(), 
* No documentation for ShowLoadingScreen(), PlaySwinGameIntro(), ShowMessage(), EndLoadingScreen(), NewFont(), NewImage(), NewTransparentColorImage(), NewTransparentColourImage(), NewSound(), NewMusic(), FreeFonts(), FreeImages(), FreeSounds(), FreeMusic(), FreeResources().
*Overall pretty bad documentation for this class. May be because it's just loading in/freeing up resources for the game. Nevertheless, the documentation could be better. Minimal inline documentation, however there is some.

GameState.vb
* Has overall class summary.
* Proper documentation for each game state enumeration: ViewingMainMenu, ViewingGameMenu, ViewingHighScores, AlteringSettings, Deploying, Discovering, EndingGame, Quitting

HighScoreController.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: Score structure, CompareTo(), LoadScores(), SaveScores(), DrawHighScores(), HandleHighScoreInput(), ReadHighScore()

MenuController.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: _menuStructure, HandleMainMenuInput(), HandleSetupMenuInput(), HandleGameMenuInput(), HandleMenuInput(), DrawMainMenu(), DrawGameMenu(), DrawSettings(), DrawButtons(), DrawButtons() (a second one), IsMouseOverButton(), IsMouseOverMenu(), PerformMenuAction(), PerformMainMenuAction(), PerformSetupMenuAction(), PerformGameMenuAction().
* Summary documentation for all functions in the class.
* Lots of inline code to help explain how the functions work.

UtilityFunctions.vb
* Has overall class summary.
* No documentation for the constant variables.
* Sufficient summary documentation with additional remarks for: IsMouseInRectangle(), DrawField(), DrawSmallField(), DrawCustomField(), Message(), DrawMessage(), DrawBackground()
* No documentation for: AddExplosion(), AddSplash(), AddAnimations(), UpdateAnimations(), DrawAnimations(), DrawAnimationSequence()
* Decent amount of inline code overall, however the bottom half of the document has no documentation whatsoever.

### /src/model/

AIHardPlayer.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: Target class, ShotAt(), Source(), SameRow(), SameColumn(), GenerateCoords(), TargetCoords(), SearchCoords(), ProcessShot(), ProcessDestroy(), RemoveShotsAround(), ProcessHit(), ReOrderTargets(), MoveToTopOfStack(), AddTarget()
* Proper documentation summary for each enumeration in AIStates enum.
* No documentation for: New(), another New().
* Half of the functions have well written inline documentation.

AIMediumPlayer.vb
* Has overall class summary.
* Summary of AIStates enumeration, no explanation for each enumeration though.
* Sufficient summary documentation with additional remarks for: GenerateCoords(), TargetCoords(), SearchCoords(), ProcessShot(), AddTarget()
* Inline documentation for GenerateCoords() only.

AIOption.vb
* Has overall class summary
* Simple enumeration class to determine opponent difficult level, each level (Easy, Medium, Hard) documented with a summary.

AIPlayer.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: Location class, Row(), Column(), New(), some operator function, another weird operator function, GenerateCoords(), ProcessShot(), Attack(), Delay()
* Fair amount of inline documentation throughout this class
* No documentation for another New() function. 

AttackResult.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: Value(), Ship(), Text(), Row(), Column(), New(), other New(), ToString()

BattleShipsGame.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: AttackCompletedHandler(), AttackCompleted(), Player(), AddDeployedPlayer(), CompleteDeployment(), Shoot()
* Some inline documentation

Direction.vb
* Has overall class summary.
* Has summaries for each enumeration.
* Nothing else in class

ISeaGrid.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: Changed event, Item(), HitTile()

Player.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: Game(), Enemy(), EnemyGrid(), PlayerGrid(), ReadyToDeploy(), IsDestroyed(), Ship(), Shots(), Hits(), Missed(), GetShipEnumerator(), GetEnumerator(), Attack(), Shoot()
* No documentation for: New(), Score(), RandomizeDeployment() 

ResultOfAttack.vb
* Has overall class summary
* Documentation of each item in the enumeration

SeaGrid.vb
* Has overall class summary
* Sufficient summary documentation with additional remarks for: Changed event, Width(), Height(), ShipsKilled(), Item(), AllDeployed(), New(), MoveShip(), AddShip(), HitTile()
* Decent amount of inline documentation

SeaGridAdapter.vb
* Has overall class summary
* Sufficient summary documentation with additional remarks for: New(), MyGrid_Changed, Item(), Changed event, Width(), Height(), HitTile()

Ship.vb
* Has overall class summary
* Sufficient summary documentation with additional remarks for: Name(), Size(), Hits(), Row(), AddTile(), Remove(), IsDeployed(), Deployed()
* No documentation for: Column(), Direction(), New(), Hit(), IsDestroyed()
* Very inconsistent documentation in this class

ShipName.vb
* Has overall class summary.
* No summaries of each item in the ShipName enumeration.

Tile.vb
* Has overall class summary.
* Sufficient summary documentation with additional remarks for: Shot(), Row(), Column(), Ship(), New(), ClearShip(), View(), Shoot()
* Lots of inline documentation

TileView.vb
* Has overall class summary
* Summaries of each item in the TileView enumeration.