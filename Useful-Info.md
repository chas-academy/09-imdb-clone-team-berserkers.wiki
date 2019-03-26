<h2>Gitignore contents:</h2>
``/node_module
/public/hot
/public/storage
/storage/*.key 
public/vendor
/vendor
.env
.phpunit.result.cache
.env.example
.gitattributes
.editorconfig
Homestead.json
Homestead.yaml
npm-debug.log
yarn-error.log
.gitignore`

<h2>Get started with SCSS</h2>
We are currently running with a singular SCSS stylesheet (resources/sass/style.scss) that compiles into a CSS stylesheet (public/css/style.css). If you make changes to the scss file make sure to add a comment indicating which view/blade the rule applies to. Once you've made your change just run the "npm run dev" command to compile it.