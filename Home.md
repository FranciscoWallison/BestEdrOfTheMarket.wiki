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








Padrão C++ desatualizado:

Aviso: warning STL4038: The contents of <filesystem> are available only with C++17 or later.
Solução: O projeto usa a biblioteca <filesystem> mas não está configurado para o padrão C++17. Nas propriedades do projeto, em C/C++ > Linguagem > Padrão da Linguagem C++, selecione Padrão ISO C++17 (/std:c++17).


Alterar a Configuração do Projeto:

No Visual Studio, clique com o botão direito no projeto BestEdrOfTheMarketDriver e vá em Propriedades.
Navegue até C/C++ > Geral.
Encontre a opção Tratar Avisos como Erros e mude para Não (/WX-).