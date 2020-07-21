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

## translate_work

### Training phrases
- Como se fala X em inglês 
- Como se diz X em inglês
- Traduza x para inglês

### Action and parameters

### Responses
- Não foi possivel traduzir esta palavra

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## create_faq

### Training phrases
- Adicione ao Faq
- Adicione
- Nova questão
- Incluir questão

### Action and parameters
De o nome para esta acion de **create**

### Responses
- Não foi possivel adcionar esta pergunta.
- Aconteceu algum erro ao adiciona esta pergunta, tente mais tarde.

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## list_faq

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

## remove_from_faq
> Selecione **X** e marque com o tipo **@sys.number**
- Remover a pergunta **X** 
- Delete a pergunta **X**
- Remova **X**
- Remova a questão **X** 
- Apague a questão **X**
- Apague **X**

### Training phrases

### Action and parameters

### Responses

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## search

### Training phrases
> Selecione **X** e marque com o tipo **@sys.number**

- O que você sabe sobre **X**
- Encontre **X**
- Pesquise por **X**
- Consulte por **X**

### Action and parameters

### Responses

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling


## search_by_hashtag

### Training phrases
> Selecione **X** e marque com o tipo **@sys.any**

- Encontre a hasgtag **X** 
- Pesquise a hashtag **X**
- Hashtag **X**
- Consulte a hashtag **X**

### Action and parameters

### Responses

### Fulfillment
Habilite o webhook.

 - [x] Enable webhook call for this intent
 - [ ] Enable webhook call for slot filling

## help

### Training phrases

- Lista de comandos
- Comandos
- O que você sabe fazer?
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