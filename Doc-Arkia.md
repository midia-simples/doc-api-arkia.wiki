
![Logo](https://midiasimples.com.br/wp-content/uploads/2020/03/midia-simples.png)


# API de integração da Api Arklok

Api de integração para cadastrar leads no CRM

## LEAD

#### Criar Lead

```http
  POST /leads
```
| Parameter             | Type     | Description                |
| :--------             | :------- | :------------------------- |
| `document`            | `string` | **Obrigatório** CNPJ da empresa contratante |
| `name`                | `string` | **Obrigatório**. Nome contratante|
| `phone`               | `string` | **Obrigatório, caso não tenha celular**. Número de telefone |
| `cellphone`           | `string` | **Obrigatório, caso não tenha telefone**. Número de celular |
| `period`              | `integer`| **Obrigatório** Número de dias ou meses da duração estimada |
| `calendar`            | `string` | **Obrigatório** Passa se o valor period é em meses ou anos [Meses,Anos] |
| `lead_type`           | `string` | **Obrigatório** Tipo do lead [Governo,Privada] |
| `email`               | `string` | Email do cliente |
| `soluction_type`      | `string` | Tipo da solução adotada |
| `quantity`            | `integer`| Quantidade de produtos a serem utilizados |
| `message`             | `string` | Breve descrição ou texto de observação |
| `lead_origin_token`   | `string` | Token para origem do lead (solicitar aos administradores da API) |
|`campaing_origin_token`| `string` | Código da campanha publicitária caso exista |
| `observation`         | `string` | Observações Gerais do Lead |
| `name_personal`       | `string` | Nome de Contato Interno |
| `phone_personal`      | `string` | Telefone de Contato Interno |

## Exemplo - HTTP (201)

##### body da requisição

```json
{
    "document":              "29.285.909/0001-15",
    "name":                  "Midia Simples (teste)",
    "cellphone":             "(11) 11111-1111",
    "email":                 "teste@midiasimples.com.br",
    "period":                "13",
    "calendar":              "Meses",
    "lead_type":            "privada",
    "lead_origin_token":     "4L6JDt1R3EkfUFJUYU0rPCbyRJ19bhioYeM313ebhPyLdTWVkIwW9OlR49zt",
    "observation":           "Lead de teste",
    "name_personal":         "Samuel Lujan",
    "phone_personal":        "(18) 99155-5538",
}
```

#### Resposta

```json
{
    "success": true,
    "data": {
        "document": "29.285.909/0001-15",
        "name": "Midia Simples (teste)",
        "cellphone": "(11) 11111-1111",
        "soluction_type": null,
        "period": "13",
        "quantity": null,
        "message": null,
        "lead_type": "privada",
        "lead_origin_token": "4L6JDt1R3EkfUFJUYU0rPCbyRJ19bhioYeM313ebhPyLdTWVkIwW9OlR49zt",
        "campaing_origin_token": null,
        "observation": "Lead de teste",
        "crm_id": "627a80d303a622000f57d53c",
        "manager_id": 8,
        "updated_at": "2022-05-10T15:12:20.000000Z",
        "created_at": "2022-05-10T15:12:20.000000Z",
        "id": 6
    },
    "message": "Lead cadastrado com sucesso!"
}
```
---

## Exemplo - HTTP (422)

#### Resposta

```json
{
    "message": "The given data was invalid.",
    "errors": {
        "lead_origin_token": [
            "The lead origin token field is required."
        ]
    }
}
```

## Exemplo - HTTP (400)

#### Resposta

```json
{
    "success": false,
    "data": null,
    "message": "Error Processing Request"
}
```