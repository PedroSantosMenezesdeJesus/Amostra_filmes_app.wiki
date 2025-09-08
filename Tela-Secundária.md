 A tela secundária aparece após clicar no card da tela inicial e ela tem uma scrollbar para descer pelas informações e mostra as informações sobre o filme clicado, essas informações são:

- Nome
- Data de lançamento
- Empresa/Produtora
- Genero
- Atores
- Sinopse
- Imagens do filme

 Ao final da página temos dois botões que possuem suas funções:

#### Botão Link:

 Esse botão leva o usuário para uma página para assistir o filme na plataforma que se encontra disponível.

#### Botão trailer:

 Esse botão leva o usuário para o vídeo do trailer do respectivo filme no youtube.

 As imagens abaixo mostram os conteúdos citados acima:

<img width="662" height="963" alt="image" src="https://github.com/user-attachments/assets/aa70c6a0-98fd-47d2-b698-8cd3703698d7" />


<img width="657" height="883" alt="image" src="https://github.com/user-attachments/assets/2747424c-cb74-44a1-b86f-4fe393dc3487" />

### Widgets:

Os widgets presentes nessa tela são os texto que mostram as informações sobre os filmes como nas imagens acima, temos imagens que aparecem após os textos organizadas no centro da página e botões que levam o usuário para as páginas de trailers e filmes originais.

### Classes, atributos e métodos

Temos o app bar o background roxo, e o titulo centralizado. Temos as funções de launchUrl e trailerUrl que servem para usar os links que estão no json e levar para uma pagina externa. Temos o Scaffold que usa o appbar e o center, o center que leva para um scollbar que guarda um listView.Builder,que retorna um container que leva a um collum onde tem todos os textos e imagens da segunda tela, além dos elevate buttons que usam o launchUrl e o trailerUrl.