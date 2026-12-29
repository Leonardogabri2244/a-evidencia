# MISSÃO 11 — A EVIDÊNCIA

## Objetivo
Analisar registros fictícios de um sistema, identificar eventos incomuns, possíveis indicadores de atividade suspeita e construir uma linha do tempo.

## Ambiente
- Sistema: Kali Linux
- Linguagem: Bash
- Arquivo analisado: `logs/sistema.log`
- Ferramentas: grep, sort, uniq e nl

## 1. Eventos identificados

- Três tentativas malsucedidas de login na conta `admin`.
- Um login bem-sucedido da conta `admin` pelo mesmo IP.
- Uma alteração de configuração após o login.
- Uma falha no serviço de backup por permissão negada.

## 2. Possível indicador

IP analisado: `203.0.113.50`

O endereço aparece cinco vezes:
- 3 tentativas de login malsucedidas.
- 1 login bem-sucedido.
- 1 alteração de configuração.

O endereço pertence a uma faixa reservada para documentação e foi utilizado apenas na simulação.

## 3. Linha do tempo

| Horário | Evento |
|---|---|
| 08:15:09 | Primeira falha de login |
| 08:15:42 | Segunda falha de login |
| 08:16:01 | Terceira falha de login |
| 08:20:17 | Login bem-sucedido |
| 08:22:45 | Alteração de configuração |
| 08:45:18 | Falha no serviço de backup |
| 09:00:00 | Execução do backup bem-sucedida |

## 4. Resumo estatístico

- Falhas de login: 3
- Logins bem-sucedidos: 6
- Avisos (WARNING): 3
- Erros (ERROR): 1

## 5. Conclusão

A análise identificou uma sequência incomum de tentativas de autenticação, seguida por um acesso bem-sucedido e uma alteração de configuração.

Também foi identificada uma falha no serviço de backup, posteriormente seguida por uma execução bem-sucedida.

Os registros representam uma simulação fictícia. Eles apresentam indícios que justificariam uma investigação adicional, mas não comprovam uma invasão ou atividade maliciosa.

## 6. Aprendizados

Durante a missão foram praticados:
- Leitura e interpretação de logs.
- Pesquisa de padrões com grep.
- Contagem de eventos com grep -c.
- Extração de IPs.
- Organização com sort e uniq.
- Construção de uma linha do tempo.
- Diferenciação entre fatos, indícios e hipóteses.
