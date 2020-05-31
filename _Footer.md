Como testar a API

Acesse: https://error-center-api.herokuapp.com/swagger-ui.html

Logando no sistema:
Em: 
1. Autenticação de Usuário - Authentication Controller
POST /auth Login

Clique em:
	
Digite:
{
  "email": "admin@email.com",
  "senha": "admin123"
}

Clique em:
	

Neste momento é gerado um token, copie:



Acessando endpoints:

Em cada endpoint coloque: Bearer + token em Authorization
Exemplo:


Colocando o token, preencha os campos pedidos e clique em executar (siga as instruções da documentação do swagger).



Dicionário da API:

LoginForm{
email
string
senha
string
}

ResetPasswordDTO{
confirmPassword
string
email
string
password
string
token
string
}

LogForm{
description
string
details
string
nameEnvironment
string
nameLevel
string
origin
string
}

LogDto{
createdAt
string($date-time)
description
string
detail
string
environmentName
string
frequency
integer($int64)
id
integer($int64)
levelName
string
origin
string
}

UserForm{
email
string
name
string
password
string
}

UserDto{
createdAt
string($date-time)
email
string
id
integer($int64)
name
string
}

RoleDto{
id
integer($int64)
roleName
string
}

TokenDto{
token
string
type
string
}

EnvironmentForm{
name
string
}

EnvironmentDto{
id
integer($int64)
name
string
}
