# Act One: The Fundamentals
 
*Dated 12/06/26*
 
This act covers the fundamentals of programming in Java and introduces some of the game's basic mechanics.
 
> **Note:** The act's name and coverage might change along the way.
 
## Coverage
 
| Concepts | |
|---|---|
| Class | Variables |
| `System.out.println();` | Operators |
| Data types | Arrays |
 
**Mechanics introduced:** Platforming, Arm Device, Coding Interface, Manipulating the Environment
 
## The Class
 
![Act One storyboard, scenes A1 to A5](images/act-one-storyboard.png)
 
### A1: Drawing the stick figure
Before the class is introduced, the player makes the stick figure. The game prompts the player to trace it using a mouse or finger.
 
### A2: Coming to life
Once traced, the stick figure comes to life and the player can roam around using basic movement. While roaming, the stick figure stumbles upon some paint buckets on the ground to the right.
 
### A3: Choosing a color
When the player interacts with the paint buckets and brushes, a color swatch appears. The player picks the color they want for the stick figure.
 
### A4: Naming the stick figure
The player is prompted to name the stick figure.
 
*Idea:* While roaming, the stick figure stumbles upon a name tag and a marker. The name prompt appears, and the stick figure wears the tag.
 
### A5: The Arm Device
The narrator introduces the Arm Device (name not yet decided). It lets the player type Java code to interact with and manipulate the surroundings.
 
After taking the device, the player can roam freely until the player and the stick figure realize how empty the world is. The device then starts blinking. Opening it shows an interface where the player can type code and more. For now, the player is prompted to make a class.
 
## Concept Database
 
Each discovered concept unlocks a database entry explaining how it works. For example:
 
1. **Class:** A blueprint or template used for creating objects.
2. **Public:** A keyword that makes a class, method, or variable accessible from anywhere in your program.
3. **main():** The entry point where the Java Virtual Machine (JVM) starts executing a program.
 
The Arm Device works similarly to the PDA (Personal Digital Assistant) in *Subnautica*, a tablet with a built-in AI assistant that tracks your status, holds blueprints and a databank, and feeds you hints and story logs as you explore.
 
## The Entry Point
 
After the player types the class, nothing changes in the environment because there is no entry point yet. This is where the `main()` method is introduced.
 
The player must write the standard signature:
 
```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```
 
An alternative way to write it is:
 
```java
void main() {
    System.out.println("Hello, World!");
}
```
 
For the sake of learning Java, the game uses the standard signature.
 
Once the `main` method is declared, a door pops up. This door is the entry point, and this is where Act One kicks in.
 
## Scene Breakdown
 
*As of 12/17/26*
 
There is currently a conflict about where to start, especially around A2 and A3, since some scenes depend on one another. Game design helps in spotting these obstacles.
 
- **A2** is the smooth transition from the traced stick figure to the movable player.
- **A3** is where the player chooses the stick figure's color.
 
### Work pipeline
 
| ID | Scene | Description |
|---|---|---|
| A21 | Stick figure tracing | The player creates their stick figure by tracing it. |
| A22 | Greet animation | The traced stick figure comes to life. |
| A23 | Player movement | Basic platforming movement and basic interactions with objects. |
| A31 | Paint bucket interaction | On contact with the paint bucket, the player learns that it is interactable. |
| A32 | Swatch animation | The paints float out of the bucket and form a swatch, as shown in A3. |
| A33 | Stick figure color change | Switches the stick figure's color, using the same mechanic as the paint bucket object. |
| A34 | Finish painting animation | The closing animation after painting, which exits the interaction. |
 
## Progress Report
 
| Scene | Status | Notes | Date finished |
|---|---|---|---|
| A21 | Half done | Tracing is sometimes inaccurate. | 12/14/26 |
| A22 | W.I.P. | The transition works after tracing, but bugs remain: it jumps to the animation even when the figure is not fully traced. | 12/14/26 |
| A23 | W.I.P. | Currently planned. | |
| A31 | W.I.P. | Needs an artist for the paint buckets. Paint bucket object scene in progress. | 12/16/26 |
| A32 | W.I.P. | Currently planned. | |
| A33 | W.I.P. | Currently planned. | |
| A34 | W.I.P. | Currently planned. | |
 
## Staff and Credits
 
| Social name | Worked on / Credited | Links |
|---|---|---|
| X40Arcade | A21, A22 | |
 
---
©SilakRaya 2026