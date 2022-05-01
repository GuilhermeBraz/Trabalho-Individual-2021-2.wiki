#### **link do dockerhub** - https://hub.docker.com/r/braz69/trabajo
# Ponto 1 - Containerização do Banco

- Criado arquivos:
    - [database.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/eeb37cf22d8b8cdbb15ae55433b231425d6756dd/aplicacao/config/database.yml)
    - [docker-compose.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/eeb37cf22d8b8cdbb15ae55433b231425d6756dd/aplicacao/docker-compose.yml)

# Ponto 2 - Containerização da Aplicação + Banco

- Criado arquivos:
    - [Dockerfile](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/727f9be265e221f109cac75072031be392f1ce3a/aplicacao/Dockerfile)
    - [entrypoint.sh](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/727f9be265e221f109cac75072031be392f1ce3a/aplicacao/entrypoint.sh)
- Arquivos atualizados:
    - [docker-compose.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/727f9be265e221f109cac75072031be392f1ce3a/aplicacao/docker-compose.yml)

# Ponto 3 - Containerização da Aplicação + Banco + Nginx
- Criado arquivos:
    - [pendejo.conf](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/2f6d0151f519a2e1baecde41cd035cbffeb2c712/aplicacao/pendejo.conf)
- Arquivos atualizados:
    - [docker-compose.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/2f6d0151f519a2e1baecde41cd035cbffeb2c712/aplicacao/docker-compose.yml)

# Ponto 4 Integração Contínua (Build, Test, Lint)
- Criado arquivo:
    - [docker-image.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/7d902320c0ed00adc839139e3a30abb0d1b522ca/.github/workflows/docker-image.yml)
## Ponto 4 update
- Criado arquivo:
    - [ci.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/c776463e027c7f43dd3d56658f810573c0dec72f/.github/workflows/ci.yml)
- Removido arquivo:
    - [docker-image.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/7d902320c0ed00adc839139e3a30abb0d1b522ca/.github/workflows/docker-image.yml)

# Ponto 5 - Deploy Contínuo
- Criado arquivo:
    - [cd.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/4ba938aad21c9c1cbb50571eb173314ee8fb2485/.github/workflows/cd.yml)

## Ponto 5 update:
- Arquivo alterado:
    - [cd.yml](https://github.com/GuilhermeBraz/Trabalho-Individual-2021-2/blob/26128fbe6b7984596b57b43c704d3bd0533d222a/.github/workflows/cd.yml)

