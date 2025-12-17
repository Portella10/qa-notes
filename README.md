## 📚 Conceitos de Testes

Aqui você encontra um resumo dos principais conceitos sobre testes de software. **Clique em cada tópico para expandir e visualizar os detalhes**

<details> <summary>🛠 Tipos de Testes </summary> <br>

<details><summary>Teste Funcional</summary> Verifica se o sistema atende aos requisitos especificados. </details>

<details><summary>Teste Não Funcional</summary> Avalia aspectos como desempenho, segurança e usabilidade.</details>

<details><summary>Teste Manual</summary> Realizado sem automação, seguindo roteiros de testes.</details>

<details><summary>Teste Automatizado</summary> Utiliza scripts e ferramentas para execução automática.</details>

<details><summary>Teste de Unidade</summary> verificam componentes individuais da aplicação de forma isolada, garantindo que cada parte funcione corretamente.</details> 

<details><summary>Teste de Integração</summary> Analisam a comunicação entre diferentes módulos do sistema, como backend e frontend, serviços, APIs e bancos de dados.</details> 

<details><summary>Teste de Regressão</summary> Testes realizados após a adição ou modificação de funcionalidades para garantir que alterações no código não afetem o funcionamento anterior. Esse tipo de teste é frequentemente automatizado.</details>

<details><summary>Teste de Aceitação</summary> É realizado pelo cliente para verificar se tudo está funcionando conforme esperado.</details>
</details>


<details> <summary>🎭 Testes Caixa Branca e Caixa Preta</summary> <br>
  
<details><summary>Teste Caixa Branca</summary> O testador tem conhecimento do código-fonte e verifica a estrutura interna da aplicação.</details>

<details><summary>Teste Caixa Preta</summary> O testador não tem acesso ao código e avalia apenas as entradas e saídas do sistema.</details>

<details><summary>Teste Caixa Cinza</summary> Combina técnicas da caixa branca e preta, sendo útil para testes de segurança e integração.</details>
  
</details> <details> <summary>📌 Técnicas de Teste</summary><br>

<details><summary>Partição de Equivalência</summary> Divide os dados de entrada em grupos para testar um representante de cada grupo.</details>

<details><summary>Análise do Valor Limite</summary> Testa os extremos dos intervalos de entrada, onde erros são mais comuns.</details>

<details><summary>Tabela de Decisão</summary> Usa tabelas para mapear combinações de entradas e saídas esperadas.</details>

<details><summary>Transição de Estado</summary> Avalia como o sistema reage a diferentes estados e transições.</details>

<details><summary>Teste Exploratório</summary> O testador usa experiência e criatividade para encontrar falhas sem seguir roteiros fixos.</details>
</details>


<details> <summary>🛡 Teste de Segurança </summary><br>

<details><summary>Teste de Vulnerabilidade</summary> Identifica falhas de segurança exploráveis.</details>

<details><summary>Teste de Penetração (Pentest)</summary> Simula ataques para avaliar defesas.</details>

<details><summary>Teste de Autenticação</summary> Verifica controles de acesso e permissões.</details>

</details> <details> <summary>🚀 Teste de Performance </summary><br>
  
<details><summary>Teste de Carga</summary> Avalia o desempenho sob um número crescente de usuários.</details>

<details><summary>Teste de Estresse</summary> Testa os limites do sistema sob alto volume de requisições.</details>

<details><summary>Teste de Volume</summary> Analisa o impacto de grandes volumes de dados.</details>

</details>




## 📖 Erro, Falha e Defeito: Entendendo as Diferenças

No desenvolvimento de software e na engenharia de qualidade, os termos Erro, Falha e Defeito são comuns, mas possuem significados distintos. Compreender essas diferenças é essencial para garantir a qualidade de um sistema. 

<details> <summary>⚠️ Erro </summary>  
Um erro ocorre devido a uma **ação humana equivocada**, como um desenvolvedor que escreve um **código incorreto**, um testador que interpreta mal um requisito ou um usuário que insere dados errados.  
</details>

<details> <summary>❌ Falha </summary> 
A falha acontece quando o software não se **comporta como deveria**. Ela é o efeito visível de um erro, como um botão que não responde ou um relatório que exibe dados incorretos.
</details>

<details> <summary> 🛠 Defeito </summary>  
O defeito é a causa raiz da falha. Geralmente, trata-se de um problema no **código-fonte**, como uma lógica errada em um cálculo ou uma regra de negócio mal implementada.  
</details>

### 🔍 **Resumo**  
- **Erro** → Ação humana incorreta  
- **Defeito** → Código incorreto  
- **Falha** → Problema no funcionamento do software  

---

## 🛠 Tecnologias & Ferramentas  

| 💻 Testes Web | 🤖 Mobile | 🔗 API | ⚡ Performance | 🔒 Security | 🔄 CI/CD |  
|--------------|----------|--------|-------------|-------------|-----------|  
| Cypress | Appium | Postman | JMeter | OWASP ZAP | GitHub Actions |  
| Playwright | Maestro | REST Assured | K6 | Burp Suite | Jenkins |  
| Selenium | Espresso | CodeceptJS | Wiremock | Nmap | GitLab CI |  

---
