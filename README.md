# Criando um Assistente de Delivery com AWS Step Functions e Bedrock

## 📌 Sobre o projeto

Este projeto tem como objetivo desenvolver um assistente inteligente utilizando **AWS Step Functions** e **Amazon Bedrock**, explorando a integração de modelos de Inteligência Artificial em fluxos automatizados.

A proposta é utilizar o Amazon Bedrock para processar prompts e gerar respostas, enquanto o AWS Step Functions gerencia a sequência de execução das etapas, permitindo organizar e controlar o fluxo de conversação.


## 💻 Implementação

Abaixo está a definição do fluxo desenvolvido utilizando Amazon States Language (JSON):

```json
{
  "Comment": "An example of using Bedrock to chain prompts and their responses together.",
  "StartAt": "Initialize",
  "QueryLanguage": "JSONata",
  "States": {
    "Initialize": {
      "Type": "Pass",
      "Next": "Has Prompt?",
      "Assign": {
        "counter": "{% $count($states.input.prompts) %}",
        "conversation_history": [""],
        "input_prompts": "{% $reverse($states.input.prompts) %}"
      }
    },
    "Has Prompt?": {
      "Type": "Choice",
      "Choices": [
        {
          "Next": "Invoke model with prompt",
          "Condition": "{% $counter > 0 %}"
        }
      ],
      "Default": "Success"
    },
    "Success": {
      "Type": "Succeed",
      "Output": "{% $join($conversation_history[[1..$count($conversation_history)]], '.') %}"
    },
    "Invoke model with prompt": {
      "Type": "Task",
      "Resource": "arn:aws:states:::bedrock:invokeModel",
      "Arguments": {
        "ModelId": "arn:aws:bedrock:us-east-2::foundation-model/moonshot.kimi-k2-thinking",
        "Body": {
          "anthropic_version": "bedrock-2023-05-31",
          "max_tokens": 2000,
          "messages": [
            {
              "role": "user",
              "content": [
                {
                  "type": "text",
                  "text": "Estou programando um jantar"
                }
              ]
            }
          ]
        },
        "ContentType": "application/json",
        "Accept": "application/json"
      },
      "Assign": {
        "conversation_history": "{% $append($conversation_history, $states.result.Body.output.message.content[0].text) %}",
        "counter": "{% $counter - 1 %}"
      },
      "Next": "Has Prompt?",
      "Output": {
        "result_one.$": "$Body.content[0].text"
      }
    }
  }
}
```

## ⚠️ Erro identificado durante a execução

Durante os testes no AWS Step Functions, ocorreu uma falha na etapa **Invoke model with prompt**.

**Erro apresentado:**

```text
Bedrock.ThrottlingException

Too many tokens, please wait before trying again.

Service: BedrockRuntime
Status Code: 429

SDK Attempt Count: 1
```



**Projeto desenvolvido para fins de estudo e prática em Cloud Computing, Inteligência Artificial e automação utilizando serviços AWS.**
