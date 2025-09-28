## Secure By Design - Threat Modeling (modelagem de ameaças)

A metodologia utilizada será o modelo STRIDE, desenvolvido pela Microsoft, que identifica e categoriza ameaças de segurança em sistemas.

| Tipo | Controle de Segurança | 
|----|---|
| Spoofing | Authentication|               
| Tampering | Integrity |
| Repudiation | Non-Repudiation |
| Information Disclosure | Confidentiality|               
| Denial of Service | Availability |
| Elevation of Privilege | Authorization |

<br>

WorkSpace+ AI Assistant

Versão: 1.0 <br>
Descrição: Um assistente de IA que acessa documentos para gerar insights e automatizar tarefas.

Diagrama de Fluxo de Dados (arquitetura):

![Threat Modeling](https://github.com/allecosta/NoteSecure/blob/master/assets/doc/img/threat-modeling.png)

<br>

### 1 - User (Client)

| ID | Descrição | 
|----|---|
| T01 | User|              
| Risco | Usuário malicioso se passando por outro. <br> Manipulação de requisições no lado cliente. <br> Dados sensíveis expostos no dispositivo. <br> Envio massivo de requisições automatizadas.|
| Impacto | Médio / Alto |
| STRIDE | Spoofing - Tampering - Information Disclosure - DoS| <br>  


| Security Controls |  | 
|----|---|
| ID | Descrição |              
| Mitigações | MFA + OAuth2 <br> TLS <br> Validação de input no backend <br> Rate limiting por IP/token|
| Threat | User| <br>

<br>

### 2 - Device Web/App (Frontend)

| ID | Descrição | 
|----|---|
| T02 | Device Web/App|              
| Risco | Manipulação do código front-end. <br> Exibição de dados para o usuário errado. <br> Ações do usuário sem registro adequado no backend. <br> 
| Impacto | Médio / Alto |
| STRIDE | Tampering - Information Disclosure - Repudiation| <br>  


| Security Controls |  | 
|----|---|
| ID | Descrição |              
| Mitigações | CSP (Content Security Policy) <br> Controle de sessão <br> Logging das ações com timestamp e ID de usuário |
| Threat | Device Web/App| <br>

<br>

### 3. Authentication & Authorization API (Backend)

| ID | Descrição | 
|----|---|
| T03 | Authentication & Authorization API |              
| Risco | Token forjado ou reutilizado. <br> Vazamento de tokens e perfis. <br> Concessão indevida de permissões. <br> 
| Impacto | Médio / Alto |
| STRIDE | Spoofing - Information Disclosure - Elevation of Privilege| <br>  


| Security Controls |  | 
|----|---|
| ID | Descrição |              
| Mitigações | JWT assinado com expiração curta <br> Revogação de tokens <br> RBAC ou ABAC bem definido |
| Threat | Authentication & Authorization API | <br>

<br>

### 4. AI Assistant Service (Backend)

| ID | Descrição | 
|----|---|
| T04 | AI Assistant Service |              
| Risco | Vazamento de conteúdo dos documentos ou respostas da IA. <br> Usuário nega ter feito requisições à IA. <br> Manipulação do prompt ou resposta.  Requisições sem validação de identidade |<br> 
| Impacto | Médio / Alto |
| STRIDE | Information Disclosure - Repudiation - Tampering - Spoofing| <br>  


| Security Controls |  | 
|----|---|
| ID | Descrição |              
| Mitigações | Criptografia de logs sensíveis <br> Assinatura de logs (non-repudiation) <br> Sanitização de entrada e saída do prompt <br> Logging detalhado de cada requisição |
| Threat | AI Assistant Service | <br>

<br>

### 5. Document Storage (Backend)

| ID | Descrição | 
|----|---|
| T05 | Document Storage |              
| Risco | Acesso não autorizado a documentos. <br> Alteração ou substituição de documentos. <br> Vazamento de arquivos. <br> Acesso a documentos de outros usuários |
| Impacto | Alto |
| STRIDE | Spoofing - Tampering - Information Disclosure - Elevation of Privilege| <br>  


| Security Controls |  | 
|----|---|
| ID | Descrição |              
| Mitigações | Auditoria de acesso <br> Assinatura digital para integridade <br> Criptografia em repouso (AES-256) <br> Controle ACL por usuário/documento |
| Threat | Document Storage | <br>

<br>

### 6. Audit Log Service (Backend)

| ID | Descrição | 
|----|---|
| T06 | Audit Log Service |              
| Risco | Logs ausentes ou manipuláveis. <br> Edição de logs para esconder rastros. <br> Logs com dados sensíveis não mascarados. <br> 
| Impacto | Médio / Alto |
| STRIDE | Repudiation - Tampering - Information Disclosure| <br>  


| Security Controls |  | 
|----|---|
| ID | Descrição |              
| Mitigações | Imutabilidade de logs <br> Criptografia e integridade (hash + assinatura) <br> Mascaramento de dados sensíveis |
| Threat | Audit Log Service | <br>

<br>

### 7. User Profile Service (Backend)

| ID | Descrição | 
|----|---|
| T07 | User Profile Service |              
| Risco | Vazamento de perfil do usuário. <br> Alteração indevida de permissões no perfil. <br> Mudança de perfil sem registro auditável. <br> 
| Impacto | Médio / Alto |
| STRIDE | Information Disclosure - Elevation of Privilege - Repudiation| <br>  


| Security Controls |  | 
|----|---|
| ID | Descrição |              
| Mitigações | Controle de acesso interno <br> Política de acesso mínimo (least privilege) <br> Logs de mudanças em perfis |
| Threat | User Profile Service | <br>

<br>

### 8. AI Model Inference (Backend)

| ID | Descrição | 
|----|---|
| T08 | AI Model Inference |              
| Risco | Respostas com dados sensíveis inesperados. <br> Modificação maliciosa do modelo ou do ambiente de execução. <br> Abuso com prompts pesados ou looping de chamadas. <br> 
| Impacto | Médio / Alto |
| STRIDE | Information Disclosure - Tampering - DoS| <br>  


| Security Controls |  | 
|----|---|
| ID | Descrição |              
| Mitigações | Controle de conteúdo via pós-processamento <br> Execução em contêiner/sandbox <br> AI Model Inference |
| Threat | AI Model Inference | <br>