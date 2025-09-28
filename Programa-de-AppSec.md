# Programa de AppSec na NoteSecure

Níveis de Maturidade:

* 0 → Inexistente <br>
* 1 → Inicial (Processos improvisados e não padronizados)<br>
* 2 → Estruturado <br>
* 3 → Otimizado <br>

## 1ª Fase: Avaliação de maturidade - Report

### Governança

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Strategy & Metrics | Não há métricas de segurança definidas. | Criar KPIs |              
| Policy & Compliance | Sem política de segurança formal. | Implementar política básica de segurança e mapear requisitos legais, como as normas LGPD. |
| Education & Guidance| Nenhum treinamento em secure coding. | Treinamentos anuais (ex.: OWASP Top 10 para devs)  |

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Falta de métricas, políticas e conscientização.


### Design

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Threat Assessment | Nenhum threat modeling realizado. | Introduzir sessões de threat modeling (ex.: usando OWASP Threat Dragon). |              
| Security Requirements | Requisitos de segurança não são levantados. | Criar checklist básico (ex.: autenticação MFA, sanitização de inputs e etc).|
| Secure Architecture| Sem revisão de arquitetura segura. | Adotar padrões como zero trust e revisar permissões.|

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Arquitetura exposta a riscos e vazamento de dados.


### Implementação

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Secure Build | Dependências não são verificadas. Secrets hardcoded| Usar Trivy para SCA e GitGuardian para secrets management. |              
| Secure Deployment | Deploy manual sem validação de segurança. |Automatizar com GitHub Actions + ferramentas de validação de segurança.|
| Defect Management| Code review sem foco em segurança. | Adicionar checklist de segurança (ex.: OWASP ASVS)|

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Vulnerabilidades em código e configurações inseguras.

### Verificação

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Architecture Assessment | Não há threat modeling ou revisão de arquitetura.| Introduzir sessões de threat modeling (ex.: com OWASP Threat Dragon). |              
| Requirements-Driven Testing | Nenhum teste baseado em requisitos de segurança. |Criar checklist de requisitos.|
| Security Testing | Nenhum teste automatizado. | Implementar Semgrep (SAST) e OWASP ZAP ou Burp (DAST). |

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Falta de testes e gestão de vulnerabilidades.

### Operações

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Incident Management | Sem processos definidos.| Criar plano (playbook) de resposta a incidentes (ex.: usar framework NIST SP 800-61) e definir SLA para correções. |              
| Environment Management | Logs expostos, sem DDoS protection. |Implementar planos contra ataques DDoS, criptografia de logs e revisar permissões (menor privilégio).|
| Operational Management | Monitoramento básico (CloudWatch) | Adicionar detecção de anomalias. |

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Incidentes não documentados, Ambiente vulnerável e Gestão operacional frágil. <br><br>


## 1ª Fase: Avaliação de Maturidade - Roadmap

* Governança <br>
Criar política de segurança. Mapear dados pessoais e ajustar a política de privacidade. <br> 
Treinar equipe em OWASP Top 10 e LGPD. <br>

* Design & Implementação <br>
Realizar threat modeling do WorkSpace+. <br>
Adicionar checklist de segurança no code review. <br>

* Verificação
Implementar SAST e DAST. <br>
Configurar SCA para scan de dependências. <br>

* Operações <br>
Criar plano (playbook) de resposta a incidentes. <br>
Hardening (WAF e encryption). <br><br>


***

## 2ª Fase: Secure By Design - Threat Modeling (modelagem de ameaças)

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








