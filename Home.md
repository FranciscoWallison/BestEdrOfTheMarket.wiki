Gerar o build de [FTXUI](https://github.com/FranciscoWallison/FTXUI)

Padrão C++ desatualizado:

Aviso: warning STL4038: The contents of <filesystem> are available only with C++17 or later.
Solução: O projeto usa a biblioteca <filesystem> mas não está configurado para o padrão C++17. Nas propriedades do projeto, em C/C++ > Linguagem > Padrão da Linguagem C++, selecione Padrão ISO C++17 (/std:c++17).


Alterar a Configuração do Projeto:

No Visual Studio, clique com o botão direito no projeto BestEdrOfTheMarketDriver e vá em Propriedades.
Navegue até C/C++ > Geral.
Encontre a opção Tratar Avisos como Erros e mude para Não (/WX-).