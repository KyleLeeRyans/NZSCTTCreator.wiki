# NZSCTT Creator Wiki Page
Welcome to the NZSCTTCreator wiki! NZSCTTCreator.js is a tool meant for creating NZSC Truthtables and other truthtables.

This repository is currently managed by the account KyleLeeRyans. Files are written by Kyle Lin and Kyle Ryans. The objective of this project is to create the NZSCTT, which can then be used to create an NZSC game. NZSC is an advanced rock-paper-scissors-like game, developed Kyle Lin and Hansel Desouza. The concept of the truthtables was developed by Kyle Lin, Hans Andersen, Kyle Ryans, and Hansel Desouza.

The main script works in these stages: 

1. Program persistently asks user the result of a certain comparison, until it gets a valid answer. If there is already a similar comparison result recorded, the program will attempt to deduce an answer, but if it cannot, it will still ask the user.
2. This will be repeated until there is enough data collected to form a Move Information Package.
3. Once all the moves have Move Information Packages, then the truthtables will be sent out into a DOM element.

Commands are currently being developed and can be used right now in a beta-like state. They can be typed in when the program asks you the result of a comparison. For example:

    Kick versus Samurai Sword results in ____? >>> 
        _Normal:_ <result in numeral form, (i.e., 0, 1, 2, 3, 4)>
        _Command:_ <command (e.g., /prematuresend/output/true)> 

We hope you enjoy this tool and use it wisely.