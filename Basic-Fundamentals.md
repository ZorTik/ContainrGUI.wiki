## Welcome! I'm glad that you're interested in using Containr!<br>

This page will teach you the basic **concepts** you will need when working with the library.<br>
You will also find small snipets of code on this page, but please rather head to **next page** for **real use of the library**.

## Element
An element is just a representation of object that can be clicked in the GUI.<br>
Mostly it's just a object that renders item, but we have more ways of using elements, you can read about them later in this wiki.

### 5 Rules about elements:
1. Elements are **NOT** items
2. Elements can render items
3. Elements can be clicked
4. Elements can push other elements and take space even if they don't have item rendered
5. Elements can be moved or changed it's state (You don't have to know exact location, no more hardcoded positions)

![image](https://user-images.githubusercontent.com/67344817/227801042-d802459e-8c72-4370-956c-322796715746.png)

🟦 Element **with** currently rendered item<br>
🟥 Element **without** currently rendered item


## Container
A container is basically a space where you can put **elements** or other **containers**.<br>
Our library has plenty of methods you can use for manipulating with container's content.

### You can:
* Append content
* Set content to specific slots
* Move it's content

The best representation of a container is GUI itself, as shown below:

![image](https://user-images.githubusercontent.com/67344817/227801518-b9d1c597-1451-4e35-85d6-cb7e3e96e01e.png)

Now, let's append a **2x2** container to our menu. Remember? GUI is also a container.

![image](https://user-images.githubusercontent.com/67344817/227801739-6c0f579f-0f4e-4738-9b09-c48fba859e0f.png)
<details><summary>Code</summary>

```java
gui.appendElement(element);
gui.appendContainer(container);
```
</details>

Now, let's append a 3 elements rendering grass to our 2x2 container.<br>
As you can see, the elements has been added to the container and kept their position in the inner container.
Also, the container has been aligned next to the one element we have here. **We removed the empty element.**

![image](https://user-images.githubusercontent.com/67344817/227801919-69b6174b-22d1-4ad1-9bbd-ae1a264ecaa9.png)
<details><summary>Code</summary>

```java
for(int i = 0; i < 3; i++) {
    container.appendElement(element);
}
```
</details>

Now, let's add a **3x3** container and set a **compass element** to **index 7** of the container.
Also, we can set another **1x2** container to index 2.
> Indexes are counted relatively to the container where the element is in.

![image](https://user-images.githubusercontent.com/67344817/227802620-bf5d058a-0add-494f-b02e-9d4f3912abee.png)
<details><summary>Code</summary>

```java
gui.appendContainer(container);
container.setElement(7, element);
```
</details>

And this is the result:

![image](https://user-images.githubusercontent.com/67344817/227802652-8fd8403d-d19a-4fd5-aa81-63da96af89e4.png)

Now, let's move whole **orange container** with grass elements **one slot to the bottom**. **It moves all it's content too!**<br>
This is the result:

![image](https://user-images.githubusercontent.com/67344817/227802801-e00bb467-847b-41db-87da-cf7f22e62059.png)
<details><summary>Code</summary>

```java
gui.moveAllByY(-1, OurContainerType.class); // Class is a filter, null moves all content.
```
</details>

If we use **paged container** and switch to next page, it becomes **empty**.<br>
That's allright, because the content has been moved **outside of the view**!

![image](https://user-images.githubusercontent.com/67344817/227804300-506f8342-16f5-44ab-81d1-8174df2e1167.png)

### Interesting, right?
Let's dig deeper and learn how to use the library!<br>
[Preparing the library](https://github.com/ZorTik/ContainrGUI/wiki/Preparing-the-library)