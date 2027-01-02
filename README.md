# active-directory-windows-server-lab
## Título
Active Directory – Infrastructure Lab

## Objetivo
Montar una infraestructura de dominio corporativo en un entorno virtualizado y simular tareas reales de un departamento de Soporte IT.

## Tecnologías y herramientas
- Windows Server 2016 como equipo servidor
- Windows 10 como equipo cliente y controlador de dominio
- Active Directory
- PowerShell

## Arquitectura


## Infraestructura del laboratorio
Máquina 1 – Windows Server 2016: 
- Active Directory
- DNS
- GPO

Máquina 2 - Windows 10: 
- Unión al dominio
- Inicio de sesión corporativo
- Aplicación de políticas
- Pruebas de soporte

VirtualBox:
- Red NAT
- Direcciones IP estáticas donde corresponda

## Instalación y pruebas
### 1. Instalación y configuración:
- Instalar Windows Server:
Comenzamos a realizar la instalación de la máquina Windows Server 2016.

<img width="886" height="534" alt="image" src="https://github.com/user-attachments/assets/f53f8b65-8859-444a-bed7-591d91e399b8" />

<img width="886" height="525" alt="image" src="https://github.com/user-attachments/assets/8556ed00-a539-460d-9894-d46429a5690a" />

Podemos observar que el sistema se ha instalado correctamente, y nos aparece el escritorio gráfico y el panel de administrador de servidor.


- Configurar IP estática:

Vamos a realizar la configuración de red del servidor mediante los siguientes parámetros:

<img width="886" height="699" alt="image" src="https://github.com/user-attachments/assets/76379cd9-2399-4983-b220-f403fada9265" />

Configuración – Ethernet – Cambiar opciones del adaptador

<img width="886" height="439" alt="image" src="https://github.com/user-attachments/assets/ee4591e8-7f59-44b5-9214-a3a088c38198" />

Ethernet – Botón derecho Propiedades

<img width="564" height="736" alt="image" src="https://github.com/user-attachments/assets/612dd2b4-3387-448a-a850-e4abde295a8e" />

Protocolo IPv4 – Propiedades

<img width="619" height="708" alt="image" src="https://github.com/user-attachments/assets/95719f9a-874c-4c6b-9d7b-730290c522d4" />

Rellenamos los siguientes parámetros para la configuración de red estática:
IP: 10.0.0.2
Máscara de red: 255.0.0.0
Puerta de enlace: 10.0.0.1
DNS: 8.8.8.8 y 8.8.4.4

Una vez realizada la configuración, vamos a crear una Red NAT en VirtualBox para la máquina servidor.

Menú VirtualBox – Archivo – Herramientas – Red – Redes NAT – Crear

<img width="886" height="219" alt="image" src="https://github.com/user-attachments/assets/7a4d5c4f-78ec-429e-aa88-a86f4c0d424f" />

Nombre: AD-LAB

Prefijo IPv4: 10.0.0.0/24

Aplicamos los cambios y se ha creado la Red NAT correctamente.

Vamos a la Configuración de Red de la máquina servidor: Red – Adaptador 1 – Conectado a: Red NAT, Nombre - AD-LAB. Aceptamos los cambios.

<img width="886" height="517" alt="image" src="https://github.com/user-attachments/assets/4b611fc2-b135-463f-b050-3b8263885a7c" />

Lo siguiente que haremos es comprobar la conectividad de red mediante la consola de comandos y con la orden ping comprobamos que hay conectividad a internet con la puerta de enlace y el DNS.

<img width="886" height="469" alt="image" src="https://github.com/user-attachments/assets/d3f7ef32-b789-4008-afb7-7bb5dbb58cbb" />

El ping funciona correctamente.



- Instalar Active Directory Domain Services:

Comenzaremos con la instalación del servicio de Active Directory.

<img width="886" height="563" alt="image" src="https://github.com/user-attachments/assets/3ea7e21e-9084-4682-9b4f-aafceb8ebdbd" />

Administrador del Servidor – Panel – Seleccionamos la opción 2 de Agregar roles y características

<img width="886" height="634" alt="image" src="https://github.com/user-attachments/assets/0ca04d05-d2b7-4984-8465-b4269630cbd1" />

Aparece el asistente de instalación para agregar roles y características.

<img width="886" height="623" alt="image" src="https://github.com/user-attachments/assets/fa4984a9-f106-45d1-873b-b66320bba798" />

Tipo de instalación – Seleccionamos la instalación basada en características o roles.

<img width="886" height="634" alt="image" src="https://github.com/user-attachments/assets/cc3248d7-3643-40d5-a30a-c7d99e553f5a" />

Seleccionamos el servidor encontrado.

<img width="886" height="634" alt="image" src="https://github.com/user-attachments/assets/ff3d2a70-58b3-4825-a323-cd7e2d6c3d77" />

En roles de servidor seleccionamos 2 casillas: Servicios de dominio de Active Directory y Servidor DNS. Esto servirá para usar controladores de dominio y proporcionar a los usuarios acceso a recursos.

<img width="886" height="630" alt="image" src="https://github.com/user-attachments/assets/36341d99-efe5-4960-b4b0-095c85521124" />

En Características dejamos lo que está seleccionado por defecto.

<img width="886" height="632" alt="image" src="https://github.com/user-attachments/assets/1fdba53b-7a7e-438c-b90d-583d022637f9" />

Instalamos los servicios de dominio de Active Directory.

<img width="886" height="641" alt="image" src="https://github.com/user-attachments/assets/ce21cefd-a070-427c-a574-5a067e1c13f0" />

Instalamos el servidor DNS.

<img width="886" height="633" alt="image" src="https://github.com/user-attachments/assets/e81db209-b979-4fd0-8ded-35ee270cb70b" />

Confirmación de instalación y seleccionamos Instalar.

<img width="886" height="629" alt="image" src="https://github.com/user-attachments/assets/fdf67add-0061-4d0c-b5d5-35264777cbde" />

<img width="886" height="637" alt="image" src="https://github.com/user-attachments/assets/abfc2139-0856-4e73-beda-3de969e5279e" />

Instalación correcta. Lo siguiente será promover el servidor a controlador de dominio.


- Promocionar el servidor a controlador de dominio:

Una vez instalados los roles anteriores, vamos a promocionar el servidor a controlador de dominio mediante el asistente de configuración.

<img width="886" height="654" alt="image" src="https://github.com/user-attachments/assets/d497f444-fe49-43f7-b6b4-d037804bd945" />

<img width="886" height="667" alt="image" src="https://github.com/user-attachments/assets/91195606-6872-4c45-b4bb-1f8d6bfb7a12" />

Seleccionamos la tercera opción: Agregar un nuevo bosque, que nos creará la infraestructura de Active Directory totalmente nueva.
Nombre de dominio: empresa.local

<img width="886" height="655" alt="image" src="https://github.com/user-attachments/assets/677b0cb6-1019-4d95-a49a-12a873f906e3" />

Opciones del controlador de dominio – Nivel funcional el sistema Windows Server 2016 que contendrá el DNS y catálogo global. Escribimos una contraseña.

<img width="886" height="650" alt="image" src="https://github.com/user-attachments/assets/43dae168-04af-4312-ae9c-b8f138505e8d" />

Nombre de dominio NetBIOS: EMPRESA

<img width="886" height="651" alt="image" src="https://github.com/user-attachments/assets/e5dbafdc-c294-4d62-9dd3-ad15f6b3ebc4" />

Rutas de la base de datos de Active Directory

<img width="886" height="655" alt="image" src="https://github.com/user-attachments/assets/26d930ee-2edb-4d23-989e-9738eda944d2" />

Se validan los requisitos previos para la promoción a controlador de dominio.

<img width="886" height="657" alt="image" src="https://github.com/user-attachments/assets/216c3ed5-cf40-4ada-8911-2eb312cf924b" />

Seleccionamos Instalar y el sistema reiniciará cuando finalice la promoción.

<img width="886" height="570" alt="image" src="https://github.com/user-attachments/assets/8c9099b6-73a9-46ef-9e3a-e67a9e7a690c" />

Iniciamos sesión mediante lo siguiente:

Usuario: EMPRESA\Alejandro

Contraseña: xxxx

La promoción de controlador de dominio ha resultado exitosa.

<img width="572" height="227" alt="image" src="https://github.com/user-attachments/assets/6da05a7b-2579-4948-bf95-cc40a2a694a7" />

<img width="886" height="689" alt="image" src="https://github.com/user-attachments/assets/6fca3ada-49ef-43e9-a300-1ac46f63ae22" />

Vamos a iniciar sesión con Administrador.

Usuario: EMPRESA\Administrador

Contraseña: xxxx

<img width="886" height="574" alt="image" src="https://github.com/user-attachments/assets/13f1dfd2-6035-4a73-9c71-7f034af0baa5" />

<img width="886" height="575" alt="image" src="https://github.com/user-attachments/assets/1c3b4844-ed5d-4f9a-861d-5bbe719c29f8" />

Funcionamiento correcto.


### 2. Gestión de usuarios
- Crear usuarios:
Para acceder al menú y poder gestionar usuarios, nos situamos en AD DS – Nombre del servidor – Botón derecho y seleccionamos la opción de Usuarios y equipos de Active Directory.

<img width="886" height="573" alt="image" src="https://github.com/user-attachments/assets/0857f95c-a7bf-4054-bee3-dac225282609" />

<img width="886" height="568" alt="image" src="https://github.com/user-attachments/assets/946625ea-ffc3-44f8-b8cd-ac8832269c57" />

Aparece el menú de Usuarios y equipos de Active Directory con varios elementos: el dominio empresa.local, grupos de seguridad global y local, usuarios existentes…

Vamos a crear usuarios de dos maneras: Una mediante modo gráfico y otra mediante la consola PowerShell por comandos.

<img width="886" height="572" alt="image" src="https://github.com/user-attachments/assets/d9b95861-e75c-4287-ae9a-dd7726ad0c02" />

Creación de usuario en modo gráfico: Users – Botón derecho – Nuevo – Usuario

<img width="680" height="581" alt="image" src="https://github.com/user-attachments/assets/8525768c-41de-4a7a-9f42-891a557734ab" />

Nombre del usuario: Administracion

<img width="683" height="591" alt="image" src="https://github.com/user-attachments/assets/1397c3e2-051a-4ad2-9746-774c63bbd9fa" />

Le creamos la contraseña y siguiente.

<img width="684" height="583" alt="image" src="https://github.com/user-attachments/assets/02aa16de-1690-41c8-ac53-1d39ccd8ecc5" />

<img width="886" height="356" alt="image" src="https://github.com/user-attachments/assets/9cf3d4dd-4365-4ad1-ae3c-1c60dc5bdc10" />

El usuario Administracion se ha creado correctamente.

Ahora vamos a crear otro usuario nuevo mediante PowerShell.

Creación de usuario con PowerShell:
Abrimos la consola de PowerShell.

<img width="886" height="167" alt="image" src="https://github.com/user-attachments/assets/015606f9-6850-4c62-8a6b-05b92381a8f9" />

Mediante la orden New-ADUser hemos creado el usuario It.

<img width="886" height="797" alt="image" src="https://github.com/user-attachments/assets/49d8205f-20f0-435b-8c94-a28afa601104" />

En el menú gráfico podemos observar que aparece el usuario It correctamente.


- Crear grupos de seguridad:
Vamos a crear 2 grupos de seguridad llamados GG_Administracion y GG_It.

En modo gráfico: 

<img width="886" height="594" alt="image" src="https://github.com/user-attachments/assets/970be7d0-02af-4576-9ba8-c465ba2dc51a" />

Dentro de Users – Botón derecho – Grupo

<img width="686" height="592" alt="image" src="https://github.com/user-attachments/assets/b13fccaf-4e99-4b23-b8bf-0c85cc76419a" />

Nombre del grupo: GG_Administracion con ámbito global y tipo Seguridad.

<img width="886" height="879" alt="image" src="https://github.com/user-attachments/assets/5a61d1c1-ffda-45cb-99a4-f1f1592f807e" />

Aparece el grupo creado correctamente.

El siguiente grupo lo vamos a crear en PowerShell mediante el cmdlet New-ADGroup:

<img width="886" height="49" alt="image" src="https://github.com/user-attachments/assets/a6af1a36-f529-4f95-8ab8-2dcd58a78b93" />

<img width="886" height="567" alt="image" src="https://github.com/user-attachments/assets/9e1111f6-e6e7-4bf2-9000-28f162863a17" />

Aparece el grupo GG_It creado correctamente.


- Restablecer contraseñas de usuarios:
Primero vamos a restablecer la contraseña del usuario Administracion de forma gráfica:

<img width="523" height="536" alt="image" src="https://github.com/user-attachments/assets/4b2ec85d-a9fe-4193-8fc6-e21c03e662b8" />

Botón derecho sobre el usuario Administracion – Restablecer contraseña

<img width="608" height="408" alt="image" src="https://github.com/user-attachments/assets/1ed266d1-c097-4f11-85a8-8041ba382be8" />

Introducimos una contraseña nueva y aceptar cambios.

<img width="580" height="245" alt="image" src="https://github.com/user-attachments/assets/87f3aea6-1425-4fee-b655-7df2bb786c4a" />

Por último vamos a restablecer la contraseña del usuario It en PowerShell:

$newPassword = Read-Host "Introduce la nueva contraseña" -AsSecureString

Set-ADAccountPassword -Identity it -Reset -NewPassword $newPassword

<img width="886" height="158" alt="image" src="https://github.com/user-attachments/assets/f9666c83-c6d3-463d-b76a-36313ee1ef02" />

Se ha restablecido la contraseña correctamente.



- Deshabilitar y eliminar cuentas:
Primero vamos a deshabilitar la cuenta Administracion:

<img width="555" height="523" alt="image" src="https://github.com/user-attachments/assets/08447f98-5892-4477-822d-c3335b0c6bd3" />

Botón derecho en Administracion – Clic en deshabilitar cuenta

<img width="550" height="263" alt="image" src="https://github.com/user-attachments/assets/5edac76c-8236-4613-a36f-498fbafe3566" />

Cuenta Administracion deshabilitada correctamente.

Ahora vamos a deshabilitar la cuenta It con PowerShell:

Disable-ADAccount -Identity It

<img width="683" height="106" alt="image" src="https://github.com/user-attachments/assets/3d391b65-fa6d-4576-b51c-396338bd63f8" />

Se ha deshabilitado correctamente.

Una vez hemos deshabilitado las cuentas, vamos a eliminar ambas cuentas.

Eliminamos la cuenta administración de forma gráfica:

<img width="572" height="550" alt="image" src="https://github.com/user-attachments/assets/5e60a331-2d5a-46a1-bd48-830c68c9f9bc" />

Botón derecho Administracion – Clic en Eliminar

<img width="645" height="252" alt="image" src="https://github.com/user-attachments/assets/29b5e467-127f-4bc7-a114-31e30884481e" />

Seleccionamos Sí para poder eliminar la cuenta.

<img width="886" height="591" alt="image" src="https://github.com/user-attachments/assets/d491d065-8a17-4e92-b04d-233b9d086964" />

Dentro de Users podemos ver que ya no aparece la cuenta.

Por último vamos a eliminar la cuenta It con PowerShell:

Remove-ADUser -Identity it

<img width="886" height="154" alt="image" src="https://github.com/user-attachments/assets/07e52b13-1a1a-494e-a130-7a5eb86ce2a8" />

Podemos ver que PowerShell nos pide confirmación para poder eliminar la cuenta. Seleccionamos Sí.

<img width="886" height="590" alt="image" src="https://github.com/user-attachments/assets/29d8e3fe-7367-4b07-a81e-17cb2d1512eb" />

Podemos ver en Users que tampoco aparece la cuenta, con lo cual se ha eliminado correctamente.


### 3. Unidades organizativas
- Crear OU de Administración e IT:
Vamos a crear 2 unidades organizativas. Una mediante mediante modo gráfico y otra mediante PowerShell.

Primero creamos la OU de Administracion en modo gráfico:

<img width="886" height="641" alt="image" src="https://github.com/user-attachments/assets/f0af787d-d21b-465c-9fc5-c5b5cb75a591" />

Dentro del dominio empresa.local – Botón derecho – Nuevo – Unidad organizativa

<img width="680" height="586" alt="image" src="https://github.com/user-attachments/assets/75c4f764-ef47-402a-a3af-b09d481efa5b" />

Nombre: Administración y aceptar.

<img width="886" height="281" alt="image" src="https://github.com/user-attachments/assets/26e6bc53-1776-4927-a892-9c26f9006494" />

Aparece la unidad organizativa creada correctamente.

Ahora creamos la unidad organizativa It en PowerShell:

New-ADOrganizationalUnit -Name "It" -Path "DC=empresa,DC=local"

<img width="886" height="104" alt="image" src="https://github.com/user-attachments/assets/d922cf09-5ef7-43de-95c0-e140e9046508" />

<img width="886" height="279" alt="image" src="https://github.com/user-attachments/assets/e85c1672-cff5-4679-827c-bdd08a1553ed" />

Aparecen ambas unidades organizativas correctamente.



- Organizar usuarios y equipos:
Hemos vuelto a crear nuevamente los 2 usuarios anteriores: Administracion e It.

<img width="886" height="575" alt="image" src="https://github.com/user-attachments/assets/dc6064a6-07d0-4afa-9c66-8257c20b7c70" />

Lo siguiente es mover los 2 usuarios a cada unidad organizativa.

Primero vamos a mover al usuario Administracion a la unidad organizativa Administracion mediante modo gráfico.

<img width="886" height="579" alt="image" src="https://github.com/user-attachments/assets/5c0fd0bb-ac49-4b14-aa10-9b013bfd667d" />

Administracion Boton derecho – Clic en Mover

<img width="486" height="520" alt="image" src="https://github.com/user-attachments/assets/cc3af5ac-02a2-40a7-af2c-12ff347380b8" />

Seleccionamos la unidad organizativa Administracion y aceptar.

<img width="886" height="215" alt="image" src="https://github.com/user-attachments/assets/4cf172ee-eba0-4c93-ba01-d0af1040c31b" />

Abrimos la unidad organizativa y vemos que el usuario Administracion se ha movido correctamente.

Por último vamos a mover el usuario It con PowerShell:

Move-ADObject -Identity (Get-ADUser It).DistinguishedName -TargetPath "OU=It,DC=empresa,DC=local"

<img width="886" height="74" alt="image" src="https://github.com/user-attachments/assets/b45cc4b4-bae6-4ea6-9b43-d18204abb547" />

<img width="886" height="302" alt="image" src="https://github.com/user-attachments/assets/486c7b73-b392-4a08-a371-d9e347c82f8d" />

Abrimos la unidad organizativa y vemos que el usuario It se ha movido correctamente.

- Delegar permisos administrativos:
Vamos a practicar cómo permitir que un usuario administre determinadas tareas sin convertirlo en administrador del dominio.

<img width="886" height="683" alt="image" src="https://github.com/user-attachments/assets/731d47e3-be04-4432-81c7-48a3e00eac07" />

Hacemos clic derecho en la OU Administracion – Delegar control

<img width="490" height="394" alt="image" src="https://github.com/user-attachments/assets/78791e69-fa73-4f2d-9711-ad66f849908f" />

Nos aparece un asistente para delegación de control.
