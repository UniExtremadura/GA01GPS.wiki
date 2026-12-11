<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Informe de Práctica 3: Desarrollo e Integración (GPS)</h1>
<h2>1. Cómo he trabajado con Git y Jira</h2>
<p>El grupo acordó seguir <strong>GitFlow</strong>: <code>main</code> para la versión final, <code>develop</code> como rama de integración y una rama <code>feature</code> por cada Historia de Usuario, con la clave de Jira en el nombre. En mi caso trabajé en estas ramas:</p>

Historia | Rama | Integración en develop
-- | -- | --
US-004 – Gestión de usuarios por administrador | feature/SCRUM-76-us-004-gestion-de-usuarios-por-administrador | merge --no-ff el 04/11
US-012 – Consulta de servicios | feature/SCRUM-28-US-012-Consulta-de-servicios | merge --no-ff el 04/11
US-007 – Consulta de entradas adquiridas | feature/SCRUM-43-US-007-Consulta-de-entradas-adquiridas | merge --no-ff el 04/11
US-018 – Adquisición simulada y gestión de merchandising | (ver retrospectiva) | commit hecho directamente sobre develop


<h2>4. Retrospectiva: qué hice mal y qué cambiaría</h2>
<p>Revisando el historial de GitHub con la corrección del profesor, el flujo <strong>no</strong> quedó bien. Estos son los fallos en los que tengo parte de responsabilidad:</p>
<ul>
<li><strong>Commits con la clave de la historia en lugar de la subtarea.</strong> Commits como <code>SCRUM-76 Subtareas de gestion de usuarios implementadas y verificadas</code> o <code>SCRUM-18 Completadas todas las subtareas de adquisicion simulada…</code> cierran varias subtareas de golpe. Por eso esas subtareas se quedaron sin horas propias en Jira. Lo correcto era un commit por subtarea, cada uno con su clave y su <code>#time</code>.</li>
<li><strong>Sin <code>#comment</code>.</strong> En mis commits el texto va suelto después de la clave, así que Jira no lo registra como comentario. El formato correcto es <code>SCRUM-XX #time 2h #comment Descripción del trabajo #done</code>.</li>
<li><strong>US-018 sin pasar por su rama.</strong> El commit de merchandising lo hice directamente sobre <code>develop</code> y no en <code>feature/SCRUM-48-US-018-…</code>. Como consecuencia, los commits que Javier hizo en esa rama (SCRUM-49, SCRUM-50 y SCRUM-51) nunca llegaron a <code>develop</code>.</li>
<li><strong>Árbol de commits sucio.</strong> Hice varios <code>git pull</code> sobre <code>develop</code> sin <code>--ff-only</code>, lo que generó merges automáticos del tipo <code>Merge branch 'develop' of https://github.com/... into develop</code> (por ejemplo los del 04/11). Además integraba mi rama en <code>develop</code> sin haber traído antes <code>develop</code> a la rama, de modo que los conflictos se resolvían en la propia <code>develop</code>.</li>
<li><strong><code>develop</code> no llegó a <code>main</code> antes de la entrega.</strong> La integración en <code>main</code> se hizo el 25/11, tarde y con un conflicto sin resolver en <code>Espacios/main.py</code>.</li>
<li><strong><code>__pycache__</code> subidos al repositorio</strong> por no tener un <code>.gitignore</code> desde el principio.</li>
</ul>
<p><strong>Qué haría distinto (y aplicamos en la corrección):</strong></p>
<ol>
<li><code>git config --global pull.ff only</code> para que un <code>pull</code> nunca cree merges automáticos.</li>
<li>Trabajar siempre en la rama de la historia y, antes de integrar, traer <code>develop</code> a la rama, resolver ahí los conflictos y después hacer el merge <code>--no-ff</code> en <code>develop</code>.</li>
<li>Un commit por subtarea, con su clave, <code>#time</code>, <code>#comment</code> y <code>#done</code>.</li>
<li>Integrar mediante <em>pull request</em> revisada por otro compañero, con <code>develop</code> y <code>main</code> protegidas.</li>
<li>Crear el <code>.gitignore</code> en el primer commit del proyecto.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>