Gerar o build de [FTXUI](https://github.com/FranciscoWallison/FTXUI)

### CMake 
CMake, instalar o **MSYS2**.

Siga estes passos:

1.  **Baixe e Instale o MSYS2:**
    * Vá para o site oficial: [https://www.msys2.org/](https://www.msys2.org/)
    * Baixe o instalador (`msys2-x86_64-....exe`) e siga as instruções. É uma instalação simples.

2.  **Abra o Terminal MSYS2 e Instale as Ferramentas:**
    * Após a instalação, abra o terminal **MSYS2 UCRT64** a partir do Menu Iniciar.
    * Primeiro, atualize o sistema de pacotes com o comando abaixo. Talvez seja necessário fechar e reabrir o terminal durante o processo se ele pedir.
        ```bash
        pacman -Syu
        ```
    * Agora, instale o conjunto completo de ferramentas de compilação (compilador G++, CMake e Make) com um único comando:
        ```bash
        pacman -S mingw-w64-ucrt-x86_64-toolchain mingw-w64-ucrt-x86_64-cmake
        ```
    * Confirme a instalação pressionando `Enter` quando ele listar os pacotes.

3.  **Compile a FTXUI no Ambiente Correto:**
    * Feche o terminal MSYS2 e abra o terminal correto para compilação: **MSYS2 MinGW UCRT x64** (também no Menu Iniciar).
    * Navegue até a pasta da FTXUI. Note que no terminal do MSYS2, `C:\` é representado por `/c/`.
        ```bash
        cd /c/FTXUI
        ```
    * Agora, os comandos `cmake` e `make` (que aqui se chama `mingw32-make`) funcionarão. Tente o processo de compilação novamente:
        ```bash
        mkdir build
        cd build
        cmake .. -G "MinGW Makefiles"
        mingw32-make
        ```

Fazendo isso, você terá um ambiente de desenvolvimento C++ moderno e completo no seu Windows, e todos os erros de "comando não encontrado" desaparecerão.

Esqueça o MSYS2 e o MinGW por enquanto. Como seu projeto principal usa o compilador do Visual Studio (MSVC), a maneira mais garantida de evitar erros é compilar a biblioteca FTXUI com **exatamente o mesmo compilador**.

O processo usa o CMake para *gerar* os arquivos de projeto do Visual Studio (`.sln`), que você então abre e compila.

---

### Passo a Passo: Gerando a Lib FTXUI para o Visual Studio

#### Pré-requisitos:
1.  **Visual Studio 2022:** Com a carga de trabalho "Desenvolvimento para desktop com C++" instalada.
2.  **CMake:** Instalado no Windows. Se você ainda não o tem, baixe em [cmake](https://cmake.org/download/)](https://cmake.org/download/). Durante a instalação, **é crucial marcar a opção "Add CMake to the system PATH"**.

---

#### Passo 1: Gerar a Solução do Visual Studio com CMake

Abra um **Prompt de Comando normal do Windows (cmd.exe)**, não o terminal MSYS2.

1.  Navegue até a pasta onde você baixou a FTXUI.
    ```cmd
    cd C:\FTXUI
    ```

2.  Crie uma pasta separada para a compilação do Visual Studio, para não misturar com as tentativas anteriores.
    ```cmd
    mkdir build-vs
    cd build-vs
    ```

3.  Execute o CMake para que ele crie os arquivos de projeto para o Visual Studio 2022.
    ```cmd
    cmake .. -G "Visual Studio 17 2022"
    ```
    * **O que este comando faz?** `-G "Visual Studio 17 2022"` instrui o CMake a gerar uma solução (`.sln`) e projetos (`.vcxproj`) compatíveis com o Visual Studio 2022.

#### Passo 2: Compilar a Biblioteca no Visual Studio

1.  Após o comando CMake terminar, vá para a pasta `C:\FTXUI\build-vs` no Explorador de Arquivos. Você encontrará um arquivo chamado `FTXUI.sln`.

2.  **Abra o arquivo `FTXUI.sln` com o Visual Studio.**

3.  Dentro do Visual Studio:
    * No topo, mude a configuração de "Debug" para **"Release"**.
    * Certifique-se de que a arquitetura está definida como **"x64"**.
    * No menu superior, vá em **Compilar > Compilar Solução** (ou pressione `Ctrl+Shift+B`).

4.  O Visual Studio irá agora compilar toda a biblioteca FTXUI.

#### Passo 3: Localizar os Arquivos Gerados

Após a compilação terminar com sucesso, os arquivos da biblioteca (`.lib`) que você precisa estarão na pasta de saída.

* **Caminho:** `C:\FTXUI\build-vs\Release`
* **Arquivos que você precisa:** `ftxui-dom.lib`, `ftxui-screen.lib`, `ftxui-component.lib`

---

### Próximo Passo: Integrar a FTXUI ao seu Projeto `BestEdrOfTheMarket`

Agora que você tem os arquivos `.lib`, pode finalmente configurar seu projeto original para usá-los, corrigindo os erros de compilação.

1.  Abra sua solução original, a que contém o `BestEdrOfTheMarket.vcxproj`.
2.  Clique com o botão direito no projeto **BestEdrOfTheMarket** e vá em **Propriedades**.
3.  Configure os seguintes campos:
    * **C/C++ -> Geral -> Diretórios de Inclusão Adicionais:**
        * Adicione o caminho para os cabeçalhos da FTXUI: `C:\FTXUI\include`
    * **Vinculador (Linker) -> Geral -> Diretórios de Biblioteca Adicionais:**
        * Adicione o caminho para as bibliotecas que você acabou de gerar: `C:\FTXUI\build-vs\Release`
    * **Vinculador (Linker) -> Entrada -> Dependências Adicionais:**
        * Clique em editar e adicione os nomes dos arquivos, um por linha:
            ```
            ftxui-dom.lib
            ftxui-screen.lib
            ftxui-component.lib
            ```
    * **C/C++ -> Linguagem -> Padrão da Linguagem C++:**
        * Certifique-se de que está como **Padrão ISO C++17** ou mais recente.

4.  Clique em **Aplicar** e **OK**.


**O que é a [Yara](https://github.com/VirusTotal/yara)?**
Yara é uma ferramenta extremamente popular no mundo da cibersegurança, conhecida como "o canivete suíço para caçadores de malware". Ela permite criar regras para identificar e classificar malwares com base em padrões de texto ou binários. Faz todo o sentido que um EDR como o seu a utilize para escanear arquivos ou processos.

### Como Corrigir

A solução é exatamente a mesma que você aplicou para a `FTXUI`: você precisa baixar, compilar e configurar a biblioteca Yara no seu projeto do Visual Studio.

1.  **Baixar e Compilar a Yara:**
    * Vá para o repositório oficial da Yara no GitHub: [https://github.com/VirusTotal/yara](https://github.com/VirusTotal/yara)
    * Siga as instruções de compilação para Windows (`docs/compiling-on-windows.rst`). O processo geralmente envolve usar um script ou o Visual Studio para compilar o código-fonte, o que irá gerar os arquivos `.lib` e `.dll` necessários.

2.  **Configurar o Projeto no Visual Studio:**
    Depois de compilar a Yara, você precisa informar ao seu projeto `BestEdrOfTheMarket` onde encontrá-la.
    * Clique com o botão direito no projeto **BestEdrOfTheMarket** e vá em **Propriedades**.
    * **C/C++ -> Geral -> Diretórios de Inclusão Adicionais:**
        * Adicione o caminho para a pasta `include` da Yara (onde o `yara.h` está).
    * **Vinculador (Linker) -> Geral -> Diretórios de Biblioteca Adicionais:**
        * Adicione o caminho para a pasta onde o arquivo `yara.lib` foi gerado durante a compilação.
    * **Vinculador (Linker) -> Entrada -> Dependências Adicionais:**
        * Adicione `yara.lib` à lista.

Depois de configurar esses caminhos, seu projeto saberá onde encontrar a biblioteca Yara e o erro `C1083` deve ser resolvido.





Padrão C++ desatualizado:

Aviso: warning STL4038: The contents of <filesystem> are available only with C++17 or later.
Solução: O projeto usa a biblioteca <filesystem> mas não está configurado para o padrão C++17. Nas propriedades do projeto, em C/C++ > Linguagem > Padrão da Linguagem C++, selecione Padrão ISO C++17 (/std:c++17).


Alterar a Configuração do Projeto:

No Visual Studio, clique com o botão direito no projeto BestEdrOfTheMarketDriver e vá em Propriedades.
Navegue até C/C++ > Geral.
Encontre a opção Tratar Avisos como Erros e mude para Não (/WX-).