# Issue description & Requirements 

The issue concerns the absence of the object-position property for images within the Bootstrap framework. 

Currently, only the object-fit property is available in utilities. The proposal suggests adding various object-position classes to control the positioning of images, such as center, top left, top right, top center, bottom left, bottom right, and bottom center. These classes aim to provide developers with more flexibility in positioning images within their projects.


Basically, bootstrap has classes that you can add to elements and they automatically apply styles. Since not all styles are added, this task asks to add the object-position classes. 

Example:

<img width="473" alt="Screenshot 2024-04-28 at 23 06 37" src="https://github.com/MaryJaneLV/bootstrap/assets/91564973/cb3cc97c-5653-4bcd-97f9-d73373742316">

We have this image element:

<img width="329" alt="Screenshot 2024-04-28 at 23 07 27" src="https://github.com/MaryJaneLV/bootstrap/assets/91564973/dc1937b9-0de4-4a47-b022-834d80a9b314">

Its container is bigger than the image itself, for specifying where the image position should be, we can use the object-position property. 

Traditionally you would add some class to this image and then specify the styles for that class in the css file.

# Changes to the source code files 

The fix was applied to the code file `scss/_utilities.scss` and the modifications can be seen here:

<img width="758" alt="Screenshot 2024-04-29 at 12 21 04" src="https://github.com/MaryJaneLV/bootstrap/assets/91564973/04194f40-2cc1-4ae5-9403-2937f2f698e7">


These changes define the object-position utility class, enabling developers to control the positioning of images with greater precision. The object-position property is now responsive and compatible with printing, allowing for consistent display across various devices and media types. Additionally, a set of predefined values has been specified, including options for center, top left, top right, top center, bottom left, bottom right, and bottom center positioning.

<img width="369" alt="Screenshot 2024-04-28 at 23 09 35" src="https://github.com/MaryJaneLV/bootstrap/assets/91564973/2b151198-e3f5-4339-bc60-6f14577da576">


The property is added to utilities and specifies the desired values to support. 
Now, in order to put the image in a specific place, all we have to do is add it an object-position class.

<img width="552" alt="Screenshot 2024-04-28 at 23 10 26" src="https://github.com/MaryJaneLV/bootstrap/assets/91564973/6a97c936-22e0-4a5f-a71b-b4261f04c5f5">

Now the object-position property is applied.

<img width="324" alt="Screenshot 2024-04-28 at 23 11 14" src="https://github.com/MaryJaneLV/bootstrap/assets/91564973/d5c5454d-cd20-404e-9a7e-156ac8fc3a0e">

<img width="409" alt="Screenshot 2024-04-28 at 23 11 31" src="https://github.com/MaryJaneLV/bootstrap/assets/91564973/10dcab42-b513-4c9d-96cf-1a0e5a37ff6b">

# Design of the fix

The design of the fix for the object-position issue involved a creative approach to address the absence of support for the object-position property within Bootstrap's utility classes.

Our journey to design the fix for the object-position issue began with a deep dive into understanding the problem and its potential impact on developers using Bootstrap. We recognized the need to provide a solution that not only addressed the immediate issue but also aligned with Bootstrap's design philosophy of simplicity and flexibility.

Inspired by the proposal provided by the community member, we saw an opportunity to introduce a new set of utility classes specifically tailored to handle image positioning. Leveraging Bootstrap's modular architecture, we set out to define a concise yet comprehensive set of utility classes that would enable developers to control the position of images with ease.

<img width="597" alt="Screenshot 2024-04-28 at 22 59 51" src="https://github.com/MaryJaneLV/bootstrap/assets/91564973/bd8f0242-119d-4e03-9f4f-c159fb6af813">

In this use case diagram, we have the following use cases:

**1. Position Image Centrally:**

**Description**: Allows developers to position an image at the center of its container.

**Actors**: Developer

**Preconditions**: None

**Postconditions**: The image is centered within its container.

**Main Flow:**

1. Developer applies the `.object-position-center` utility class to the image.

2. The image is positioned at the center of its container.

**Alternate Flows:** None

**2. Position Image at Specific Corner:**

**Description**: Enables developers to position an image at a specific corner of its container.

**Actors**: Developer

**Preconditions**: None

**Postconditions**: The image is positioned at the specified corner of its container.

**Main Flow:**

1. Developer applies one of the predefined utility classes (object-position-top-left, object-position-top-right, object-position-bottom-left, object-position-bottom-right) to the image.
2. The image is positioned at the specified corner of its container.

**Alternate Flows**: None

**3. Position Image Vertically:**

**Description**: Allows developers to position an image at the top, bottom, or center vertically within its container.

**Actors**: Developer

**Preconditions**: None

**Postconditions**: The image is positioned at the specified vertical alignment within its container.

**Main Flow:**

1. Developer applies one of the predefined utility classes (object-position-top-center, object-position-bottom-center) to the image.

2. The image is positioned at the specified vertical alignment within its container.

**Alternate Flows:** None

# Conclusion

Moving forward, we remain committed to fostering an open and collaborative development process, where community feedback and contributions continue to drive the evolution of Bootstrap as a leading front-end framework.

A pull request was created in the forked repository [PR2](https://github.com/MaryJaneLV/bootstrap/pull/2) as well as in the original one [#39930](https://github.com/twbs/bootstrap/pull/39930)