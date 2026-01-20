# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Flex container** and a **flex item** are both parts of a **Flexbox**, with flex container being the "parent" that refers to the container of a Flexbox, while flex item is the "child" items housed in that container. To make an element in a flex container, you must use the `display` property with a value of `flex`.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

In Flexbox, the **main axis** refers to the direction in which flex items flow, whereas **cross axs** stretch along the flex items. The `justify-content` property changes the way flex items arrange themselves, `align-items` property allows flex items to change which axis they stretch along.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Flexbox** is best used when items only need to be arranged in single dimensions, whereas **CSS Grid** is useful when items need to be arranged in two dimensions. Flexbox is suited for sections with titles, such as headers or navigations. CSS Grids are useful for content, notably picture.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

The `fr` unit in CSS grid allows columns to shrink or grow with a page, with `fr` being a unit of one fraction of the _available_ space. The example `grid-template-columns: 1fr 2fr 1fr` would make the first column of space be one fraction (1/4) of the available space, make the second column of space take up a fraction (2/4) of available space, and final column be one fraction (1/4) of available space.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

A **media query** is a format that allows programmers to specify CSS rules that are applied depending on the screen size of a device. Media queries are important for **responsive web design**, because it is a strategy that allow functionality of format and usability for all devices, regardless of size. A media query that would apply to screens 768px or wider would be the placement of navigation titles.

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

Having **mobile-first design** refers to a the idea of optimizing performance of a webpage for mobile devices first, afterwards working on devices with larger screens. The benefits to having a mobile-first approach is that you ensure your webpage works on smaller devices first, which are often more difficult to optimize and scale if you start off with a desktop-first approach. It focuses on the minimal designs on mobile devices, then later going to more complex designs of desktop devices.
