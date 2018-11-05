sudo gedit '/etc/neo4j/neo4j.conf'-dbms.directories.import-Line222-224,Line1-10
Queries
CREATE (pl:PL{name:'ProgrammingLanguage'}),(C:LanguageType{name:'C'}),(Java:LanguageType{name:'Java'}),(Python:LanguageType{name:'python'})

MATCH (C:LanguageType),(pl:PL)
WHERE pl.name = "ProgrammingLanguage" AND C.name = "C"
CREATE (C)-[r:isA]->(pl)
RETURN type(r)

MATCH (Java:LanguageType),(pl:PL)
WHERE pl.name = "ProgrammingLanguage" AND Java.name = "Java"
CREATE (Java)-[r:isA]->(pl)
RETURN type(r)

MATCH (Python:LanguageType),(pl:PL)
WHERE pl.name = "ProgrammingLanguage" AND Python.name = "python"
CREATE (Python)-[r:isA]->(pl)
RETURN type(r)

LOAD CSV WITH HEADERS FROM "file:///home/cgi/Documents/javaConcepts1.csv" AS row 
CREATE(n:Concept{node_id:row.node_id,name:row.name})

LOAD CSV WITH HEADERS FROM "file:///home/cgi/Documents/javaConcepts1.csv" AS row 
MATCH(c:Concept{node_id:row.node_id}),(p:Concept{node_id:row.parent_node_id})	
CREATE (c)-[r:isSubPartOf{relation:row.parent_relation}]->(p)

LOAD CSV WITH HEADERS FROM "file:///home/cgi/Documents/javaConcepts1.csv" AS row 
MATCH(concept:Concept{node_id:row.parent_node_id}),(parent:LanguageType),(other:Concept{node_id:row.node_id})
WHERE NOT (concept)-[:isSubPartOf]->(other) AND parent.name='Java'
CREATE(concept)-[r:isPartOf]->(parent) 
RETURN r;

