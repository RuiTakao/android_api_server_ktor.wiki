* jarファイル作成
```
./gradlew clean shadowJar
```
* Dockerfile作成
```
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/*-all.jar /app/app.jar
EXPOSE 8080
ENV JAVA_OPTS="-Dktor.deployment.host=0.0.0.0 -Dktor.deployment.port=8080"
CMD ["sh","-c","java $JAVA_OPTS -jar /app/app.jar"]
```
* イメージをビルド
```
docker build -t ktor-app:latest .
```
* コンテナを起動（ホスト:8080 → コンテナ:8080）
```
docker run --name ktor-app -d -p 8080:8080 ktor-app:latest
```