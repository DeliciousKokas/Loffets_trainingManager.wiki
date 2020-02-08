`````docker-compose build --force-rm --no-cache`````
`````docker-compose up --detach`````
`````docker-compose run web rails db:create`````
`````docker-compose run web rails db:migrate`````
`````docker-compose run web rails db:seed`````
`````docker-compose logs -f`````