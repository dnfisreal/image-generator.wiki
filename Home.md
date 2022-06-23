# Image Generator
This is a decentralized application to generate images based on some templates and your own choices of content. 

This page is the design document for the image generator application. 

## Introduction
We plan to provide two interfaces for this generator and implement them with React and Nodejs.
* Web interface: Implement a playground to create and download the images. Users can select given templates or create new templates to generate their images as jpg files.
* Online service interface: Implement a service to directly get the images using URLs. Users can put corresponding URLs in their files to display the images, such as badges in the README file.

## Web Interface Design
### Basic Features
1. The main and theme page
* The main page consists of several themes for users to choose from. Themes contain "Education", "Technology", "Entertainment", "Finance", and "Environment". Click on one theme will jump to another page to show users all the templates for that theme. 
* Each theme page consists of 6 templates we offer to users. Once users click on one template, the application will record its template id and then go to the specific playground page for users to modify the template. 
2. The playground page
* On the playground page, the left part displays a region where users can add text to the template. They can change the position, size, font type, and color of the text as well. If the template contains a small image on it, users can also change the size and position of the small image in this region. Some default values are already shown in their corresponding boxes. The rest of the page displays the template so that users can preview their changes. 
3. The preview region
* In the preview region, there are two boxes for users to type in their desired width and height of the image. Default values are already shown in the boxes. After finishing the modifications and typing in those two numbers, users can click "Preview" to see what their images look like.
4. The download and get URL region
* Below the modification and preview region, there are two buttons displaying "Download" and "Get the URL". Users can either choose to Download the image to their disks or get the URL of the image for further uses via the online service interface. Clicking "Download" will download the image to users' disks. Clicking "Get the URL" will display the URL for this image under those two buttons. 

_Note: Since the URL feature is related to the second interface, it may count as an advanced feature when doing the implementation._

### Implementation Details
1. The main and theme page
* The main page contains an instruction to tell users to choose a theme. Themes' names are written on buttons and once users click them, `onClick` will make it jump to the page showing templates. So each theme should be a component in React.
* The theme pages contains an instruction to tell users to choose a template. Then each theme page contains 6 templates displayed as images using `<img>`. Under each template, there is a button "Select" and once users click any button, `onClick` will make it jump to the page showing the playground. 
* Every template has a unique id and there is a variable to keep track of the id users choose. So once users choose one template, this variable will be updated. 
2. Things related to the text
* For each parameter related to the text, there is a corresponding `useState` hook to keep track of its value.
* The text will be a component and receive props including all the parameters. Most of them will then be used in inline styles.
3. The playground page
* For the left part of the playground page, there is a text input box to catch the content and the default text will be "welcome". The onChange function calls the corresponding function in `useState` to change the content. 
* There are two input boxes to control the position of the text and the default values will be `top: 50%` and `left: 50%`. The onChange function calls the corresponding function in `useState` to change the position.
* There is a dropdown menu for users to select the font type of the text and the default choice will be Arial. The onChange function calls the corresponding function in `useState` to change the font type. May need to import the `react-select` library.
* There is an input box to control the size of the text and the default values will vary depending on what the template is. The onChange function calls the corresponding function in `useState` to change the text size.
* There is a color picker to control the color of the text and the default choice will be black. Import the `react-color` library to implement this picker, such as the `onChangeComplete` function.
4. Things related to the small image
* There is a variable for each template denoting whether this template has a small image on it or not. If the above variable is `True`, add some hooks to keep track of the size and position of the small image.
* For the size of the small image, there are two input boxes representing its width and height respectively. The default values will vary depending on the template. The onChange function calls the corresponding function in `useState` to change the image size.
* For the position of the small image, there are also two input boxes similar to the ones controlling the text position.
5. The preview region
* The preview region contains a button and two input boxes. 
* The two input boxes control the width and height of the whole template respectively. The default values will vary depending on the template. The onChange function calls the corresponding function in `useState` to change the template size.
* The button displays "Preview" and once users click on it, `onClick` will show what the template looks like currently. 
* Since the parameters of the template, text, and the small image are used as inline styles, import the `use-react-screenshot` library to take the screenshot of the whole template and display it in the preview region.
6. The download and get URL region
* One button displays "Download" and once users click on it, `onClick` will download the current template to the users' disk. The download function will be imported from the `use-react-screenshot` library.
* The other button displays "Get the URL" and once users click on it, `onClick` will generate the URL for this image by putting the blocklet address, template id recorded before, and all the parameters related to the text, the small image, and the whole template in order. 
* Note that if the values are default ones, the generated URL will not include them. 

_Note: The details for generating this URL will be determined based on the second interface._

### Preview of Pages
![Main page](https://i.ibb.co/TLMhF6q/IMG-0637.jpg)
![Theme page](https://i.ibb.co/yVxH0Cr/IMG-0638.jpg)
![Playground page](https://i.ibb.co/GkHL1kB/IMG-0639.jpg)

### Advanced Features
1. Things related to users' experience
* On the main page, besides several themes, add a button "Upload" so that users can upload their own templates to get started.
* After uploading, it will jump to the playground page as before.
* On the playground page, add a button "Add an image above" so that users can add small images to their templates. 
2. Things related to the development and the second interface
* Use React server-side-rendering so that images are generated on the server. 
* If users choose to get the URL, generate those images, especially the new templates created by users, on the server and put them into the cache. As a result, the next time when users use the URL, the server doesn't need to generate it again.

