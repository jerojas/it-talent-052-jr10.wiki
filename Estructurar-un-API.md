JSON Web Tokens
https://jwt.io/

Para instalar la gema Knock para autenticación 

https://github.com/nsarno/knock

En routes colocar resources que crea todos los verbos de http

Namespaces

namespace :api do
namespace :v1 do
resources :locations do
resoruces :recordings
end
end

Los controladores debe estar bajo api/v1/controlador 

LA clase se debe llamar api::v1::LocationController 

Json builder

Las vistas deben estar bajo api/v1/locations/vista 

show.json.builder


Admite peticiones de cualquier origen 
rack-cors
https://github.com/cyu/rack-cors

Despues de meter una gema nueva se debe hacer bundle install 






