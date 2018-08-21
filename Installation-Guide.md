## Setting up dev environment
- git clone `git@github.com:aviabird/angularspree.git`
- cd angularspree
- `yarn install` or `npm i`
- `rename` `config/custom.example` to `config/custom`
- The app has multiple themes that can be enabled by uncommenting the theme import in `src/app/shared/scss/_selected_theme_variables.scss` and `src/app/shared/scss/_themes.scss`.
- Current firebase app has default theme. Where as master branch has custom theme. Try uncommenting the oine you want and comment others.
- `yarn start:dev-ng-spree` to start angularspree dev server on `localhost:4200`

