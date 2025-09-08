 A tela inicial mostra algumas informações resumidas como:

- Miniatura das capas dos filmes 
- Nomes
- Autores/Produtores

 Ao passar por cima dos cards aparece uma cor quando o mouse está em cima dele. Os cards são clicáveis e levam até a segunda tela.

 Segue a imagem de exemplo:

<img width="653" height="960" alt="image" src="https://github.com/user-attachments/assets/87e06fa6-14fd-4c2f-a0e1-032875b153b8" />

### Widgets:

Como widgets estamos usando os textos que mostram as principais informações sobre os filmes, os cards que são clicáveis para passar para outras telas e as imagens que aparecem nos ícones dentro dos cards.

### Classes, atributos e métodos

Temos o app bar em ambas as telas com o background roxo, e o titulo centralizado e uma lista vazia, usamos a função readJson para transferir as informações do arquivo Json para a lista.<p></p>
Temos o center e o Collum dentro um ListView.Builder que cria uma lista usando a lista anterior como base, e retorna um Card que usa um ListTile para mostrar as informações e caso aperte no card ativa um Navigator que leva para a segunda tela