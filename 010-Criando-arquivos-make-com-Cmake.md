O C e C++ é uma linguagem que pode compilar para vários ambiente (combinação de tipos de processadores, sistemas operacionais, bibliotecas dinâmicas disponíveis) diferentes.

Só o Linux, tem inúmeras distribuições com diferentes combinações de versões de  bibliotecas e sistemas.

When a package needs to be built on a different platform than the one it was developed on, its Makefile usually needs to be adjusted. For instance the compiler may have another name or require more options. 

Também existem uma série de alvos esperados por todos como install, uninstall, clean, etc. Em vez de criá-los manualmente esses geradores de build system já criam eles automaticamente.

Os geradores de Buildsystem tem a missão de tornar um projeto portável para várias situações criando automaticamente o Makefile conforme o ambiente que queremos compilar.

O Cmake, autotools e Meson são os geradores de build systems mais populares. 

Instead, he handcrafted a little shell script called `configure` to automatically adjust the Makefile (see Genesis in The Autoconf Manual). 

Isso criou o famoso processo de compilar no Linux. Depois de baixar o código fonte em uma pasta basta executar dentro da pasta: 
```
$> ./configure 
$> make 
$> make install
```
We call this build system the GNU Build System, since it was grown out of the GNU project. 

## CMakeLists.txt
Users build a project by using a `CMakeLists.txt` file

O `CMakeLists.txt` contém comandos que definem os pré requisitos para gerar os arquivos de buildsystem.

Esse arquivo é incluído em cada diretório do código fonte e explica como compilar cada arquivo de forma independente de plataforma e como eles se relacionam.

The project specifies its buildsystem starting with a top-level file named CMakeLists.txt using commands described in the cmake-language(7) manual
This file is included in each directory of a source tree with the name CMakeLists.txt. 
These files specify build targets and their dependencies as described in the cmake-buildsystem(7) manual.
The CMake files as a primary artifact should completely specify the buildsystem and there should be no reason to populate properties manually in an IDE for example after generating the buildsystem.
The generated buildsystem is specific to the machine used to generate it and is not redistributable.
Generated buildsystems should generally be treated as read-only.  
No final os usuários executam o CMake para gerar o arquivo do buildsystem conforme a plataforma que o programa será compilado.
