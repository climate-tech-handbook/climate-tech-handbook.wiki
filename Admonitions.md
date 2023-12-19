Here's  a quick breakdown of how to make a new custom admonition type.

* Inside of docusaurus.config.js, add the new admonition type name to this array. This will be the word you use to call the admonition.

* Inside of src/theme/Admonition/styles.module.css, define the custom css for the new admonition. You can add css rules to the new admonition class by applying css to a class of the same keyword you added to docusaurus.config.js. So for example, if the keyword I added was "question", css for that would be under .question.

* And finally, the most amount of steps need to be taken inside of the src/theme/Admonition/index.js file. Here's the breakdown:
* Import desired Icon from react-icons package.

* Create a function called keywordIcon() that looks like the image attached.

* Inside of the AdmonitionConfigs, set up a section that looks like the attached image

* and finally, add the last bit to the jsx Admonition function as seen in the image to attach the custom styling rules.