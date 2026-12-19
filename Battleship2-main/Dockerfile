# Imagem Docker do jogo da Batalha Naval (servidor REST)
#
# Antes de construir a imagem, gerar o jar com:
#   mvn clean package
#
# Construir e executar:
#   docker build -t battleship-game:latest .
#   docker run -p 8080:8080 battleship-game:latest

FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Copiar o jar gerado pelo Maven
COPY target/BattleshipGamePlayer-2.0.jar app.jar

# Porta do servidor REST (server.port em application.properties)
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
