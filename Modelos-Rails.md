Crear las inflections

C:\Users\Administrador\Documents\JEOVANY\GIT\it-talent-052-jr10\Actividades\Ruby on Rails\App\config\initializers\inflections.rb

ActiveSupport::Inflector.inflections(:en) do |inflect|
    inflect.irregular 'localidad', 'localides'
    inflect.irregular 'universidad', 'universidades'
    inflect.irregular 'universidad_localidad', 'universidad_localidades'
    inflect.irregular 'Localidad', 'Localides'
    inflect.irregular 'Universidad', 'Universidades'
    inflect.irregular 'Universidad_Localidad', 'Universidad_Localidades'
    
    
    end


Crear datos en la base de datos por defecto 

C:\Users\Administrador\Documents\JEOVANY\GIT\it-talent-052-jr10\Actividades\Ruby on Rails\App\db\seeds.rb

Universidad.create[{}]


rails db:seed


Para instalar una gema se debe eliminar gemfile.lock 

ir a aplication.js 

colocar 

requiere jquery3 



