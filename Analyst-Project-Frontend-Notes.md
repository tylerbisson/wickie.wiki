The goal of this document is to provide some reading material that clarifies choices made on the frontend. This is to help on-boarding and serve as a memory refresher for developers as the project continues. 

## Create React App
This project was bootstrapped with Create React App. Its important to understand [what Create React App is for and what it contains. ](https://blog.logrocket.com/getting-started-with-create-react-app-d93147444a27/). Because so many decisions are made for you with Create React App, its worth consulting the [documentation ](https://create-react-app.dev/) to ensure you are not "reinventing the wheel", e.g. check if Create React App expects certain environmental file names before creating them. 

## State Management with Reacts Context Hook 
To keep up with current trends and to avoid over-engineering, we decided to avoid Redux for state management, which was long fairly standard in react apps, in favor of the React useContext hook. [This two part article](https://academind.com/learn/react/redux-vs-context-api/) explains the differences and use cases between Redux and the Context hook. This choice is still somewhat controversial, so its good to read [counterarguments. ](https://blog.theodo.com/2019/07/how-i-ruined-my-application-performances-by-using-react-context-instead-of-redux/) It is possible there could come a time in this project where we feel we have to refactor to use Redux if the Context hook doesn't cut it. 

## Absolute Imports 
We import using absolute paths in this project. This prevents bugs from arising when folders are inevitably relocated. [This thread](https://github.com/facebook/create-react-app/issues/2188) on an issue tied Create React App's repo explains how to achieve absolute imports in Create React App. [This stack overflow post](https://stackoverflow.com/questions/50234858/how-to-change-eslint-settings-to-understand-absolute-import) explains how to configure eslint to allow absolute imports. 

## Testing Strategy 
For all the available material about how to test react apps, few focus on _what_ to test. [This article ](https://kentcdodds.com/blog/how-to-know-what-to-test) is an exception. Its author is the creator of React Testing Library, which we have chosen to use for unit and integration testing. Here's [another article ](https://kentcdodds.com/blog/introducing-the-react-testing-library) that explains the advantages it has over something like Enzyme. Also, its worth noting that the react team recommends its use with [Create React App](https://create-react-app.dev/docs/running-tests/) and [React](https://reactjs.org/docs/testing.html) more generally. 

## CSS Modules 
There are a number of ways that developers style react components and CSS Modules are a popular option we decided to use for this project. [This is an article](https://www.javascriptstuff.com/what-are-css-modules/) about how they work. We decided to use this over CSS in JS, which is recommended for Office UI Fabric. There are [lots of issues and misconceptions ](https://medium.com/@gajus/stop-using-css-in-javascript-for-web-development-fa32fb873dcc) about CSS in JS that we decided to avoid. 

## Frontend Testing ADR

6. Frontend Testing
Date: 03/13/2020

Status
Accepted

Context
Efficiently testing an applications front-end requires striking a balance between confidence in a solution and the cost of developing said tests. Strategies for this testing are commonly depicted as a pyramid with unit testing on the bottom, integration testing in the middle, and end-to-end testing on the top. Kent C. Dodds a software developer and teacher modified this pyramid metaphor for react application testing into what he calls a "trophy"(https://twitter.com/kentcdodds/status/960723172591992832 ). The notion is that the pedestal of the trophy is static code analysis, the bottom of the trophy's cup is unit testing, the middle of the trophy's cup is integration testing, and the peak of the trophy's cup is end-to-end testing. The integration testing section of the cup is the largest because its where he feels a developer gets the greatest "bang for their buck."

Decision
We will generally follow this "trophy" pattern for testing:

Static Code Analysis: Use ESLint with popular AirBnB style guide
Unit Tests: Use Jest test runner with React Testing Library (not pure unit test where every dependency is mocked)
Integration Tests: Use Jest with React Testing Library, API calls will be mocked out
End-to-end Tests: Use Playwright
Consequences
ReactJS Cons:

Static Code Analysis with ESLint and AirBnB Style - Pros: - Very standard - Configurable - Cons: - Can be strict and lead to exception comments in code

Unit Tests with Jest and React Testing Library: - Pros: - Jest is very standard - The create react app team recommends using React Testing Library as an alternative to Enzyme, which they also recommend - Unit tests are be based on the way end users interact with components - React Testing Library prevents testing implementation which is fragile - React Testing Library prevents excessive test maintenence after component refactoring

- Cons: 
    - Can be a waste of time if really testing library or language functionality 
    - Not a purist unit test where every dependency is mocked such as in Enzyme 
Integration Tests with Jest: - Pros: - Jest is very standard - Highest return for effort in terms of developer confidence - The create react app team recommends using React Testing Library as an alternative to Enzyme, which they also recommend - Integration tests are be based on the way end users interact with components - React Testing Libary prevents testing implementation which is fragile - React Testing Library prevents excessive test maintenance after component refactoring

- Cons: 
    - Can be time consuming to write 
End-to-end Tests with Playwright - Pros: - Maintained by Microsoft - More configurable than Cypress - Cross browser support - Cons: - Relatively new despite team migration from Google's Puppeteer - Not as user friendly as Cypress