# 🧱 Projeto MongoDB com Docker

## 📋 Descrição
Este projeto cria um ambiente Docker para subir um servidor MongoDB e uma interface web de administração (Mongo Express).

---

## 🚀 Como executar

1. **Instalar o Docker e Docker Compose**
   - Docker: https://www.docker.com/
   - Verificar instalação:
     ```bash
     docker --version
     docker compose version
     ```

2. **Clonar ou baixar este projeto**
   ```bash
   git clone https://github.com/seuusuario/mongo-docker-trabalho.git
   cd mongo-docker-trabalho
   ```

3. **Criar o arquivo `.env`**
   (Já incluso, mas revise usuário e senha, se quiser alterar.)

4. **Subir os containers**
   ```bash
   docker-compose up -d
   ```

5. **Verificar se está rodando**
   ```bash
   docker ps
   ```

6. **Acessar:**
   - Mongo Express (web): [http://localhost:8081](http://localhost:8081)
   - MongoDB (cliente externo, como MongoDB Compass):
     ```
     mongodb://admin:admin123@localhost:27017/
     ```

---

## 🧹 Para encerrar o ambiente
```bash
docker-compose down
```

---

## 🗂️ Estrutura
```
mongo-docker-trabalho/
├── docker-compose.yml
├── .env
└── README.md
```

---

## 👨‍💻 Autor
Luís Gustavo Teixeira Silva
