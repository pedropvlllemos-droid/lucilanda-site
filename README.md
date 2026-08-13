# Lucilanda Lima — Site

Projeto estático preparado para deploy no Easypanel via GitHub + Dockerfile.

## Arquivos
- index.html — site completo
- Dockerfile — imagem Nginx para o Easypanel
- nginx.conf — configuração do servidor web
- assets/ — reservada para futuros arquivos externos

## Easypanel
1. Crie um repositório no GitHub e envie estes arquivos para a raiz.
2. No Easypanel, crie ou abra um serviço do tipo App.
3. Em Source, conecte o repositório GitHub.
4. Em Build, selecione Dockerfile.
5. Dockerfile path: ./Dockerfile
6. Porta interna/container: 80.
7. Salve e clique em Deploy.
8. Em Domains, adicione o domínio da cliente e defina-o como principal.
9. Ative HTTPS/Let's Encrypt.

Não é necessário Node.js, npm, banco de dados ou variáveis de ambiente para esta versão.
