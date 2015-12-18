Dependendo da _tag_ que você fizer o _checkout_, você pode precisar fazer alguns preparativos tanto para executar o _backend_ como o _frontend_.

> Se você quiser guardar as suas próprias alterações ao código ou executar o aplicativo no [[heroku|11.0.0-Instalar-o-aplicativo-no-Heroku]], você precisa fazer `fork` deste repositório.

Confira que o seu sistema satisfaz cumpre os [requisitos](https://github.com/ruisalgado/ember2-workshop-pt#prerequisites).

Instruções para todas as _tags_:
* `git clone https://github.com/ruisalgado/ember2-workshop-pt`
* `cd ember2-workshop-pt`
* `git checkout <tag>` (`git tag` para listagem de _tags_ disponíveis)
* `cd frontend`
* `npm install`
* `bower install`
* `ember server`

Para tag 6.x.x e superiores:
* `cd ember2-workshop-pt/backend`
* `bundle install`
* `bundle exec rake db:reset`
* `bundle exec rails s`
* Para iniciar o servidor para o _frontend_: `ember server --proxy=http://localhost:3000`

Para testar o aplicativo:
* Visite [http://localhost:4200](http://localhost:4200)

Se a página carregar, então você está pronto.
