Projeto atualizado para suporte a JWT e CORS.

Alterações:
- TargetFramework -> net7.0
- Program.cs atualizado para configurar CORS e JWT (JwtBearer)
- Adicionado Controllers/AuthController.cs com endpoint POST /api/auth/login
- appsettings.json com placeholders (connection string e jwt)
- Pacotes adicionados: Microsoft.AspNetCore.Authentication.JwtBearer, System.IdentityModel.Tokens.Jwt, Dapper

Passos para rodar:
1. Atualize appsettings.json com sua connection string SQL Server e troque Jwt:Key.
2. Abra terminal no diretório do projeto (onde Exo.WebApi.csproj está).
3. dotnet restore
4. dotnet run
5. POST /api/auth/login com body JSON {"username":"seuUser","password":"suaSenha"}.

Observação: esse exemplo usa senhas em texto simples para validação rápida. Em produção, use hashing (bcrypt) e melhores práticas de segurança.