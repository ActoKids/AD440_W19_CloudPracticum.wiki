Created a file for the Notfound page. When a user goes to a page that doesn't exist they will get a 404 error
- Put the markdown inside of container div and provided links to go back to home page 

> import React from 'react';
> import { Link } from 'react-router-dom';

> // This view will the searched page doesn't exist
> > `const NotFound = () => {`
> >   `return (`
> >     `<div className="container">`
> >       `<div className="not-found-view">`
> >         `<h4>404 - Page not found</h4>`
> >         `<p>Don’t worry, we’ll help you get where you need to go. Try searching again or <Link to="/">go back to home</Link>.</p>`
> >       `</div>`
> >     `</div>`
> >   `)`
> > `};`
> > `export default NotFound;