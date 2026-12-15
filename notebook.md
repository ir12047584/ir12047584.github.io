## Table of Contents
- [Vocab](#vocab)
- [Unit 1](#Unit-1)
- [Unit 2](#Unit-2)

- [Important blocks](#important-blocks)

- [On the AP Exam](#on-the-ap-exam)

- [Notebook Style Guide](#markdown-style-guide-for-coding-notebooks)

  - [Headings](#headings)

  - [Text Formatting](#text-formatting)

- [BJC Labs Unit 1](BJC-Labs-Unit-1)
  - [Lab 1, Click Alonzo](#Lab-1,-Click-Alonzo)
  - [Lab 2, Gossip](#Lab-2,-Gossip)
  - [Lab 3, Modern Art with Polygons](#Lab-3,-Modern-Art-With-Polygons)

- [BJC Labs Unit 2](BJC-Labs-Unit-2)
  - [Lab 1 Games](Lab-1-Games)
  - [Lab 2R Making Lists](Lab-2R-Making-Lists)
  - [Lab 3 Making Decisions](Lab-3-Making-Decisions)

- [AP CSP Vocabulary](#AP-CSP-Vocabulary)

























 
## Vocab
<details>
  <summary>Abstraction</summary>
    The most fundamental idea in computer science, giving a name to something in a program to make it more readable.
</details>

<details>
  <summary>Procedural abstraction</summary>
 Using a procedure to name an idea, ex. the procedure "who" to the idea of picking an item from the list of people or cats.
</details>

<details> 
  <summary>script</summary>
  a bunch of blocks clicked together is called a script
</details>

<details>
  <summary>sprites and costumes</summary>
  sprites are puppets for code.
  costumes are images worn by sprites.
</details>

<details>
  <summary>Transparency</summary>
  how much you can see of a image (can be either very faded or very apparent)
</details>

<details>
  <summary>List</summary>
  an ordered sequence of items made of strings
</details>

<details> 
<summary>string</summary> 
a sequence of characters (letters, digits, punctuation, etc.)
  - substring: just extra existing string
</details>

  <details>
    <summary>Concatenation</summary>
    To concatenate strings means to make a bigger string by connecting two or more smaller strings.
    </details>
  
  <details>
    <summary>debugging</summary>
  the process of testing, finding problems, and fixing them is called debugging.
  </details>
  
<details>
  <summary>procedure</summary>
  named sequence of instructions that may take inputs and may report a value. Some languages call procedures methods or functions
</details>
  <details>
  <summary>expression</summary>
  An expression is a either a constant value (such as "4" or "winter") or a call to a reporter block including its inputs <img width="104" height="53" alt="Screenshot 2026-09-12 at 9 09 46 PM" src="https://github.com/user-attachments/assets/e37e89b0-a60b-4f18-8e00-f316cc2a12bb" />
  <img width="623" height="40" alt="Screenshot 2026-09-12 at 9 08 11 PM" src="https://github.com/user-attachments/assets/ba7560f0-0925-4234-a3fa-f1530b012e61" /> 
</details>

<details>
<summary>parameter</summary>
A parameter (or formal parameter) is the input name, such as number of branches. The input name is set in the block definition. It never changes.  
</details>

<details>
  <summary>argument</summary>
An argument (or actual argument) is the input value, The input value is given each time the block is run; it can be a different value each time.  
</details>

## Important Blocks
<details>
  <summary>broadcast</summary>
     Sends a message to all the sprites. To set the message, click the down arrow and select "new..."
</details>

<details>
  <summary>when I receive</summary>
     (Click help on the block to learned more about it in order to complete this definition)
</details>

<details>
  <summary>commands</summary>
  have a jigsaw shape, they tell the computer what to do without reporting a value.
</details>

<details>
  <summary>reporters</summary>
  reporters have an oval shape and report a value.
</details>

<details>
  <summary>algorithm</summary>
a sequence of steps that are usually performed by a computer. The algorithm doesn't have to be written in any particular programming language or even in a programming language at all; you can write your algorithm in English or any other human language. 
</details>

<details>
  <summary>pseudocode</summary>
Some people call an algorithm written in human language pseudocode.  
</details>

## AP CSP Vocabulary 

<details>
  <summary><strong>Algorithm</strong></summary>

**Definition:** A finite set of instructions used to accomplish a task.

**In My Own Words:** algorithm is when a certain amount of set of instructions used to finish a task.

**Example:**
```
{
   The instructions that move a robot into its final position
}
```
</details>

<details>
  <summary><strong>Sequencing</strong></summary>

  **Definition:** Statements execute in an order they appear unless the flow of control changes.

  **In My Own Words:** statements played in the order they are in unless the flow of control changes in the program.

  **Example:**
  ```
{
   ROTATE_LEFT() followed by
   MOVE_FOWARD()
}
```
</details>

<details>
  <summary><strong>Selection</strong></summary>

**Definition:** Uses a condition to determine which part of a program is executed. 

**In My Own Words:** selection uses a condition to see what part of the program it applies to.

**Example:**
```
{
   IF  (x < 3)
}
```

</details>

<details>
  <summary><strong>Iteration</strong></summary>
  
**Definition:** Repeating a set of instructions in an Algorithm. 

**In My Own Words:** iteration is when a program does the same batch of steps a certain amount of time instead of repeating them forever

**Example:** 
```
REPEAT 3 TIMES
{
     MOVE_FORWARD()
}
```

This repeats MOVE_FORWARD() three times.

</details>

<details>
  <summary><strong>Variable</strong></summary>

  **Definition:** A named value that can change while a program runs.

  **In My Own Words:** Variable is a labeled value that can change while a program runs

  **example:**
      ```{I}``` in ```{i=3}```
This shows i's given value
</details>

<details>
  <summary><strong>Assignment</strong></summary>

**Definition:** Stores a value in a variable. 

**In My Own Words:** stores a value in variable. 

**Example:**
```
{
    i=3
}
```
</details>

<details>
  <summary><strong>Expression</strong></summary>

**Definition:** a combination of values, variables, and operators that evaluates to a value. 

**In My Own Words:** a bunch of values, variables, and operators that processes to a value.

**Example:**
```
{
  i-1
}
```
</details>

<details>
  <summary><strong>Condition</strong></summary>

**Definition:** An expression that evaluates to either ```{true}``` or ```{false}```.

**In My Own Words:** condition can either mean ```{true}``` or ```{false}``` or

**Example:**
```
{
   x < 3
}
```
</details>

<details>
  <summary><strong>Boolean</strong></summary>

**Definition:** A value that is either ```{true}``` or ```{false}```.

**In My Own Words:** a value that can be either true or false.

**Example:**
The result of ```{x <_ 1}```
</details>

<details>
<summary><strong>Relation Operator</strong></summary>

**Definition: Compares two values and produces a Boolean result. 

**In My Own Words:** compares two values and makes a boolean outcome. 

**Example:** 
```
{
    <,>,<_,>_,=,=/
}
```
</details>

<details>
<summary><strong>Procedure</strong></summary>

**Definition:** A named group of programming instructions that performs a task. 

**In My Own Words:** when a named group of programming instructions does a task.

**Example:**
```
{
 PROCEDURE FancyMove(x)
}
```
</details>

<details>  
<summary><strong>Procedure Call</strong></summary>

**Definition:** Tells the program to execute a procedure. 

**In My Own Words:** procedure call means to tell a program to do a procedure.

**Example:**
```
{
  FancyMove(i)
}
```
</details>

<details>
<summary><strong>Parameter</strong></summary>

**Definition:** A variable in a procedure definition that receives a value when the procedure is called.

**In My Own Words:** parameter is an empty slot for a specific value.

**Example:**
```{x}``` in ```{PROCEDURE FancyMove(x)}```
</details>

<details>
<summary><strong>Argument</strong></summary>

**Definition:** The actual value or variable supplied to a procedure when the procedure is called.

**In My Own Words:** the value or variable in a given to a procedure when the procedure is called.

**Example:**
```{I}``` in ```{FancyMove(i)}```
</details>

<details>
  <summary><strong>Flow of Control</strong></summary>

**Definition:** The order in which statements in a program are executed

**In My Own Words:** the exact order of how statements in a program are played.

**Example:**
 An ```{IF}``` determines which branch runs.
</details>

<details>
  <summary><strong>Nested Selection</strong></summary>

**Definition:** A selection statement contained inside another selection statement

**In My Own Words:** a selection statement in another selection statement 

**Example:**
An ```{if}``` inside of an ```{ELSE}``` block.
</details>

<details>
  <summary><strong>Nested Iteration</strong></summary>

**Definition:** an iteration statement inside another iteration statement 

**In My Own Words:** a repeat in another repeat. 

**Example:**
```{REPEAT i TIMES}``` inside ```{REPEAT 3 TIMES}```
</details>

## On the AP Exam
<img width="1003" height="120" alt="image" src="https://github.com/user-attachments/assets/0e83d64f-c988-41b4-926f-27ef51925ceb" />

  - Many languages (and the AP CS Principles Exam) use return instead of report as the name of the command to give a value back at the end of a function call.
  - The exam uses "value of a procedure" to mean the value the procedure returns when called. For example, "the value of double(5)" means 10.
<img width="1154" height="125" alt="Screenshot 2026-09-13 at 4 31 57 PM" src="https://github.com/user-attachments/assets/4bdf1141-81ff-46c5-bd4c-cfa19625edc0" />

## Lab 1, Click Alonzo
<details>
  <img width="1279" height="289" alt="Screenshot 2026-09-12 at 7 21 46 PM" src="https://github.com/user-attachments/assets/295ecc6d-d8cd-45ef-9edf-14f593de756c" />
  - this lab shows us the building blocks of coding & how to make a clicking game.
</details>

## Lab 2, Gossip
<details>
  <img width="1284" height="141" alt="Screenshot 2026-09-12 at 7 34 55 PM" src="https://github.com/user-attachments/assets/013305e2-3fa5-40b0-95e9-af5cc88d8ca6" />
  - this lab shows us how to work with others.
</details>

## Lab 3, Modern Art with Polygons
<details>
<img width="1184" height="134" alt="Screenshot 2026-09-13 at 4 40 28 PM" src="https://github.com/user-attachments/assets/76398ffa-468e-4927-be22-78e87b2091a4" />
-  Visible stepping can be useful as you read someone else's code because you can watch it at human speed instead of computer speed. It's also useful in debugging (fixing problems with) your own code when it's doing something wrong.
  
  <img width="1277" height="113" alt="Screenshot 2026-09-13 at 4 50 46 PM" src="https://github.com/user-attachments/assets/9f4f09d7-ce96-43fb-929c-9b0c48259e09" />
  - use say for to determine the bug in code that is supposed to draw a rectangle. Notice how say for makes the program pause and gives you information to help you identify the source of error.

  <img width="1282" height="134" alt="Screenshot 2026-09-13 at 4 55 02 PM" src="https://github.com/user-attachments/assets/5f946b92-a681-4369-a320-f01ec4ded8da" />
</details>

## Headings

**When to use:** Organize your notebook into sections (like days, topics, or projects).  

- `#` for the notebook title (use once at the top).  

- `##` for each day or major topic.  

- `###` for subsections (like "Notes", "Practice", "Reflections").  

# Example:

# My Coding Notebook

## Day 1

### Notes

### Practice

# Text Formatting

When to use: Highlight important ideas or add emphasis.

Use bold for key terms or definitions.

Use italic for emphasis or side comments.

Use inline code for keywords, functions, or commands.

 

# Example:

**Class** = a blueprint for objects  

*Remember:* always test your code  

Use `System.out.println()` to print

 

# Code Blocks

When to use: Anytime you write multiple lines of code.

Inline code for short snippets.

Fenced code blocks with language for full examples.

# Example:

```java

public class Hello {

    public static void main(String[] args) {

        System.out.println("Hello World!");

    }

}

```

# Lists

When to use: Organize steps, notes, or key points.

Numbered lists for sequences or steps.

Bulleted lists for unordered ideas.

# Example:

Define the class
Write the main method
Test your program
Variables

- Loops

- Conditionals

 

# Checklists

When to use: Track progress on assignments or tasks.

# Example:

[x] Complete coding warm-up

- [ ] Finish project draft

- [ ] Reflect on learning

 

# Blockquotes

When to use: Call out notes, reminders, or teacher comments.

# Example:

> 💡 Remember: Loops repeat code until a condition is false.

 

# Tables

When to use: Compare values, track progress, or organize data neatly.

# Example:

| Task        | Status   | Notes          |

|--------------|------------|-----------------| 

| Homework 1  | Done #  | Submitted      |

| Homework 2  | Pending  | Needs review   |

 

# Links & Images

When to use: Add references, resources, or visuals.

# Example:

[Java Docs](https://docs.oracle.com/javase/8/docs/api/)  

![Markdown Logo](https://upload.wikimedia.org/wikipedia/commons/4/48/Markdown-mark.svg)

To make an image that is a link, paste the image, then add the following before it, replacing website address with the link:

<a href="website address">

And after the image info, add: </a>

# Collapsible Sections

When to use: Hide solutions, extended notes, or extra details.

# Example:

<details>

  <summary>Click to reveal solution</summary>

  

System.out.println("Answer: 42");

</details>

 

# Footnotes

When to use: Add references or side notes without cluttering the page.

# Example:

This concept is related to object-oriented programming.[^1]

[^1]: See "Objects and Classes" in your textbook.

 

# Style Rules

Consistency matters more than creativity

Always use headings to structure your notes.

Always use code blocks for multi-line code.

Clarity first

Bold key terms.

Use lists instead of long sentences when outlining steps.

Professional tone

Don’t mix casual notes with formal work in the same section.

Use blockquotes for reflections or teacher feedback.

Track your learning

Use checklists to mark what’s done.

Use collapsible sections if you want to hide answers until review time.

 

# Bottom Line:

Headings = Structure

Bold/Italic = Emphasis

Code blocks = Code

Lists = Steps/Ideas

Tables = Organization

Checklists = Progress

Blockquotes = Notes/Tips

Collapsible = Hide/Show detail

Keep it simple, consistent, and clear.
