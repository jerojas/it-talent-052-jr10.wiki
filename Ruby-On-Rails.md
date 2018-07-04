Correr el servidor Rails

Crear nuevo proyecto es Rails
rails new CRUD_USUARIOS -d postgresql 



bin/rails server
rails server 

Generar un controllador en Rails 

rails generate controller welcome index 

Generar un modelo 

rails generate model {nombre}

Ver las rutas 

bin/rails routes
rails routes

Generar un CRUD automaticamente 
rails generate scaffold Elementos game:string score:integer
rails db:migrate



Credenciales PostgreSQL
usuario: root 
contraseña: sistemas 

Base de datos: db_usuario
  #pool: 5
 # username: postgres
 # password: sistemas
 # host: locahost
  #port: 5432


añadir atributos a una tabla en migrate rails

add_column :autors, :name, :string
add_column :autors, :last_name, :string

Rails console 

a = Autor.new
a.nombre = 'Pedro'
a.apellidos = 'Perez'
a.save 









