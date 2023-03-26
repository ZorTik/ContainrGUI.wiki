Welcome! We're glad that you're interested in using Containr!<br>
This page will teach you the basic concepts you will need when working with the library.

### Element
An element is just a representation of object that can be clicked in the GUI.<br>
Mostly it's just a object that renders item, but we have more ways of using elements, you can read about them later in this wiki.

#### 5 Rules about elements:
1. Elements are **NOT** items
2. Elements can render items
3. Elements can be clicked
4. Elements can push other elements even if they don't have item rendered
5. Elements can be moved or changed it's state (You don't have to know exact location)

![image](https://user-images.githubusercontent.com/67344817/227801042-d802459e-8c72-4370-956c-322796715746.png)

🟦 Element with currently rendered item<br>
🟥 Element without currently rendered item


### Container
A container is basically a space where you can put **elements** or other **containers**.<br>
Our library has plenty of methods you can use for manipulating with container's content.

#### You can:
* Append content
* Set content to specific slots
* Move it's content

The best representation of a container is GUI itself, as shown below:

![image](https://user-images.githubusercontent.com/67344817/227801518-b9d1c597-1451-4e35-85d6-cb7e3e96e01e.png)
