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
2.  **CMake:** Instalado no Windows. Se você ainda não o tem, baixe em [cmake](https://cmake.org/download/). Durante a instalação, **é crucial marcar a opção "Add CMake to the system PATH"**.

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
Com certeza\! O processo para a Yara é um pouco mais complexo que o da FTXUI porque ela tem uma dependência externa: a biblioteca **OpenSSL**.

Vamos seguir um passo a passo detalhado. Dividi o processo em 4 fases para ficar mais claro.

-----

### Fase 1: Instalar a Dependência (OpenSSL)

A Yara precisa da OpenSSL para suas funções de hash. A forma mais fácil de instalar no Windows é usar binários pré-compilados.

1.  **Baixe o Instalador:**

      * Vá para esta página, que é uma fonte confiável para binários da OpenSSL: [https://slproweb.com/products/Win32OpenSSL.html](https://slproweb.com/products/Win32OpenSSL.html)
      * Baixe a versão **Win64 OpenSSL v3.x.x Light**. O instalador `.msi` é o mais fácil de usar.

2.  **Instale a OpenSSL:**

      * Execute o instalador.
      * **Importante:** Durante a instalação, quando ele perguntar sobre o local de instalação, escolha um caminho simples, como `C:\OpenSSL-Win64`. **Anote este caminho**, pois você precisará dele em breve.
      * Na tela "Copy OpenSSL DLLs to:", você pode escolher "The OpenSSL binaries (/bin) directory".

-----

### Fase 2: Gerar a Solução da Yara com CMake

Agora que a dependência está instalada, vamos usar o CMake para criar o projeto do Visual Studio para a Yara.

1.  **Abra um Prompt de Comando (cmd.exe).**

2.  **Baixe o Código-Fonte da Yara:**
    A melhor forma é usar o Git para clonar o repositório. Isso garante que você baixe também os "submódulos" necessários.

    ```cmd
    git clone --recursive https://github.com/VirusTotal/yara.git
    cd yara
    ```

    (Se não tiver o Git, você pode baixar o ZIP do GitHub, mas o clone é mais garantido).

3.  **Crie a Pasta de Build:**
    Dentro da pasta `yara` que você acabou de criar:

    ```cmd
    mkdir build-vs
    cd build-vs
    ```

4.  **Execute o CMake:**
    Este é o comando mais importante. Ele irá configurar o projeto e apontar para a OpenSSL que você instalou. Copie e cole, **ajustando o caminho da OpenSSL se você a instalou em outro lugar**.

    ```cmd
    cmake .. -G "Visual Studio 17 2022" -DOPENSSL_ROOT_DIR=C:\OpenSSL-Win64 -DOPENSSL_USE_STATIC_LIBS=ON
    ```

      * `-G "Visual Studio 17 2022"`: Gera um projeto para o VS 2022.
      * `-DOPENSSL_ROOT_DIR=C:\OpenSSL-Win64`: Informa ao CMake onde encontrar a OpenSSL.
      * `-DOPENSSL_USE_STATIC_LIBS=ON`: Configura para usar a OpenSSL de forma estática, o que pode simplificar a distribuição do seu programa final.

-----

### Fase 3: Compilar a Yara no Visual Studio

1.  **Abra a Solução:**
    Após o CMake terminar, vá para a pasta `C:\yara\build-vs` e abra o arquivo `yara.sln` com o Visual Studio.

2.  **Compile o Projeto:**

      * Mude a configuração para **Release** e **x64**.
      * No Gerenciador de Soluções à direita, clique com o botão direito no projeto **`ALL_BUILD`** e selecione **Compilar**.
      * Após terminar, clique com o botão direito no projeto **`INSTALL`** e selecione **Compilar**. Este passo é muito útil, pois ele copia todos os arquivos necessários (headers, libs, dlls) para uma pasta `install` limpa e organizada.

-----

### Fase 4: Integrar a Yara ao seu Projeto `BestEdrOfTheMarket`

O projeto `INSTALL` criou uma pasta `install` dentro de `C:\yara\build-vs`. Esta pasta contém tudo o que você precisa.

1.  **Abra a sua solução `BestEdrOfTheMarket.sln`**.

2.  **Configure as Propriedades do Projeto `BestEdrOfTheMarket`:**

      * **Diretórios de Inclusão Adicionais:**
          * Adicione o caminho: `C:\yara\build-vs\install\include`
      * **Diretórios de Biblioteca Adicionais:**
          * Adicione o caminho: `C:\yara\build-vs\install\lib`
      * **Dependências Adicionais:**
          * Adicione `libyara64.lib` à lista.

3.  **Lidar com a DLL:**

      * A Yara gera uma DLL (`libyara64.dll`), que seu programa precisará para rodar.
      * Encontre este arquivo em `C:\yara\build-vs\install\bin`.
      * **Copie o arquivo `libyara64.dll`** para a pasta de saída do seu projeto, que é onde o `BestEdrOfTheMarket.exe` é criado (por exemplo: `C:\BestEdrOfTheMarket\x64\Debug`).

Após seguir todos esses passos, seu projeto estará configurado para usar a Yara. Tente compilá-lo novamente.



Padrão C++ desatualizado:

Aviso: warning STL4038: The contents of <filesystem> are available only with C++17 or later.
Solução: O projeto usa a biblioteca <filesystem> mas não está configurado para o padrão C++17. Nas propriedades do projeto, em C/C++ > Linguagem > Padrão da Linguagem C++, selecione Padrão ISO C++17 (/std:c++17).


Alterar a Configuração do Projeto:

No Visual Studio, clique com o botão direito no projeto BestEdrOfTheMarketDriver e vá em Propriedades.
Navegue até C/C++ > Geral.
Encontre a opção Tratar Avisos como Erros e mude para Não (/WX-).