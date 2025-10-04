# Imagem base com Node e Zsh
FROM node:20

# Instalar Zsh e Oh My Zsh
RUN apt-get update && apt-get install -y zsh git curl && \
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" || true && \
    chsh -s $(which zsh)

# Instalar dependências do Nest CLI
RUN npm install -g @nestjs/cli

# Definir diretório de trabalho
WORKDIR /workspace

# Copiar package.json para instalar dependências
COPY package*.json ./

RUN npm install

# Copiar código
COPY . .

# Porta padrão do NestJS
EXPOSE 3000

# Comando padrão
CMD ["zsh"]