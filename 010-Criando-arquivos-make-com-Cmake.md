O C e C++ é uma linguagem que pode compilar para vários ambiente (combinação de tipos de processadores, sistemas operacionais, bibliotecas dinâmicas disponíveis) diferentes.

Só o Linux, tem inúmeras distribuições com diferentes combinações de versões de  bibliotecas e sistemas.

Quando um pacote precisa ser construido em uma plataforma diferente da qual ela foi desenvolvida, o seu Makefile normalmente precisa ser ajustado. Por exemplo, o compilador pode ter outro nome ou precisar de mais opções. 

Caso o projeto tenha intenção de ser distribuído, existem uma série de alvos esperados pela comunidade de desenvolvedores como install, uninstall, clean, etc. Em vez de criá-los manualmente, esses geradores de build system já criam eles automaticamente.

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

A Basic Starting Point
The most basic project is an executable built from source code files.  
For simple projects, a three line CMakeLists.txt file is all that is required
Create a CMakeLists.txt file in the Step1 directory that looks like:

cmake_minimum_required(VERSION 3.10)

# set the project name
project(Tutorial)

# add the executable
add_executable(Tutorial tutorial.cxx)

cmake_minimum_required() require a minimum version of cmake.
Call the cmake_minimum_required() command at the beginning of the top-level CMakeLists.txt file even before calling the project() command.
It is important to establish version and policy settings before invoking other commands whose behavior they may affect.

project() Set the name of the project and stores it in the variable PROJECT_NAME. 

add_executable() adds an executable target called <name> to be built from the source files listed in the command invocation.

add_executable(<name> [source1] [source2 ...])

A CMake-based buildsystem is organized as a set logical targets. 
Dependencies between the targets are expressed in the buildsystem to determine the build order and the rules for regeneration in response to change
Each target corresponds to an executable or library, or is a custom target containing custom commands. 
The actual file name of the executable built is constructed based on conventions of the native platform (such as <name>.exe or just <name>).
By default the executable file will be created in the build tree directory corresponding to the source tree directory in which the command was invoked.

cmake_minimum_required(VERSION) command implicitly invokes the cmake_policy(VERSION) command to specify that the current project code is written for the given range of CMake versions.
This command will set the value of the CMAKE_MINIMUM_REQUIRED_VERSION variable to <min>.

When called from the top-level CMakeLists.txt also stores the project name in the variable CMAKE_PROJECT_NAME.
The project() also sets the variables:
PROJECT_SOURCE_DIR, <PROJECT-NAME>_SOURCE_DIR
PROJECT_BINARY_DIR, <PROJECT-NAME>_BINARY_DIR
Build and Test
It is recommended to build in a separate directory to the source because that keeps the source directory pristine. This is knowed as Build tree

$ mkdir build
$ cd build

Source Tree is the top-level directory containing source files provided by the project.
Therefore allows building a single source with multiple toolchains, and allows easy clearing of build artifacts by simply deleting the build directory. 
An in-source build in which the build tree is placed in the same directory as the source tree is also supported, but discouraged.
In this directory the buildsystem files and build output artifacts (e.g. executables and libraries) are to be stored.
Depois de criados os arquivos CMakelists.txt seguimos o seguinte fluxo:
Criar uma pasta para o build
Executar dentro da pasta: 
$> cmake ..
$> make 
$> make install 
Cmake pode substituir o papel do make também
$> cmake 
$> cmake --build 
$> cmake --install

Run the cmake executable or the cmake-gui to configure the project and then build it with your chosen build tool.
For example, from the command line we could navigate to the Help/guide/tutorial directory of the CMake source code tree and create a build directory:

mkdir Step1_build

Next, navigate to the build directory and run CMake to configure the project and generate a native build system:

cd Step1_build
cmake ../Step1

Then call that build system to actually compile/link the project:

cmake --build .

Finally, try to use the newly built Tutorial with these commands:

Tutorial 4294967296
Tutorial 10
Tutorial
Created a configured header file
The first feature we will add is to provide our executable and project with a version number.

cmake_minimum_required(VERSION 3.10)

# set the project name and version
project(Tutorial VERSION 1.0)

# add the executable
add_executable(Tutorial tutorial.cxx)

configure_file(TutorialConfig.h.in TutorialConfig.h)
target_include_directories(
Tutorial 
PUBLIC "${PROJECT_BINARY_DIR}"
)

project() accepts a optional VERSION argument

project(<PROJECT-NAME> VERSION <version> )

<version> argument composed of non-negative integer components, using this pattern <major>[.<minor][.<patch>][.<tweak>]
Modify the CMakeLists.txt in the project() command to set the project name and version number
When the project() command is called from the top-level CMakeLists.txt, then the version is stored in the variable CMAKE_PROJECT_VERSION
The project() command also sets the variables: 
PROJECT_VERSION
PROJECT_VERSION_MAJOR, 
PROJECT_VERSION_MINOR
PROJECT_VERSION_PATCH
PROJECT_VERSION_TWEAK
A copy of this variables with project name is also created
<PROJECT-NAME>_VERSION
<PROJECT-NAME>_VERSION_MAJOR
<PROJECT-NAME>_VERSION_MINOR
<PROJECT-NAME>_VERSION_PATCH
<PROJECT-NAME>_VERSION_TWEAK


Using your favorite editor, create TutorialConfig.h.in in the source directory with the following contents:

// the configured options and settings for Tutorial
#define Tutorial_VERSION_MAJOR @Tutorial_VERSION_MAJOR@
#define Tutorial_VERSION_MINOR @Tutorial_VERSION_MINOR@

configure_file() copy contents of file TutorialConfig.h.in to create a  TutorialConfig.h with values replaced.

configure_file(<input> <output>)

configure_file() substitutes variable values referenced as @VAR@ or ${VAR} in the input file to output file.
Each variable reference will be replaced with the current value of the variable, or the empty string if the variable is not defined.


When CMake configures a header file based in TutorialConfig.h.in, the values for @Tutorial_VERSION_MAJOR@ and @Tutorial_VERSION_MINOR@ will be replaced based in project() info

We must add that directory to the list of paths to search for include files with  target_include_directories()
target_include_directories() Specifies include directories to use when compiling a given target. 
The named <target> must have been created by a command such as add_executable() 
This is equivalent to -I option in GCC compiler.

target_include_directories(
<target>
<INTERFACE|PUBLIC|PRIVATE> [items1...]
[<INTERFACE|PUBLIC|PRIVATE> [items2...] ...])

PRIVATE and PUBLIC items will populate the INCLUDE_DIRECTORIES property of <target>. The value of this property is used by the generators to set the include paths for the compiler. 
PUBLIC and INTERFACE items will populate the INTERFACE_INCLUDE_DIRECTORIES property of <target>. This property List of public include directories requirements for a library


Next modify tutorial.cxx to include the created header file TutorialConfig.h and to use the constants created by cmake

#include "TutorialConfig.h"
…
…
…
if (argc < 2) {
    // report version
    std::cout << argv[0] << " Version " << Tutorial_VERSION_MAJOR << "."
              << Tutorial_VERSION_MINOR << std::endl;
    std::cout << "Usage: " << argv[0] << " number" << std::endl;
    return 1;
  }

While we could do this exclusively in the source code, using CMakeLists.txt provides more flexibility.

Adding a Library
Now we will add a library to our project. 
This library will contain our own implementation for computing the square root of a number. 
The executable can then use this library instead of the standard square root function provided by the compiler.
For this tutorial we will put the library into a subdirectory called MathFunctions. 
This directory already contains a header file, MathFunctions.h, and a source file mysqrt.cxx. 
The source file has one function called mysqrt that provides similar functionality to the compiler’s sqrt function.

Add the following one line CMakeLists.txt file to the MathFunctions directory:

add_library(MathFunctions mysqrt.cxx)

In the top-level CMakeLists.txt 

# add the MathFunctions library
add_subdirectory(MathFunctions)

# add the executable
add_executable(Tutorial tutorial.cxx)

target_link_libraries(Tutorial PUBLIC MathFunctions)

# configure a header file to pass some of the CMake setting to the source code
configure_file(TutorialConfig.h.in TutorialConfig.h)

# add the binary tree to the search path for include files so that we will find TutorialConfig.h
target_include_directories(Tutorial PUBLIC "${PROJECT_BINARY_DIR}" "${PROJECT_SOURCE_DIR}/MathFunctions")

add_subdirectory() call to make use of the new library. This is make the library will get built
add the new library to the executable with target_link_libraries()
add MathFunctions as an include directory so that the MathFunctions.h header file can be found.  
Making library use optional
Now let us make the MathFunctions library optional creating USE_MYMATH Cmake constant
we can add it to TutorialConfig.h.in with the following line:

#cmakedefine USE_MYMATH

While for the tutorial there really isn’t any need to do so, for larger projects this is a common occurrence. 
In top-level CMakeLists.txt file add:

option(USE_MYMATH "Use tutorial provided math implementation" ON)

# configure a header file to pass some of the CMake setting to the source code
configure_file(TutorialConfig.h.in TutorialConfig.h)

if(USE_MYMATH)
  add_subdirectory(MathFunctions)
  list(APPEND EXTRA_LIBS MathFunctions)
  list(APPEND EXTRA_INCLUDES "${PROJECT_SOURCE_DIR}/MathFunctions")
endif()

# add the executable
add_executable(Tutorial tutorial.cxx)

target_link_libraries(Tutorial PUBLIC ${EXTRA_LIBS})

# add the binary tree to the search path for include files
# so that we will find TutorialConfig.h
target_include_directories(Tutorial PUBLIC "${PROJECT_BINARY_DIR}" ${EXTRA_INCLUDES})

Options will be displayed in the cmake-gui and ccmake with a default value of ON that can be changed by the user. 
This setting will be stored in the cache so that the user does not need to set the value each time they run CMake on a build directory.
the variable EXTRA_LIBS collect up any optional libraries to later be linked into the executable. 
The variable EXTRA_INCLUDES is used similarly for optional header files. 
This is a classic approach when dealing with many optional components, we will cover the modern approach in the next step.
We will make building, linking and use the MathFunctions library conditional with USE_MYMATH in tutorial.cxx

#ifdef USE_MYMATH
#include "MathFunctions.h"
#endif

#ifdef USE_MYMATH
  const double outputValue = mysqrt(inputValue);
#else
  const double outputValue = sqrt(inputValue);
#endif

Now let’s update the value of USE_MYMATH. 
The easiest way is to use the cmake-gui or ccmake if you’re in the terminal. 
Or, alternatively, if you want to change the option from the command-line, try:

cmake ../Step2 -DUSE_MYMATH=OFF

Rebuild and run the tutorial again.
Which function gives better results, sqrt or mysqrt?

Adding Usage Requirements for Library
Let’s refactor our code from Adding a Library to use the modern CMake approach of usage requirements. 
Usage requirements allow for far better control over a library or executable’s link and include line 
We first state that anybody linking to MathFunctions needs to include the current source directory. 
So this can become an INTERFACE usage requirement.
Add the following lines to the end of MathFunctions/CMakeLists.txt:

target_include_directories(MathFunctions  INTERFACE ${CMAKE_CURRENT_SOURCE_DIR} )

Now that we’ve specified usage requirements for MathFunctions we can safely remove our uses of the EXTRA_INCLUDES variable from the top-level CMakeLists.txt:

if(USE_MYMATH)
  add_subdirectory(MathFunctions)
  list(APPEND EXTRA_LIBS MathFunctions)
endif()

…

target_include_directories(Tutorial PUBLIC "${PROJECT_BINARY_DIR}" )

Once this is done, run the cmake executable or the cmake-gui to configure the project and then build it with your chosen build tool or by using cmake --build . from the build directory.

Specify the C++ Standard
Next let’s add some C++11 features to our project 
cmake_minimum_required(VERSION 3.10)

# set the project name and version
project(Tutorial VERSION 1.0)

# specify the C++ standard
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED True)

We explicitly state in the CMake code that it should use the correct flags. 
The easiest way is to set the CMAKE_CXX_STANDARD variable in the CMakeLists.txt file to 11 and CMAKE_CXX_STANDARD_REQUIRED to True. 
Make sure to add the CMAKE_CXX_STANDARD declarations above the call to add_executable
The next step is replace in tutorial.cxx atof with std::stod and the same time, remove #include <cstdlib>

const double inputValue = std::stod(argv[1]);.

Adding System Introspection
Let us consider adding some code to our project that depends on features the target platform may not have. 
For this example, we will add some code that depends on whether or not the target platform has the log and exp functions. 
Of course almost every platform has these functions but for this tutorial assume that they are not common.
If the platform has log and exp then we will use them to compute the square root in the mysqrt function. 
We’re going to use the new defines in TutorialConfig.h.in, so be sure to set them before that file is configured so that we can use them from mysqrt.cxx:

// does the platform provide exp and log functions?
#cmakedefine HAVE_LOG
#cmakedefine HAVE_EXP

We first test for the availability of these functions using the CheckSymbolExists module in the top-level CMakeLists.txt. 
On some platforms, we will need to link to the m library.  If log and exp are not initially found, require the m library and try again.


include(CheckSymbolExists)
check_symbol_exists(log "math.h" HAVE_LOG)
check_symbol_exists(exp "math.h" HAVE_EXP)
if(NOT (HAVE_LOG AND HAVE_EXP))
  unset(HAVE_LOG CACHE)
  unset(HAVE_EXP CACHE)
  set(CMAKE_REQUIRED_LIBRARIES "m")
  check_symbol_exists(log "math.h" HAVE_LOG)
  check_symbol_exists(exp "math.h" HAVE_EXP)
  if(HAVE_LOG AND HAVE_EXP)
    target_link_libraries(MathFunctions PRIVATE m)
  endif()
endif()


We will also need to update MathFunctions/CMakeLists.txt so mysqrt.cxx knows where TutorialConfig.h (with HAVE_LOG and HAVE_EXP definitions) is located:

target_include_directories(MathFunctions
INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}
      PRIVATE ${CMAKE_BINARY_DIR}
          )

If log and exp are available on the system, then we will use them to compute the square root in the mysqrt function. 
We will include cmath header and the following code to the mysqrt function in MathFunctions/mysqrt.cxx (don’t forget the #endif before returning the result!):

#include <cmath>
…

#if defined(HAVE_LOG) && defined(HAVE_EXP)
  double result = exp(log(x) * 0.5);
  std::cout << "Computing sqrt of " << x << " to be " << result
            << " using log and exp" << std::endl;
#else
  double result = x;
#endif

return result;

Run the cmake executable or the cmake-gui to configure the project and then build it with your chosen build tool and run the Tutorial executable.
If log and exp are still not being used, open the generated TutorialConfig.h file from the build directory. 
Maybe they aren’t available on the current system?
Which function gives better results now, sqrt or mysqrt?
Specify Compile Definition
Is there a better place for us to save the HAVE_LOG and HAVE_EXP values other than in TutorialConfig.h?
We no longer need to include TutorialConfig.h from mysqrt.cxx or the extra include in MathFunctions/CMakeLists.txt.
Next, we can move the check for HAVE_LOG and HAVE_EXP to MathFunctions/CMakeLists.txt and then specify those values as PRIVATE compile definitions with target_compile_definitions().

include(CheckSymbolExists)
check_symbol_exists(log "math.h" HAVE_LOG)
check_symbol_exists(exp "math.h" HAVE_EXP)
if(NOT (HAVE_LOG AND HAVE_EXP))
  unset(HAVE_LOG CACHE)
  unset(HAVE_EXP CACHE)
  set(CMAKE_REQUIRED_LIBRARIES "m")
  check_symbol_exists(log "math.h" HAVE_LOG)
  check_symbol_exists(exp "math.h" HAVE_EXP)
  if(HAVE_LOG AND HAVE_EXP)
    target_link_libraries(MathFunctions PRIVATE m)
  endif()
endif()

# add compile definitions
if(HAVE_LOG AND HAVE_EXP)
  target_compile_definitions(MathFunctions
                             PRIVATE "HAVE_LOG" "HAVE_EXP")
endif()

After making these updates, go ahead and build the project again.
 Run the built Tutorial executable and verify that the results are same as earlier in this step.

Adding a Custom Command and Generated File
Suppose, for the purpose of this tutorial, we decide that we never want to use the platform log and exp functions and instead would like to generate a table of precomputed values to use in the mysqrt function.
First, let’s remove the check for the log and exp functions in MathFunctions/CMakeLists.txt. 
Then remove the check for HAVE_LOG and HAVE_EXP from mysqrt.cxx. 
At the same time, we can remove #include <cmath>.
In this section, we will create the table as part of the build process, and then compile that table into our application.
In the MathFunctions subdirectory, a new source file named MakeTable.cxx has been provided to generate the table.
After reviewing the file, we can see that the table is produced as valid C++ code and that the output filename is passed in as an argument.
The next step is to add the appropriate commands to the MathFunctions/CMakeLists.txt file to build the MakeTable executable and then run it as part of the build process. 
First, at the top of MathFunctions/CMakeLists.txt, the executable for MakeTable is added as any other executable would be added.

add_executable(MakeTable MakeTable.cxx)

When this project is built it will first build the MakeTable executable. 
It will then run MakeTable to produce Table.h. 
Finally, it will compile mysqrt.cxx which includes Table.h to produce the MathFunctions library.
To this, we add a custom command that specifies how to produce Table.h by running MakeTable.

add_custom_command(
  OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/Table.h
  COMMAND MakeTable ${CMAKE_CURRENT_BINARY_DIR}/Table.h
  DEPENDS MakeTable
  )

Next we have to let CMake know that mysqrt.cxx depends on the generated file Table.h. 
This is done by adding the generated Table.h to the list of sources for the library MathFunctions.

add_library(MathFunctions
            mysqrt.cxx
         ${CMAKE_CURRENT_BINARY_DIR}/Table.h
          )

We also have to add the current binary directory to the list of include directories so that Table.h can be found and included by mysqrt.cxx.

target_include_directories(MathFunctions
      INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}
      PRIVATE ${CMAKE_CURRENT_BINARY_DIR}
          )

Now let’s use the generated table. 
First, modify mysqrt.cxx to include Table.h. Next, we can rewrite the mysqrt function to use the table:

double mysqrt(double x)
{
  if (x <= 0) {
    return 0;
  }

  // use the table to help find an initial value
  double result = x;
  if (x >= 1 && x < 10) {
    std::cout << "Use the table to help find an initial value " << std::endl;
    result = sqrtTable[static_cast<int>(x)];
  }

  // do ten iterations
  for (int i = 0; i < 10; ++i) {
    if (result <= 0) {
      result = 0.1;
    }
    double delta = x - (result * result);
    result = result + 0.5 * delta / result;
    std::cout << "Computing sqrt of " << x << " to be " << result << std::endl;
  }

  return result;
}

Run the cmake executable or the cmake-gui to configure the project and then build it with your chosen build tool.
Run the Tutorial executable and verify that it is using the table.



