### Repairlish - A Stethoscope for Content

Hi all,

I would like to introduce a project complementary to Pyblish to answer [your needs and concerns](http://forums.pyblish.com/t/actions-to-implement-custom-additional-functionality-for-plug-ins/66/51) about repair and interactivity, with the ability to associate solutions to types of contents in a similar fashion to how things work in Pyblish.

<br>
<br>

### What is it?

Repairlish enables developers to associate solutions to classes of content, for quick and interactive retrieval and application onto the offending area. In an environment where there developers are facilitating an artists workflow, Repairlish answers the questions.

```bash
            Artist                                     Developer
   _________________________               ________________________________
  /                         \      |      /                                \
 | - What is wrong?          |     |     | - How do I provide guidance?     |
 | - How do I fix it?        |     |     | - How do I provide solutions?    | 
  \_________________________/ .    |    . \________________________________/
                                o  |  o
                                /| | |\
                               / | | | \
```

As opposed to Pyblish, Repairlish is an interactive tool. It is meant to act and behave much like a tooltip, that means no loading times and dynamic appearance based on cursor position.

<br>
<br>

### Who is it for?

Repairlish, as the name implies, targets the very same audience as Pyblish - small to large games and film production houses who specialises in quality content at low cost. Repairlish (a temporary name) complement the static analysis of Pyblish with interactivity and solutions to potential problems.

<br>
<br>

### The Problem

Join me for a minute on a journey to a future where you had access to a vast array of highly specialised tools. Tools built with a particular purpose in mind, to solve a particular problem you once had and may have had several times before.

Now imagine the way you accessed these tools was via a huge drop-down list of options. This list is completely static and does not - can not - have any idea of what you want to do or which tool may be better suited for the task you have in mind.

Naturally, you will think of more tools to write and this list will continue to grow more complex. Using anything from this list becomes increasingly daunting, and sooner or later, you will find yourself either doing it manually or recreating a tool already in the list, either because you did not find it or because you do not trust it.

Because there are so many, with potential duplicates, they seem overwhelming and lack maintenance.

That is no good.

<br>
<br>

### The Solution

What if you, the artist, could instead be given a curated list of options, sorted in order of relevance to what you would like to do? What if you, the developer, could associate tools to content of a particular type, in a particular state, to a particular user or project?

Like a doctor applying his stethoscope to your chest, so shall this tool be what you apply to your content to receive in real-time feedback on potential problems and available solutions. With a database of solutions developed by technical directors, tailored to solve specific issues, instantly accessible to an artist and sensitive to the context in which they are called.

Introducing Repairlish.

<br>
<br>

#### Concept Art

The below sketches illustrate four possible scenarios.

- **Top-left** - Right-clicking anywhere brings up a dialog with tools based on what is currently available in the scene.
- **Top-right** - Aside from a simple list of tools, statistics and validations are shown about the object under the cursor at the time of launch.
- **Bottom-left** - A search box, similar to Sublime Text or Atom, with available tools, sorted in order of relevance to what is available/selected/hovered.
- **Bottom-right** - A specific asset is hovered, tools available based on interactive validation performed at the time of launch.

![image](https://cloud.githubusercontent.com/assets/2152766/13204424/a66ac434-d8c7-11e5-8223-3046637c1b7e.png)

<br>
<br>

### Discussion

To @mkolar, @BigRoy and @tokejepsen, this likely won't be what you had in mind to fill the gaps in repairing problems found during publishing. Do try and keep an open mind. Try to think back to the roots of the problems the Pyblish repair functionality once solved.