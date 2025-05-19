## Figma
### Variables in Figma

In Figma, you can add variables to your project in the form of a **color**, **number**, **string**, or **boolean**.

I thought it would be helpful to align these variables with the CSS properties defined in the `:root` of your `global.css` file. Examples include: **spacings**, **page-padding**, **border-radius**, etc.  
This brings your code and design closer together. If something changes in either the code or the design, it can be updated very quickly.  
For example, if you change the value of `spacing-xs`, that change will automatically be reflected throughout your Figma design wherever that variable is used.

## How to Create a Variable

![Image](https://github.com/user-attachments/assets/89d428d3-5636-4c8d-b99e-80fcc5f22a00)

The variable settings can be found in the **right-hand side panel**.

![Image](https://github.com/user-attachments/assets/bd51a157-ccfc-452a-9e33-22a307f691aa)  
At the bottom, you can choose to add a variable as a **color**, **number**, **string**, or **boolean**.

### Collections

![Image](https://github.com/user-attachments/assets/b7eaef19-d3ef-4a4c-98b4-01c73283a47c)  
You can create multiple **collections** to keep things organized.

### Scope

![Image](https://github.com/user-attachments/assets/e08477c4-9430-4f1d-aa88-2ed5bda83941)  
You can also **scope variables**, meaning you can define **which properties** a variable should or should not appear in!  
The example above shows a `border-radius` variable scoped so that it only appears in the **corner radius** property.

### Applying Variables

![Image](https://github.com/user-attachments/assets/ad0323af-ac33-44f1-989a-b758a789e547)

![Image](https://github.com/user-attachments/assets/0d28c66d-f2f8-4a2a-bd2c-8f0b2bd43ad0)

You can apply a variable by clicking the **dropdown menu** of a property and then pressing the **hexagon icon**.  
For some properties, you need to open a dropdown menu first, while others show the hexagon icon right away.

Once you click the icon, the variables are displayed in the order of the collections you’ve created.  
> ⚠️ **Note:** If a property has a variable assigned to it, this is indicated by a **darker background**.

## Styles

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
