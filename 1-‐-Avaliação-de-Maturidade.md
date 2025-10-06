Níveis de Maturidade:

* 0 → Inexistente <br>
* 1 → Inicial (Processos improvisados e não padronizados)<br>
* 2 → Estruturado <br>
* 3 → Otimizado <br>

<br>

## Report 

### Governança

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Strategy & Metrics | Não há métricas de segurança definidas. | Criar KPIs |              
| Policy & Compliance | Sem política de segurança formal. | Implementar política básica de segurança e mapear requisitos legais, como as normas LGPD. |
| Education & Guidance| Nenhum treinamento em secure coding. | Treinamentos anuais (ex.: OWASP Top 10 para devs)  |

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Falta de métricas, políticas e conscientização. 

<br>

### Design

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Threat Assessment | Nenhum threat modeling realizado. | Introduzir sessões de threat modeling (ex.: usando OWASP Threat Dragon). |              
| Security Requirements | Requisitos de segurança não são levantados. | Criar checklist básico (ex.: autenticação MFA, sanitização de inputs e etc).|
| Secure Architecture| Sem revisão de arquitetura segura. | Adotar padrões como zero trust e revisar permissões.|

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Arquitetura exposta a riscos e vazamento de dados.

<br>

### Implementação

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Secure Build | Dependências não são verificadas. Secrets hardcoded| Usar Trivy para SCA e GitGuardian para secrets management. |              
| Secure Deployment | Deploy manual sem validação de segurança. |Automatizar com GitHub Actions + ferramentas de validação de segurança.|
| Defect Management| Code review sem foco em segurança. | Adicionar checklist de segurança (ex.: OWASP ASVS)|

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Vulnerabilidades em código e configurações inseguras.

<br>

### Verificação

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Architecture Assessment | Não há threat modeling ou revisão de arquitetura.| Introduzir sessões de threat modeling (ex.: com OWASP Threat Dragon). |              
| Requirements-Driven Testing | Nenhum teste baseado em requisitos de segurança. |Criar checklist de requisitos.|
| Security Testing | Nenhum teste automatizado. | Implementar Semgrep (SAST) e OWASP ZAP ou Burp (DAST). |

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Falta de testes e gestão de vulnerabilidades.

<br>

### Operações

| Prática | Situação Atual | Recomendações |
|----|---|----|
| Incident Management | Sem processos definidos.| Criar plano (playbook) de resposta a incidentes (ex.: usar framework NIST SP 800-61) e definir SLA para correções. |              
| Environment Management | Logs expostos, sem DDoS protection. |Implementar planos contra ataques DDoS, criptografia de logs e revisar permissões (menor privilégio).|
| Operational Management | Monitoramento básico (CloudWatch) | Adicionar detecção de anomalias. |

Maturidade Atual: Nível 0 → 1 <br>
Problemas Críticos: Incidentes não documentados, Ambiente vulnerável e Gestão operacional frágil. 

<br><br>

## Roadmap

* Governança <br>
Criar política de segurança. Mapear dados pessoais e ajustar a política de privacidade. <br> 
Treinar equipe em OWASP Top 10 e LGPD. <br>

* Design & Implementação <br>
Realizar threat modeling do WorkSpace+. <br>
Adicionar checklist de segurança no code review. <br>

* Verificação <br>
Implementar SAST e DAST. <br>
Configurar SCA para scan de dependências. <br>

* Operações <br>
Criar plano (playbook) de resposta a incidentes. <br>
Hardening (WAF e encryption). 









