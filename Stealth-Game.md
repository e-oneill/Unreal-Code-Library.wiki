# Overview
This Project was following a Udemy Tutorial on the basics of Multiplayer Game Development in Unreal. The game made is a simple stealth game. The systems from this game in the library should be considered very basic, but may form the basis for more advanced systems in the future. The Git Repository of the Project is at [https://github.com/e-oneill/StealthGame](https://github.com/e-oneill/StealthGame).

Systems in the Game:
* [Objective](https://github.com/e-oneill/StealthGame/blob/main/Source/FPSGame/Private/FPSObjectiveActor.cpp) and [Extraction](https://github.com/e-oneill/StealthGame/blob/main/Source/FPSGame/Private/FPSExtractionZone.cpp): The player has an objective that must be picked up and brought to an extraction zone to complete the level. 
* Basic Stealth: The AI guards have visual and aural senses, and will spot a player pawn. 
* [Simple Launch Pad](https://github.com/e-oneill/StealthGame/blob/main/Source/FPSGame/Private/LaunchPad.cpp) a simple pad that launches characters in a preset direction.

Systems:
* [Basic Guard AI for a Stealth Game](https://github.com/e-oneill/StealthGame/blob/main/Source/FPSGame/Private/FPSAIGuard.cpp). This is C++ coded AI behaviour for a basic guard AI for a stealth game.