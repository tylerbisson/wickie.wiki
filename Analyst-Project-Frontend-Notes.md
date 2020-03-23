The goal of this document is to provide some reading material that clarifies choices made on the frontend. This is to help on-boarding and serve as a memory refresher for developers as the project continues. 

## Create React App
This project was bootstrapped with Create React App. Its important to understand [what Create React App is for and what it contains. ](https://blog.logrocket.com/getting-started-with-create-react-app-d93147444a27/). Because so many decisions are made for you with Create React App, its worth consulting the [documentation ](https://create-react-app.dev/) to ensure you are not "reinventing the wheel", e.g. check if Create React App expects certain environmental file names before creating them. 

## Absolute Imports 
We import using absolute paths in this project. This prevents bugs from arising when folders are inevitably relocated. [This thread](https://github.com/facebook/create-react-app/issues/2188) on an issue tied Create React App's repo explains how to achieve absolute imports in Create React App. [This stack overflow post](https://stackoverflow.com/questions/50234858/how-to-change-eslint-settings-to-understand-absolute-import) explains how to configure eslint to allow absolute imports. 

## Testing Strategy 
For all the available material about how to test react apps, few focus on _what_ to test. [This article ](https://kentcdodds.com/blog/how-to-know-what-to-test) is an exception. Its author is the creator of React Testing Library, which we have chosen to use for unit and integration testing. Here's [another article ](https://kentcdodds.com/blog/introducing-the-react-testing-library) that explains the advantages it has over something like Enzyme. Also, its worth noting that the react team recommends its use with [Create React App](https://create-react-app.dev/docs/running-tests/) and [React](https://reactjs.org/docs/testing.html) more generally. 

## State Management with Reacts Context Hook 

## CSS Modules 

## Office UI Fabric 

## MSAL (Microsoft Authentication Library)