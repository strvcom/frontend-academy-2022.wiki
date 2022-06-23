> Speaker: [Konstantin Lebedev](https://konstantinlebedev.com)

## Resources

* [Pull Request](https://github.com/strvcom/frontend-academy-2022/pull/15)
* [Recording](https://drive.google.com/file/d/1nDWsu9-s2CIUGHiiKfoBQ8okgP5TLk3b/view?usp=sharing) (Google Drive)
* [Slides](https://docs.google.com/presentation/d/1JLiXt1RlHz92GseknNms18-Va0eLH3ThEQ1uZhjw4_0/edit?usp=sharing) (Google Slides)
* [Slides](https://drive.google.com/file/d/1zEN0VvsBMxI5T_p5LQMWypes9oAjzuan/view?usp=sharing) (PDF)

## Lesson notes

As your application grows, the ability to share state amongst different components in your application will inevitably become an issue. In some cases _prop-drilling_ (lifting the state up to the closest common parent and then passing it down as props) can be fine, but if it makes your components less reusable and more tightly coupled to their position within a component tree, then you may want to start using a global state management library or React's own Context API.

## Two types of state

When dealing with global state, it's important to make a distinction between **UI state** and **async state** as they pose slightly different requirements and can be solved using different methods.

- **Application/UI state** - exists only on the client, the client owns the data
- **Async state** - persisted remotely, implies shared ownership, can become out of date

For dealing with UI state, we recommend using Context API (for applications with little state) or a state management library like Redux, Zustand, Jotai, etc. (for applications that have big and complex UI state)

For dealing with async state, we recommend using React-query for REST APIs and Apollo Client for GraphQL.

