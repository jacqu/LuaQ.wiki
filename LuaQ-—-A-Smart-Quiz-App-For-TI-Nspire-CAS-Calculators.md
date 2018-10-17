# Introduction

Simplifying exam marking in scientific disciplines while guaranteeing a low level of cheating is not an easy task. For example, exams using PCs should be carefully prepared to avoid any files remaining from previous sessions. Furthermore, due to the increasing complexity of the operating systems and their ubiquitous communication functionalities, it is very difficult, not to say impossible, to guarantee zero breach in the setup.

On the other hand, scientific calculators are designed to be used in exams. Some handheld machines have now advanced graphics, computer power, memory and even symbolic math engine. Furthermore, all lack integrated communication functionalities. The operating system is very simple, easy to upgrade and maintain. The machines are compact, robust and cheap.

The TI Nspire CX CAS is one of the most powerful scientific calculators nowadays (2018). It offers 64 MB RAM, 100 MB flash, an ARM926EJ-S CPU running at 133 MHz, a 320x240 color display, a touchpad and last but not least an excellent symbolic math engine. It can be programed using TI's proprietary BASIC or using Lua, a powerful script language for embedded systems.

So this machine could be an excellent candidate for automated exam marking. A Lua script could be used to acquire the responses. The CAS engine could be used to robustly assess mathematical expressions that are the same but not in the same form. Furthermore, since the OS is multitasking, the calculator could also be used for its basic purpose, i.e. making some numerical or symbolic, scalar or matrix calculations.

The only drawback is the lack of easy transmission of the results. Here the QR code enters into play. With free mobile applications like "[Orca Scan](https://www.orcascan.com)" it is easy to flash a code displayed on the calculator reflecting the marking results of the exam. The corresponding data can be easily exported to CVS or Excel form and sent by email. This is the exact workflow of LuaQ.

Feel free to send feedback to jacques.gangloff@unistra.fr 

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC0_demo.png]]

# Credits
Special thanks to Patrick Gundlach for his Lua QR code generation code.
(http://speedata.github.com/luaqrcode/)

# Features
* Symbolic responses are evaluated with CAS math engine: robust to equation forms variations
* Tolerance on numerical responses accuracy can be defined
* The quiz result is fed back with a QR code
* Questions and responses may use pretty print display/input math visualizer/editor
* Machine ID is encoded in the QR code
	
# Quick start 
* Open LuaQ.tns in the TI-Nspire CX CAS Teacher Software
* [Insert]->[Script Editor]->[Edit the script]
* define the quiz in the first table called "QCM_QUESTIONS" in the script
* if you want textual feedback of the results, define QCM_TEXT_RESULT = 1
* if you want to associate an alias to the machine ID, define the table QCM_ALIASES
* result of the test is in the format name, firstname, grade, response pattern, machine ID
* where :
    * name: response to the first question
    * firstname: response to the second question
    * grade: sum of the points of the good responses
    * response pattern: binary number coding good/false responses, LSB = first question
    * machine ID: unique machine ID, alias if defined or "undefined" on an emulator
* upload LuaQ.tns to your calculator
* On your calculator, select LuaQ.tns in the file explorer and press [ENTER] 

# Detailed Walkthrough
## Double-click on "LuaQ.tns"

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC1_open.png]]

## Customize the Quiz

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC2_edit.png]]
[[https://github.com/jacqu/LuaQ/blob/master/doc/SC3_editor.png]]
[[https://github.com/jacqu/LuaQ/blob/master/doc/SC4_questions.png]]

### Label of the question

Type the text that will app in the upper box of the screen. Advanced math formatting can be used.

For example, the label `"What is the result of\n\\0el {√(4)}?"` gives the following result:

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC5_label.png]]

### Good response

Responses may be of 3 types:
* Numerical (num)
* Symbolic (sym)
* Alphanumerical (string)

For a symbolic or alphanumerical response, enter the expected good response between double quotes. For a numerical response, enter en expected good response as a number without double quotes.

Note that symbolic responses are processed by the math CAS engine of the calculator by calculating the following equation:

`norm(answer-good_answer)`

If the result is `0` then the entered answer matches the expected one, despite differences due for example to factorization. If the answer is expected to be scalar, each term is repackaged as a one-by-one matrix since the `norm` function is only valid for matrices.

### Tolerance

If the expected response is of type numerical, then a tolerance can be defined. The response is considered correct if the absolute value of the difference between the response and the good response is less or equal to the tolerance.

### Points

Points are given for each good response. Note that no point may be given to informative responses like the name or the first-name of the student.

## Aliases

Each calculator has a unique identifier like `0F08000006050C28140309AD21F`. Usually a simpler name is given to each machine labeled with a sticker on its back like `TPS54`. You can associate both values by adding in the table `QCM_ALIASES` the field `["0F08000006050C28140309AD21F"]="TPS54",`.

Note that if you previously renamed the machines using TI's software, then you can find these definitions in the following configuration file:

`Library/Preferences/Texas\ Instruments/TI-Nspire\ CX\ CAS\ Teacher\ Software/CLinkPreferences.properties`

## Upload Your Quiz

Save your modifications in the Lua script editor. If no syntax error is detected, the program is launched and displays a splash screen for 3 seconds:

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC6_splash.png]] 

Your `.tns` file is still unsaved as indicated by the `*` before `LuaQ` in the emulated calculator window. Save it to your drive by pressing [CTRL]-[S] on Windows or [cmd]-[S] on a Mac.

You can now switch to the other tab in the software labeled `Contenu` in the French version, maybe `Content` in the English one.

Plug your calculator with a USB cable to your computer. It should appear in the field `Ressources`:

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC7_connect.png]]

Note that you may upload up to 20 machines simultaneously using two Ti-nspire Cx Docking Stations connected together.

Select your machine in the `Ressources` field or multiple machines in the upper right window after having selected `Connected TI-Nspire CX` in the `Ressources` field.

Open the transfer tool `Tool->Transfer tool` and select `LuaQ.tns`, the file you previously saved. Press `Start the transfer`:

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC8_transfer.png]]

On your calculator, press `[menu]`, select `My folders`, find and highlight `LuaQ` and press `[enter]`. The program should start.

## Using the program

Program usage is straightforward:
* Upper box: question field, read only.
* Lower box: response field, editable.
* [up], [down] arrows: navigate vertically in pretty math expression when the cursor is not at the end, otherwise cycle through the questions. Questions may left unanswered or answered in any order. Validated answers are recalled when cycling through questions and may be modified at any time.
* [left], [right] arrows: navigate horizontally in response. When cursor is and the end, [up], [down] arrows switch to respectively previous and next question **without storing the response**.
* [enter]: store the response and switch to next question.
* After the last question in validated, the result of the test is displayed with a QR code and a small text at the bottom of the screen. The QR code may be flashed with any dedicated mobile app. I warmly recommend the excellent free app "[Orca Scan](https://www.orcascan.com)" available on iOS and Android. **This app allows for exporting the QR code texts directly in CVS or Excel format and send it by email.**
* [tab]: active only on the QR code screen. Goes back to the questions/responses screens in read only mode the check the individual responses after the quiz.

## Interpreting the results

The final screen displays a QR code encoding the quiz result like this one:

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC9_QR.png]]

The result is also given as a string: `Gangloff,Jacques,3,26,UNDEFINED`

The first 2 fields are the responses to the first 2 questions, i.e. the name and the first-name of the student.

The third field is the grade, i.e. the sum of the points of all good responses.

The fourth field is the pattern of the response in binary format. Here, 28 is `00011100` in binary representation. The LSB is for the first question. `1` means good response and `0` means false response. So, in this example, a good answer was given to questions 3,4,5 which corresponds to questions with points in this quiz. 

The last field, here `UNDEFINED`, gives the ID of the machine. Since this example was run in the emulator, this value is undefined. When running on a real hardware, either a unique hardware ID is given, or an alias if it was defined.

# Security

Once uploaded on the calculator, the script is not accessible anymore. There is an option in the transfer tool to wipe the whole file system of the calculator: it is recommended to check it for an exam. Furthermore, it is also recommended to erase the scratchpad (another function of the TI Nspire teacher software).

For those of you who are paranoid, it is possible to define the security options for the `.tns` file in the Lua editor:

[[https://github.com/jacqu/LuaQ/blob/master/doc/SC10_sec.png]]