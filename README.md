# Forkan Remoto

Versão remota do jogo da forca para Android. As categorias e palavras são carregadas de um banco de dados por scripts PHP acessados pela aplicação.

- Linguagem Android: Java;
- Linguagem do servidor: PHP;
- Banco de dados: MySQL;
- Plataforma: Android;
- Versão antiga: Android 4.2.2;
- ID do aplicativo: `com.myllenno.lucas.forkan`.

É necessário acesso à internet e a um servidor configurado para utilizar esta versão.

## Configuração

1. Importe `banco de dados/fkn.sql` em um banco MySQL.
2. Configure a conexão nos arquivos dentro de `scripts connection (PHP)`.
3. Publique os scripts PHP em um servidor web.
4. Atualize as URLs HTTP utilizadas pelas classes Java do aplicativo.
5. Abra o projeto no Android Studio e execute em um aparelho ou emulador.

Os scripts e o aplicativo utilizam APIs antigas de PHP e HTTP. Ao executar em uma infraestrutura atual, pode ser necessário atualizar o código para versões modernas de PHP, MySQL e uma biblioteca HTTP mantida.

## Imagens

<img src="img_menu.png" width="200" />
<img src="img_categorias.png" width="200" />
<img src="img_jogo.png" width="200" />
<img src="img_jogo2.png" width="200" />
<img src="img_acertou.png" width="200" />
<img src="img_errou.png" width="200" />
