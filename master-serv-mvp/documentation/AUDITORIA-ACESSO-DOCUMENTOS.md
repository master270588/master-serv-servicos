# Segurança — auditoria de acesso a documentos privados

## Alteração desta etapa
Os downloads de documentos de prestadores agora geram eventos em `audit_events`:
- `provider_document.owner_downloaded`: prestador acessa o próprio documento após aprovação e verificação.
- `provider_document.admin_downloaded`: administrador autorizado abre documento já verificado para análise.

O evento registra ator, tipo/ID do documento e horário criado pelo banco. O endpoint administrativo passa explicitamente a identidade autenticada do administrador ao serviço. A autorização por papel e o bloqueio de arquivos ainda não verificados permanecem no backend.

## Limites conhecidos
- A alteração foi publicada no GitHub, mas não foi compilada nem testada nesta execução; o status de CI do commit ainda não apresentou verificações.
- Listagens de documentos ainda não geram evento de auditoria nesta alteração.
- IP, user-agent e request ID não são preenchidos por estes dois eventos.
- O scanner ClamAV é executado por script operacional; ainda é necessário configurar e monitorar sua execução recorrente, alertas e fila de falhas no ambiente de produção.
- O armazenamento deve continuar privado, com credenciais restritas e sem URL pública de objeto.
- Logs não devem conter conteúdo dos documentos, senhas, tokens ou dados pessoais desnecessários.

## Critérios antes da produção
1. Testar download próprio: somente proprietário, documento limpo e aprovado.
2. Testar download administrativo: somente papéis admin/super_admin e documento limpo.
3. Confirmar eventos no banco para ambos os acessos.
4. Confirmar negação de acesso cruzado entre prestadores.
5. Executar build, testes unitários e testes de integração.
6. Definir retenção e acesso aos registros de auditoria conforme política LGPD.
