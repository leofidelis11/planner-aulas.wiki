# 🧪 Condições de Teste

Esta seção descreve as **condições de teste** derivadas das *User Stories* do sistema, detalhando os comportamentos esperados e as camadas onde os testes serão aplicados.

---

## 🗝️ US01 — Acesso ao sistema com login e senha
**Descrição:** Como instrutor, quero acessar o sistema com login e senha para ter acesso às funcionalidades da aplicação.

| ID       | Condição de Teste                                                                 | Resultado Esperado                                                                                       | Camada              |
|-----------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|---------------------|
| CT01.01   | Validar login com credenciais válidas                                            | O sistema deve autenticar o usuário e redirecionar para o painel principal.                             | UI / API            |
| CT01.02   | Verificar se a sessão permanece ativa após login bem-sucedido                    | O sistema deve manter o estado de autenticação até o logout manual ou expiração configurada.             | API / Banco de dados |

---

## 🗝️ US02 — Notificação de erro ao digitar credenciais incorretas
**Descrição:** Como instrutor, quero ser notificado caso digite credenciais incorretas para entender o motivo do erro.

| ID       | Condição de Teste                                                                 | Resultado Esperado                                                                           | Camada |
|-----------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|---------|
| CT02.01   | Validar login com credenciais inválidas                                          | O sistema deve exibir mensagem de erro informando que o login ou senha estão incorretos.                 | UI / API            |

---

## 📊 US03 — Marcar tema como concluído
**Descrição:** Como instrutor, quero marcar um tema como concluído para atualizar meu progresso automaticamente.

| ID       | Condição de Teste                                                                  | Resultado Esperado                                                                               | Camada |
|-----------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|---------|
| CT03.01   | Marcar tema como concluído                                                        | O sistema deve atualizar o status da aula          | UI / API |
| CT03.02   | Verificar persistência após marcação                                          | Ao recarregar a página, o status da aula deve permanecer atualizado.               | UI / Banco de dados |

---

## 📊 US04 — Desmarcar tema concluído
**Descrição:** Como instrutor, quero desmarcar um tema caso precise revisá-lo novamente.

| ID       | Condição de Teste                                                                | Resultado Esperado                                                                 | Camada |
|-----------|---------------------------------------------------------------------------------|------------------------------------------------------------------------------------|---------|
| CT04.01   | Desmarcar tema anteriormente concluído                                          | O sistema deve atualizar o status da aula       | UI / API |
| CT04.02   | Verificar persistência após desmarcação                                          | Ao recarregar a página, o status da aula deve permanecer atualizado.               | UI / Banco de dados |

---

## 📊 US05 — Atualização em tempo real da barra de progresso
**Descrição:** Como instrutor, quero ver a barra de progresso sendo atualizada em tempo real conforme marco as aulas.

| ID       | Condição de Teste                                                                 | Resultado Esperado                                                                             | Camada |
|-----------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|---------|
| CT05.01   | Marcar ou desmarcar temas em sequência                                           | A barra de progresso deve atualizar instantaneamente sem recarregar a página.                  | UI |
| CT05.02   | Testar sincronização de progresso entre dispositivos                             | O progresso atualizado em um dispositivo deve refletir nos demais ao logar num novo dispositivo.     | UI |

---

## 🧭 US06 — Expandir e colapsar seções
**Descrição:** Como instrutor, quero expandir e colapsar seções por ano e disciplina para facilitar a navegação.

| ID       | Condição de Teste                                                   | Resultado Esperado                                                         | Camada |
|-----------|--------------------------------------------------------------------|----------------------------------------------------------------------------|---------|
| CT06.01   | Clicar em uma seção para expandir                                  | A seção deve exibir a lista de disciplinas correspondentes.                 | UI      |
| CT06.02   | Clicar novamente para colapsar                                     | A seção deve ser recolhida, ocultando suas disciplinas internas.            | UI      |

---

## 🧭 US07 — Interface limpa e organizada
**Descrição:** Como instrutor, quero que a interface apresente uma estrutura limpa e organizada para facilitar o uso.

| ID       | Condição de Teste                                                | Resultado Esperado                                                   | Camada |
|-----------|-----------------------------------------------------------------|----------------------------------------------------------------------|---------|
| CT07.01   | Validar disposição dos elementos de navegação                   | Os elementos devem estar alinhados e equidistantes em todas as telas.   | UI      |
| CT07.02   | Testar responsividade da interface                              | A interface deve se adaptar corretamente a diferentes resoluções de tela.    | UI      |

---

## 💾 US08 — Salvamento automático do progresso
**Descrição:** Como instrutor, quero que o progresso das aulas seja salvo automaticamente para não perder informações.

| ID       | Condição de Teste                                                               | Resultado Esperado                                                                 | Camada |
|-----------|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------|---------|
| CT08.01   | Marcar tema como concluído e aguardar salvamento automático                    | O progresso deve ser persistido automaticamente no banco de dados.                 | API / Banco de dados |


---

## 💾 US09 — Recuperar progresso ao reabrir a aplicação
**Descrição:** Como instrutor, quero que o sistema recupere meu progresso ao reabrir a aplicação.

| ID       | Condição de Teste                                                     | Resultado Esperado                                                        | Camada |
|-----------|----------------------------------------------------------------------|---------------------------------------------------------------------------|---------|
| CT09.01   | Acessar novamente o sistema após fechamento                         | O sistema deve exibir o progresso salvo anteriormente.                    | API / Banco de dados |
| CT09.02   | Testar persistência em múltiplas sessões simultâneas                 | O progresso deve permanecer consistente em diferentes sessões de login.    | UI |

---

