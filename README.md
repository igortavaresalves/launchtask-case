# LaunchTask

App de desktop para freelancers que atendem várias agências e clientes ao mesmo tempo. Junta
timer, demandas, clientes e fechamento financeiro num só lugar, com os dados guardados no
próprio computador.

**[Baixar para Windows](https://github.com/igortavaresalves/launchtask-case/releases/latest)** ·
[Ver o case](https://igortavaresalves.github.io/launchtask-case/)

![Tela Hoje, com o timer, as tarefas do dia e o valor a cobrar no mês](screenshots/01-hoje.png)

| Kanban | Assistente |
| --- | --- |
| ![Quadro kanban com as demandas por etapa](screenshots/02-kanban.png) | ![Janela do assistente, com exemplos de comandos](screenshots/18-assistente.png) |

As telas usam dados fictícios de demonstração.

## Download e instalação

**Requisitos:** Windows 10 ou 11, 64 bits.

1. Abra a [última versão](https://github.com/igortavaresalves/launchtask-case/releases/latest) e
   baixe o arquivo que termina em `_x64-setup.exe`.
2. Abra o arquivo e siga o instalador.
3. Na primeira vez, o app pede só o seu nome. Não há conta nem login.

Para atualizar, instale a versão nova por cima. Antes, saia do LaunchTask pelo ícone perto do
relógio: botão direito › **Sair**. Seus dados continuam lá.

### "O Windows protegeu o computador"

O instalador ainda não tem assinatura digital, então o Windows pode mostrar esse aviso. Se você
baixou da página acima, clique em **Mais informações** e depois em **Executar assim mesmo**.

Em alguns computadores com Windows 11, o **Controle Inteligente de Aplicativos** bloqueia
programas sem assinatura e não oferece essa opção. Nesse caso, o LaunchTask ainda não pode ser
instalado ali. Não recomendamos desligar essa proteção só para isso.

### Conferir o arquivo (opcional)

Cada versão traz um `SHA256SUMS.txt`. No PowerShell, na pasta do download:

```powershell
Get-FileHash .\LaunchTask_*_x64-setup.exe -Algorithm SHA256
```

O resultado tem que ser igual ao do arquivo (maiúsculas e minúsculas não fazem diferença).

## Assistente de IA (opcional)

O assistente entende comandos como "pausa o timer" ou "cria a tarefa banner para a Acme",
digitados ou falados. **Sem as chaves abaixo, o resto do app funciona normalmente, inclusive sem
internet.**

Tudo fica em **Configurações › Assistente**:

1. **Chave da inteligência artificial**, para entender os comandos. Crie uma conta em
   [build.nvidia.com](https://build.nvidia.com), gere uma API Key (começa com `nvapi-`), cole no
   campo e clique em **Salvar e testar**.
2. **Chave da voz**, só para quem quer falar. Crie uma conta em
   [console.groq.com/keys](https://console.groq.com/keys), gere uma API Key (começa com `gsk_`),
   cole no campo e clique em **Salvar e testar**.
3. **Modelo:** já vem um escolhido. Para trocar, abra **Avançado: provedor e modelo**.
4. **Botão do mouse:** clique em **Escolher** e aperte um dos botões laterais do mouse. Ele passa
   a abrir o assistente em qualquer programa.
5. **Combinação de teclas:** o padrão é `Ctrl + Alt + Espaço`; troque se outro programa já usar.

NVIDIA e Groq são serviços de terceiros, com limites e regras próprios.

## Seus dados

- Clientes, demandas, horas e valores ficam **no seu computador**, com backup automático em
  `Documentos\LaunchTask\backups`.
- Ao usar o assistente, o texto do comando vai para a NVIDIA e, se você falar, o áudio vai para a
  Groq. Clientes, valores e anotações guardados no app não são enviados.
- As chaves ficam no banco de dados local, sem criptografia própria, e não entram na exportação de
  dados. Quem tiver acesso ao seu usuário do Windows ou aos seus backups pode lê-las.
