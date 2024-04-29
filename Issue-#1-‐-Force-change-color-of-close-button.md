# Issue description & Requirements 

The issue concerns the inability of the close button component in Bootstrap, coming from the class `.btn-close`, to adapt to its background. 

Specifically, when the website is set to dark mode using the attribute `data-bs-theme=”dark” `, the close button inherits a value that results in undesired visual blending. This issue is exemplified when the close button is placed within a parent element with a lighter background, such as the `.bg-warning` class, causing contrast issues. 

The close button has an attribute data-bs-theme=”light” but the body (which is the parent element in this case) has the data-bs-theme=”dark”, which applies this filter: 

<img width="524" alt="image" src="https://github.com/MaryJaneLV/bootstrap/assets/74019056/dab01b2c-0665-429d-a92d-83dfb6cfffd9">

And the colors of the button are inverted, making it look like this:

<img width="260" alt="image" src="https://github.com/MaryJaneLV/bootstrap/assets/74019056/e88e9f93-364e-40c0-8b86-41f1fdcb6a6a">

Which is fine, until you add to the immediate parent component of the button a different background color, like a bg-warning, making the button look like this:

<img width="310" alt="image" src="https://github.com/MaryJaneLV/bootstrap/assets/74019056/e3b68c4f-5a40-454a-9f02-8364abe5c013">

# Changes to the source code files 

The fix was applied to the code file _close.scss which is located in the scss folder.

<img width="540" alt="image" src="https://github.com/MaryJaneLV/bootstrap/assets/74019056/16c4293c-60a6-4fd8-a72c-4be52dfca70b">

We added logic to the css file where if you set the data-bs-theme="light" to the button itself, it will not apply the filter that makes the button adjust its color according to the selected theme.

The `.bg-warning` class assigns an orange background color to the element:

<img width="781" alt="image" src="https://github.com/MaryJaneLV/bootstrap/assets/74019056/335230b4-ebcc-4bbd-9f6c-a36888a77f53">

It blends with the background, however the theme is still dark. 
In order to fix this, we added logic where if the button has an attribute data-bs-theme="light", it will not apply the filter property:

<img width="785" alt="image" src="https://github.com/MaryJaneLV/bootstrap/assets/74019056/7ad1af13-06dc-4d98-ad18-bd685116ca90">

So, the result was the desired one: 

<img width="322" alt="image" src="https://github.com/MaryJaneLV/bootstrap/assets/74019056/2c16c507-8795-4db9-9376-5913c489b26b">

# Design of the fix
Our journey towards designing and implementing this solution began with the discovery of a recurring issue: the close button component in Bootstrap always adapted its color effectively to the background of its parent element without the ability to force a different mode color on it. This inconsistency led to poor visibility and compromised user experience. 

In order to solve this issue, we came up with a concept of leveraging the `data-bs-theme` attribute to allow control over the close button behavior.

We introduced the logic into the CSS file that would enable developers to specify the desired color adaptation behavior directly on the button element using that attribute. By allowing them to set `data-bs-theme = “light” on the button, we aimed to override the default filter application when necessary, resulting in consistent visibility and contrast. 

## UML Use Case

In this diagram, we have the following use cases:

<img width="297" alt="image" src="https://github.com/MaryJaneLV/bootstrap/assets/74019056/a9e31668-4b2a-442d-a625-ccfe6ac32fe4">

### Adapt Close Button Color

**Description**: Enable the close button component in Bootstrap to dynamically adjust color based on the background color of its parent.

**Actors**: Web Developer

**Preconditions**: None

**Post-conditions**: The close button adapts color to maintain contrast and visibility.

**Main Flow**: 

Web Developer configures Bootstrap to enable close button color adaptation. 
When the website is in dark mode (data-bs-theme = “dark”), the close button within a parent element with a lighter background color should be able to be forced to switch to a different theme color.
The close button can be forced to switch its color, despite the background of its parent element. 

**Alternative Flow**: None

	2. Set ` data-bs-theme ` attribute

**Description**: Allow developers to specify the color adaptation behavior of the close button by setting the data-bs-theme attribute.

**Actors**: Web Developer

**Preconditions**: None

**Post-conditions**: The data-bs-theme attribute is applied to the close button, influencing its color adaptation behavior. 

**Main Flow**:

Web Developer sets the data-bs-theme` attribute to “light” on the close button. 
The close button ignores color adaptation and maintains its color, ensuring consistency and contrast.

**Alternative Flow**: None

After the problem was successfully fixed, we created a pull request ([PR1](https://github.com/MaryJaneLV/bootstrap/pull/1)) which will hopefully be reviewed and merged soon.

