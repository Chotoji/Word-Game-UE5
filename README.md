**The Word Game**  
**Developer:** Eric Williams  
**Engine:** Unreal Engine 5

## Project Overview
This is a word strategy game created in Unreal Engine 5 and is inspired by the popular word game "Ghost".

---

## Key Technical Features

### 1. Dictionary Filtering Algorithms
The Word Game features many filtering algorithms that repeatedly trim down the ~500,000 word string array as the game progresses.

### 2. Predictive AI
AI algorithms that can optimize their winning probability by simulating future outcomes and selecting the result that minimizes its losing chances.

### 3. Dynamic User Interface
The game screen can accommodate up to twenty-two characters by dynamically shrinking the size of each character and border as needed.

---

## Project Architecture

**BP_Players:** Handles the primary dictionary filtering algorithms and predictive AI simulation logic.

**WBP_LayoutController:** Handles global UI management and the coordination of all Blueprint widgets.

**WBP_GameScreen:** Handles the specific gameplay interface logic, dynamic character scaling, and UMG animations.

---

## Sources & Credits
* **Word List:** dwyl/english-words.
* **Learning Resources:** Unreal Engine Forums, SmartPoly YouTube, Ask A Dev Youtube.
* **Original Game:** Based on the classic game "Ghost."

---
*Note: Unreal Engine .uasset files are binary. To view the actual Blueprint node graphs behind these files, please refer to the screenshots in my submitted portfolio.*
