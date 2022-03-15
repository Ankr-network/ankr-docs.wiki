
This page explains how to add a new page to the docs as well as how to add a group of related pages.

# Add a new page

## Create a new page

1. Create a new markdown file e.g. crypto-nights.md

2. Add YAML front matter to the file as follows: 

The **title** is what is displayed in the sidebar. 
The **id** is a unique identifier for the page that is used to locate your file for the Sidebar.

For Example:

```
---
title: Crypto Nights
id: crypto-nights
---
```

## Adding your page to the Sidebar

`Sidebars.js` is the file that creates the side navigation for sections on the site. It lives at the root of the project. The Sidebar is a hierarchy of categories, doc links, and other hyperlinks.

![sidebars.js](https://imgur.com/m4xtbrt)

The Sidebar items we use are of the following types:

Doc: link to a doc page
Link: link to any internal or external page
Category: creates a dropdown of sidebar items

1. Here is a very simple sidebar item with only one 'doc' item. 

- **aboutSidebar** is the name of this Sidebar.
- **type** It is a 'doc' type. This means that it links to a single doc in markdown format.  
- **id** The 'id' is as specified in the YAML front matter of the markdown file. Because the docs are in folders organized by categories, we need to add the name of the folder that is inside the docs folder. In this case 'About'. 

```
aboutSidebar: [
    {
      type: 'doc',
      id: 'About/about-ankr',
      label: '⚓️ About Ankr',
    },
    ],
```

You can see how this looks here https://www.ankr.com/docs/About/

2. Here is how to add a dropdown of related items

So let's assume you've got a bunch of related information. In the example below, the content all relates to Build. Within Build, are several subfolders. 

As before, buildSidebar is the sidebar specifically for Build products. 

N.B. Rather than have one long sidebar with all the content for the whole docs, there are several sidebars for key sections to aid cognitive load. 

1. 'Build' is what is displayed in the Sidebar at the top of the hierarchy.

2. The extract below shows 2 category types - Concepts and Get Started

3. The Concepts category currently has one markdown file contained inside the Concepts folder of the docs. 

- label - this is what is displayed in the sidebar
- items - these are navigated to within the 'Docs' folder and the individual file is navigated to via it's unique ID. 
- generated index - this generates blocks from which the pages can be selected.  

Here is an example based on the actual sidebar for Build. You can see what it looks like here: https://www.ankr.com/docs/category/get-started

```
   buildSidebar: {
  'Build': [
    {
        type: 'category',
        label: 'Concepts',
        link: {
          type: 'generated-index',
        },
        items: [
          'Build/Concepts/build-concepts'
        ]
    },
    {
        type: 'category',
        label: 'Get Started',
        link: {
          type: 'generated-index',
        },
        items: [
          'Build/Get-Started/build-start',
          'Build/Get-Started/pricing',
        ],
      },
```





