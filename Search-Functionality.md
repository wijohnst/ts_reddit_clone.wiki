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

### `TrendingSuggestionList` 

A stylized container of dynamically rendered `TrendingSuggestionItem` list elements.This is what is rendered when the `SearchBar` is focused but a search term has not been entered yet.

![suggestion_list_demo](https://user-images.githubusercontent.com/12022922/229498545-ce85bf22-da32-45f2-ada6-0f5b3cafddc5.gif)

_Screen capture, `TrendingSuggestionList` prototype_

#### `TrendingSuggestionItem`

<img width="1191" alt="Screenshot 2023-04-02 at 11 24 34 AM" src="https://user-images.githubusercontent.com/12022922/229362565-333caeb0-ecde-4227-bf14-55e1e4a8ef8f.png">

_`TrendingSuggestionItem` Designs_

The `TrendingSuggestionItem` should return an `<li>` element. The component should be rendered in one of three dynamic state:

1. `Loading`
2. `Default`
3. `Hover`

