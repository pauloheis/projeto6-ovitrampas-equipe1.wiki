<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guia de contribuição</h1>
<p>Este guia mantém o repositório limpo e o histórico fácil de entender. Vale para todos os integrantes.</p>
<h2>1. Regra de ouro</h2>
<p><strong>Ninguém faz commit direto na <code>main</code>.</strong> A <code>main</code> sempre deve estar funcionando e pronta para demonstração. Todo trabalho acontece em uma branch própria e entra por Pull Request (PR).</p>
<h2>2. Branches</h2>

Branch | Para quê | Vida
-- | -- | --
main | Código estável, demonstrável. Protegida | Permanente
feat/<assunto> | Nova funcionalidade (ex.: feat/upload-foto) | Curta
fix/<assunto> | Correção de bug (ex.: fix/validacao-upload) | Curta
ml/<assunto> | Experimentos e modelos (ex.: ml/baseline-yolo) | Curta
docs/<assunto> | Documentação, ADRs, diagramas (ex.: docs/adr-006) | Curta
chore/<assunto> | Configuração, dependências, CI (ex.: chore/docker-compose) | Curta


<p>Exemplos: <code>feat: adiciona endpoint de upload de foto</code> · <code>fix: corrige validação do tamanho da imagem</code> · <code>docs: registra ADR-005</code>.</p>
<p>Um commit = uma ideia. Evite "ajustes", "mudanças" e "teste".</p>
<h2>5. Pull Requests</h2>
<ul>
<li>Título claro, descrição do que mudou e por quê.</li>
<li>Vincule a tarefa: <code>Closes #12</code>.</li>
<li>PR <strong>pequeno</strong> (idealmente menos de ~400 linhas alteradas).</li>
<li>No mínimo <strong>1 aprovação</strong> de outra pessoa antes de entrar na <code>main</code>.</li>
<li>Os testes/verificações automáticas devem passar.</li>
<li>Quem abriu o PR <strong>não</strong> aprova o próprio PR.</li>
</ul>
<h2>6. O que nunca entra no repositório</h2>
<ul>
<li><strong>Senhas, chaves, tokens e o arquivo <code>.env</code>.</strong> Use variáveis de ambiente e mantenha apenas o <code>.env.example</code> (sem valores reais). Se algo vazar, considere a credencial comprometida e troque-a.</li>
<li><strong>Fotos de palhetas e datasets grandes.</strong> Guardar fora do Git (armazenamento do grupo) e documentar onde estão e como obtê-los.</li>
<li><strong>Pesos de modelos treinados</strong> (<code>.pt</code>, <code>.onnx</code> etc.), pelo mesmo motivo.</li>
<li><strong>Dados pessoais de moradores</strong>, nem de teste real.</li>
<li><strong>Saídas pesadas de notebooks.</strong> Limpe as saídas antes de commitar (ex.: ferramenta <code>nbstripout</code>).</li>
<li>Pastas geradas: <code>__pycache__/</code>, <code>node_modules/</code>, <code>.venv/</code> (use o <code>.gitignore</code>).</li>
</ul>
<h2>7. Tarefas e quadro Scrum</h2>
<p>Cada tarefa da sprint é uma <strong>Issue</strong> no GitHub, com responsável e pontos, organizada no quadro (GitHub Projects). A branch e o PR citam o número da Issue.</p>
<h2>8. Marcos</h2>
<p>Ao fim de cada sprint, a <code>main</code> recebe uma <strong>tag</strong> (ex.: <code>v0.3.0</code> para a Sprint 3). Isso gera evidência de entrega.</p></body></html><!--EndFragment-->
</body>
</html>