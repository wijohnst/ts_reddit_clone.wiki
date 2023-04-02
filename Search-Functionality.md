# Search Functionality

This page outlines the details for search functionality in the application. 

![search_demo](https://user-images.githubusercontent.com/12022922/229360528-33e1ebb9-174c-4592-a5b9-d085a3a03160.gif)

_Screen capture, demo of the original search functionality from `Reddit.com`_

## Top-Level Component

`Search` is the top-level component that will handle rendering sub-components related to search functionality. This component will also handle any business logic related to searching, such as querying data and filtering search results. 

## Sub-Components

These are the sub-components that make up the overall `Search` component. 

### `SearchBar`

<img width="1171" alt="Screenshot 2023-04-02 at 10 47 09 AM" src="https://user-images.githubusercontent.com/12022922/229360323-42d45f17-5fac-4408-9dc1-1f01e364e3a6.png">

_Image, `SearchBar` designs in various states_

A stylized text input that accepts and returns a `searchString`.

### `SearchPreviewList` 

A stylized container of dynamically rendered `SearchPreviewItem` list elements.

#### `SearchPreviewItem`

<img width="1303" alt="Screenshot 2023-04-02 at 11 18 41 AM" src="https://user-images.githubusercontent.com/12022922/229362268-647ad60b-c03b-4167-8030-dd50f81781f9.png">

_`SearchPreviewItem` Designs_

The `SearchPreviewItem` should return an `<li>` element.


