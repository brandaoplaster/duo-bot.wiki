Welcome to the chatbot wiki!

Acesse https://dialogflow.cloud.google.com/

Criando um agente
# Create Agent
Defina um nome para o agente por exemplo **chatbot**

# Fulfillment
## Webhook
- [X] Enabled

Informe a **URL** onde se encontra a API.

# Intents

## Intents translate_from_to
Crie uma intent chamada **translate_from_to**

### Training phrases
- Traduza
- Tradução
- Quero saber a tradução

### Action and parameters
De o nome para esta action de **translate_from_to**

> Para os 3 parametros abaixo defina a entity como **@sys.language**

- Crie um paranter name chamado **text**, marque required [x] e em prompts **Me fale a palavra que deseja traduzir**
- Crie um paranter name chamado **target**, marque required [x] e em prompts **De qual idioma você quer traduzir ? (Exemplo: Traduza “x” de inglês para português)**
- Crie um paranter name chamado **source**, marque required [x] e em prompts **Para qual idioma você quer traduzir ? (Exemplo: Traduza “x” de inglês para português)** 

### Responses
- Desculpe não conseguir traduzir esta sentença.
- Não compreendo.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling


## Intents translate_to
Crie uma intent chamada **translate_to**

### Training phrases
- Como se fala 
- Como se diz
- Traduza

### Action and parameters
De o nome para esta action de **translate_to**

> Para os 2 parametros abaixo defina a entity como **@sys.language**

- Crie um paranter name chamado **text**, marque required [x] e em prompts **Qual palavra deseja traduzir ?**
- Crie um paranter name chamado **target**, marque required [x] e em prompts **Qual idioma você quer que seja traduzido a palavra ?**

### Responses
- Desculpe não conseguir traduzir esta sentença.
- Não compreendo.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## Intents create_faq
Crie uma intent chamada **create_faq**

### Training phrases
- Adicione ao Faq
- Adicione
- Nova questão
- Incluir questão
- Adicione uma pergunta
- Nova pergunta

### Action and parameters
De o nome para esta acion de **create**

> Para os 3 parametros abaixo defina a entity como **@sys.any**

- Crie um parameter name chamado **question**, marque required [x] e em prompts **Entre com a questão**
- Crie um parameter name chamada **answer**, marque required [x] e em prompts **Entre com a resposta**
- Crie um parameter name chamada **hashtags**, marque required [x] e em prompts **Quais hashtags (separar por virgula)**

### Responses
- Não foi possivel adicionar esta pergunta.
- Aconteceu algum erro ao adiciona esta pergunta.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## Intents list_faq
Crie uma intent chamada **list_faq**

### Training phrases
- Me mostre as perguntas e respostas
- Faq
- Perguntas e respostas
- Liste as perguntas e respostas
- Me mostre o faq

### Action and parameters
De o nome para esta action de **list**

### Responses
- Não conseguir lista as perguntas.
- Desculpe, não conseguir lista as questões.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## Intents remove_from_faq
Crie uma intent chamada **remove_from_faq**

### Training phrases
> Selecione **X** e marque com o tipo **@sys.any**

- Remover a pergunta **X** 
- Delete a pergunta **X**
- Remova **X**
- Remova a questão **X** 
- Apague a questão **X**
- Apague **X**

### Action and parameters
De o nome para esta action de **remove**

### Responses

- Não consegui remover a questão.
- Não foi possivel deleta a pergunta.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## Intents search
Crie uma intent chamada **search**

### Training phrases
> Selecione **X** e marque com o tipo **@sys.any**

- O que você sabe sobre **X**
- Encontre **X**
- Pesquise por **X**
- Consulte por **X**

### Action and parameters
De o nome para esta action de **search**

- Crie um parameter name chamado **query** e o entity **@sys.any**

### Responses

- Nada encontrado.
- Não conseguir encontrar oque me pediu.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling


## Intents search_by_hashtag
Crie uma intent chamada **search_by_hashtag**

### Training phrases
> Selecione **X** e marque com o tipo **@sys.any**

- Encontre a hasgtag **X** 
- Pesquise a hashtag **X**
- Hashtag **X**
- Consulte a hashtag **X**

### Action and parameters
De o nome para esta action de **search_by_hashtag**

- Crie um parameter name chamado **query** e o entity **@sys.any**

### Responses

- Nada encontrado.
- Não conseguir encontrar esta hashtags.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## Intents help
Crie uma intent chamada **help**

### Training phrases

- Lista de comandos
- Comandos
- O que você sabe fazer ?
- Me ajude
- Pode me ajuda ?
- Ajuda
- Help

### Action and parameters
De o nome para a action de **help**

### Responses
- Desculpe não encontrei os comandos.
- Desculpe não posso te ajuda no momento.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling