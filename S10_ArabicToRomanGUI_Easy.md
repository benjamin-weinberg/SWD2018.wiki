# S10_ArabicToRomanGUI_Hard
[Home](home)

### Problem Statement
The basic underlying problem is the conversion of Arabic numbers (numbers we use every day, e.g. 429) to the equivalent Roman numeral (e.g., CDXXIX), and back. For the Easy and Hard difficulties, your GUI interface will display only two JTextAreas: one for Arabic, and one for Roman numerals. For the Medium difficulty, your interface will display four JTextAreas: two for Arabic to Roman conversion (as in the Easy problem) and two for Roman to Arabic conversion. For the Hard version, the same JTextArea will be used for both input and output (of either type of number).

Convert from Arabic to Roman only. Typing in the Arabic text area will result in a new value being displayed in the Roman text area only after the user types <Enter>. The output Roman numerals must be properly formed.

### Developer Documentation

This program has two classes, `ArabicToRomanFrame` and `Roman`. The first class builds the GUI and runs the program using Swing. The second class has a one input constructor that takes in the Arabic number and then stores the roman number in the class until you call its only method, `getRomanNumber`

UML Diagram:

![uml_diagram](../blob/master/Exam1/S10_ArabicToRomanGUI_Easy/doc/ArabicToRomanFrame.png?raw=true)

### User Documentation

To use this program, enter a regular Arabic number in the left side and then press enter. It will then display the Roman representation of that number.

### Source Code
[Link to Source Code](../tree/master/Exam1/S10_ArabicToRomanGUI_Easy/src/)