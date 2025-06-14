## On this page
* [UX Dresign best-practices](https://github.com/fdnd-agency/.github/wiki/Design#ux-design-best-practices)
* [Design Strategies](https://github.com/fdnd-agency/.github/wiki/Design#design-strategies)
  * [Design and Development collaborate in Design Systems](https://github.com/fdnd-agency/.github/wiki/Design#design-and-development-collaborate-in-design-systems)
  * [Explore in Figma, validate in the browser](https://github.com/fdnd-agency/.github/wiki/Design#explore-in-figma-validate-in-the-browser)

* [Figma](https://github.com/fdnd-agency/.github/wiki/Design#figma)
  * [Variables in Figma](https://github.com/fdnd-agency/.github/wiki/Design#variables-in-figma)
  * [Different pages for content, components, inspiration](https://github.com/fdnd-agency/.github/wiki/Design#different-pages-for-content-components-inspiration)

## UX Design best-practices

> Laws of UX is a collection of best practices that designers can consider when building user interfaces.

https://lawsofux.com/

## Design strategies

### Design and Development collaborate in Design Systems
> When working on design systems designers and developers should work closely together on creating (and thus) naming design tokes. (~ Brad Frost)

### Explore in Figma, validate in the browser
> It would take a lot of work and time to design all possible variations of components in Figma, only _explore_ a couple of major breakpoints in Figma an continue designing in the browser. In other word use responsive css features (`:has()`, `container queries`, `clamp()`, `auto-fit`, `anchor-position` etc ) to _validate_ all breakpoints in between the major ones. (~ Ahmed Shadeed)

### Explore in Figma, validate in the browser
> It would take a lot of work and time to design all possible variations of components in Figma, only _explore_ a couple of major breakpoints in Figma an continue designing in the browser. In other word use responsive css features (`:has()`, `container queries`, `clamp()`, `auto-fit`, `anchor-position` etc ) to _validate_ all breakpoints in between the major ones. (~ Ahmed Shadeed)

## Figma

### Variables in Figma

In Figma, you can add variables to your project in the form of a **color**, **number**, **string**, or **boolean**.

I thought it would be helpful to align these variables with the CSS properties defined in the `:root` of your `global.css` file. Examples include: **spacings**, **page-padding**, **border-radius**, etc.  
This brings your code and design closer together. If something changes in either the code or the design, it can be updated very quickly.  
For example, if you change the value of `spacing-xs`, that change will automatically be reflected throughout your Figma design wherever that variable is used.

#### How to Create a Variable

![Image](https://github.com/user-attachments/assets/89d428d3-5636-4c8d-b99e-80fcc5f22a00)

The variable settings can be found in the **right-hand side panel**.

![Image](https://github.com/user-attachments/assets/bd51a157-ccfc-452a-9e33-22a307f691aa)  
At the bottom, you can choose to add a variable as a **color**, **number**, **string**, or **boolean**.

#### Collections

![Image](https://github.com/user-attachments/assets/b7eaef19-d3ef-4a4c-98b4-01c73283a47c)  
You can create multiple **collections** to keep things organized.

#### Scope

![Image](https://github.com/user-attachments/assets/e08477c4-9430-4f1d-aa88-2ed5bda83941)  
You can also **scope variables**, meaning you can define **which properties** a variable should or should not appear in!  
The example above shows a `border-radius` variable scoped so that it only appears in the **corner radius** property.

#### Applying Variables

![Image](https://github.com/user-attachments/assets/ad0323af-ac33-44f1-989a-b758a789e547)

![Image](https://github.com/user-attachments/assets/0d28c66d-f2f8-4a2a-bd2c-8f0b2bd43ad0)

You can apply a variable by clicking the **dropdown menu** of a property and then pressing the **hexagon icon**.  
For some properties, you need to open a dropdown menu first, while others show the hexagon icon right away.

Once you click the icon, the variables are displayed in the order of the collections you’ve created.  
> ⚠️ **Note:** If a property has a variable assigned to it, this is indicated by a **darker background**.

#### Styles

In addition to variables, Figma also has **styles**.  
Styles can be applied in the form of:

- **Text**
- **Color**
- **Effect**
- **Layout grid**

You can see styles in the **right-hand panel**.

Styles are different from variables.  
A **style** can store all of a property’s attributes, while a **variable** only holds one value.

> 💡 **Tip:** You can also **add variables to a style**.  
For example, you can store `font-size` as a **number** or `font-family` as a **string** in a variable, and then apply that to a **text style**. This gives the same feel as using `global.css`.

![Image](https://github.com/user-attachments/assets/3313dd3b-8ee6-497b-bc6a-6e11592ea761)  
^^ This is an example of how styles can be applied. The colors shown here follow the **CSS convention using HSL values**.

### Different pages for content, components, inspiration
![Image](https://github.com/user-attachments/assets/22434795-8d5c-4619-b7d5-1a72574b221e)

It might be useful to place the **content**, **components**, and **inspiration** on separate pages, so everything isn’t in one single file.  
This helps keep things more organized, since the website content and components are quite distinct from each other.

Below is an example of what can be included on each of these pages:

### Content:
This is where the design and wireflow of the website will be placed.  
The components created on the components page can be added here through the assets library.

### Components:
This is where all components used on the content (website) page are stored.  
It might also be helpful to structure them following **Atomic Design** principles with clear section headers.  
This brings the Figma design and code closer together, improving clarity and making the development phase easier.

### Inspiration:
All brainstorming ideas, cool websites, and moodboards can go here.  
It may also be useful to include wireframe sketches here—but make sure to clearly label which iteration they belong to, using a title and/or date.

