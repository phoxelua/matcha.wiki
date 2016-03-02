## Setup

1. `mkvirtualenv bettermint -p python3` 
2. `./bootstrap.sh`

## Running server locally

Flask web server: `./manage.py runserver`

Webpack server: `./manage.py webpack`

## Useful commands

### Debugging

Run ipython w/ preloaded modules: `./manage.py shell` (incomplete, done when db configured)

### Linter

Manually running linter: `pre-commit run --all-files` 

Configure linter to run before push: `pre-commit install --hook-type pre-push`


## Style Guides

- [React/JSX](https://github.com/airbnb/javascript/tree/master/react)
- [CSS/SASS](https://github.com/airbnb/css)
- [BEM Syntax for HTML Classes](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)

## React
- https://github.com/petehunt/react-howto