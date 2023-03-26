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

🟦 Element **with** currently rendered item<br>
🟥 Element **without** currently rendered item


### Container
A container is basically a space where you can put **elements** or other **containers**.<br>
Our library has plenty of methods you can use for manipulating with container's content.

#### You can:
* Append content
* Set content to specific slots
* Move it's content

The best representation of a container is GUI itself, as shown below:

![image](https://user-images.githubusercontent.com/67344817/227801518-b9d1c597-1451-4e35-85d6-cb7e3e96e01e.png)

Now, let's append a **2x2** container to our menu. Remember? GUI is also a container.

![image](https://user-images.githubusercontent.com/67344817/227801739-6c0f579f-0f4e-4738-9b09-c48fba859e0f.png)

Now, let's append a 3 elements rendering grass to our 2x2 container.<br>
As you can see, the elements has been added to the container and kept their position in the inner container.
Also, the container has been aligned next to the one element we have here. **We removed the empty element.**

![image](https://user-images.githubusercontent.com/67344817/227801919-69b6174b-22d1-4ad1-9bbd-ae1a264ecaa9.png)

Now, let's add a **3x3** container and set a **compass element** to **index 7** of the container.
> Indexes are counted relatively to the container where the element is in.

![image](https://user-images.githubusercontent.com/67344817/227802348-264a4f33-012f-457f-971d-23eae1abe129.png)
