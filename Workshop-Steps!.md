Load the sample **Movies** Graph and follow along!
//finding **Tom**
```
MATCH (p:Person {name: "Tom Hanks"})
RETURN p;
```
```
MATCH (p:Person)
WHERE p.name = "Tom Hanks"
RETURN p;
```
```
MATCH (p:Person WHERE p.name = "Tom Hanks")
RETURN p;
```
//how do I know whether they're all equivalent? use **PROFILE** to check the query execution plan generated
```
PROFILE 
MATCH (p:Person {name: "Tom Hanks"})
RETURN p;
```
```
PROFILE 
MATCH (p:Person)
WHERE p.name = "Tom Hanks"
RETURN p;
```
```
PROFILE 
MATCH (p:Person WHERE p.name = "Tom Hanks")
RETURN p;
```
//what if I do not want my query to execute and still be able to see the query execution plan? Use **EXPLAIN**
```
EXPLAIN 
MATCH (p:Person {name: "Tom Hanks"})
RETURN p;
```
//how many one hop patterns have **Tom Hanks** as their starting point?
```
MATCH (:Person {name: "Tom Hanks"})-[]->()
RETURN count(*);
```
```
MATCH (:Person {name: "Tom Hanks"})-[]-()
RETURN count(*);
```
```
MATCH (:Person {name: "Tom Hanks"})--()
RETURN count(*);
```
//how many one hop patterns have **Tom Hanks** as a starting point and a **Movie** node as the endpoint?
```
MATCH (:Person {name: "Tom Hanks"})-[]->(:Movie)
RETURN count(*);
```
//did you notice the double in the results? why is there a double?
```
MATCH (p:Person {name: "Tom Hanks"})-[]->(x:Movie)
RETURN p.name, x.title;
```
//fetching graph elements
```
MATCH (p:Person {name: "Tom Hanks"})-[x:ACTED_IN]->(m:Movie)
RETURN p.name, x.roles, m.title;
```
//so we count again ... but what are we counting?
//try count(p), count(m), ... does it make any difference?
```
MATCH (p:Person {name: "Tom Hanks"})-[x:ACTED_IN|DIRECTED]->(m:Movie)
RETURN p.name, count(x);
```
//how about now?
```
MATCH (p:Person {name: "Tom Hanks"})-[x:ACTED_IN|DIRECTED]->(m:Movie)
RETURN p.name, count(DISTINCT m);
```
//fetch all directors
```
MATCH (p:Person)-[:DIRECTED]->()
RETURN p.name;
```
```
MATCH (p:Person)-[:DIRECTED]->()
RETURN DISTINCT p.name;
```
```
MATCH (p:Person)
WHERE EXISTS { (p)-[:DIRECTED]->() }
RETURN p.name;
```
```
MATCH (p:Person WHERE EXISTS { (p)-[:DIRECTED]->() })
RETURN p.name;
```
//...with the movies they directed
```
MATCH (p:Person)-[:DIRECTED]->(m:Movie)
RETURN p.name AS director, COLLECT(m.title) AS moviesDirected;
```
//if a property does not have a value identified with it, you simply do not create it! and here is how you find such nodes
```
MATCH (p:Person)
WHERE p.born IS NULL
RETURN p.name;
```
```
MATCH (m:Movie)
WHERE m.tagline IS NULL
RETURN m.title;
```
//use of **COLLECT** and **COUNT** - aggregation functions
```
MATCH (m:Movie {title: "The Matrix"})<-[:ACTED_IN]-(p:Person)
RETURN m.title AS title, collect(p.name) AS cast, count(p) AS sizecast;
```
```
MATCH (m:Movie)<-[:ACTED_IN]-(p:Person)
WITH m.title AS title, m.released AS released, collect(p.name) AS cast
RETURN title, released, cast, size(cast) AS sizecast;
```
```
MATCH (m:Movie)<-[:ACTED_IN]-(p:Person)
WITH m.title AS title, m.released AS released, collect(p.name) AS cast
ORDER BY size(cast) DESC
WHERE size(cast) > 5
RETURN title, released, cast, size(cast) AS sizecast;
```
```
MATCH (m:Movie)<-[:ACTED_IN]-(p:Person)
WITH m.title AS title, m.released AS released, collect(p.name) AS cast
WHERE size(cast) > 5
RETURN title, released, cast, size(cast) AS sizecast
ORDER BY sizecast DESC;
```
```
MATCH (m:Movie)<-[:ACTED_IN]-(p:Person)
WITH m.title AS title, m.released AS released, collect(p.name) AS cast
WHERE size(cast) > 5
RETURN title, released, cast, size(cast) AS sizecast
ORDER BY sizecast DESC
LIMIT 3;
```

//use of **pattern comprehension** (**OPTIONAL MATCH** + **COLLECT**)

//find me persons with the number of movies possibly acted in and possibly directed
//find me persons with the number of movies possibly acted in and possibly directed... do you see the flaw in the query?
```
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WITH p, count(m) AS acts
MATCH (p)-[:DIRECTED]->(m:Movie)
RETURN p.name AS person, acts, count(m) AS directs;
```

//use of **OPTIONAL MATCH**
```
MATCH (p:Person)
OPTIONAL MATCH (p)-[:ACTED_IN]->(m:Movie)
WITH p, count(m) AS acts
OPTIONAL MATCH (p)-[:DIRECTED]->(m:Movie)
RETURN p.name AS person, acts, count(m) AS directs;
```

//use of **pattern comprehension** (**OPTIONAL MATCH** + **COLLECT**)
```
MATCH (p:Person)
RETURN p.name AS person, 
 size([(p)-[:ACTED_IN]->(m:Movie) | m]) AS acts,
 size([(p)-[:DIRECTED]->(m:Movie) | m]) AS directs;
```
//use of **count store** - more efficient
```
PROFILE
MATCH (p:Person)
RETURN p.name AS person, 
 size([(p)-[a:ACTED_IN]->() | a]) AS acts,
 size([(p)-[d:DIRECTED]->() | d]) AS directs;
```
```
PROFILE
MATCH (p:Person)
RETURN p.name, 
 size((p)-[:ACTED_IN]->()) AS acts,
 size((p)-[:DIRECTED]->()) AS directs;
```

//use of **OPTIONAL MATCH**
```
MATCH (p:Person)
OPTIONAL MATCH (p)-[:ACTED_IN]->(m:Movie)
WITH p, count(m) AS acts
OPTIONAL MATCH (p)-[:DIRECTED]->(m:Movie)
RETURN p.name AS person, acts, count(m) AS directs;
```

//did **Tom** act with **Tom** ?
```
MATCH (p1:Person)-[a1:ACTED_IN]->(m:Movie)<-[a2:ACTED_IN]-(p2:Person)
WHERE p1.name = "Tom Hanks"
AND p2.name = "Tom Cruise"
RETURN p1.name, a1.roles, p2.name, a2.roles, m.title;
```
//did **Tom** act with **Kevin** ?
```
MATCH (p1:Person)-[a1:ACTED_IN]->(m:Movie)<-[a2:ACTED_IN]-(p2:Person)
WHERE p1.name = "Tom Hanks"
AND p2.name = "Kevin Bacon"
RETURN p1.name, a1.roles, p2.name, a2.roles, m.title;
```
//who should play with **Tom** - a recommendation!
```
MATCH (tom:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m1:Movie)<-[:ACTED_IN]-(coActor:Person)-[:ACTED_IN]->(m2:Movie)<-[:ACTED_IN]-(coCoActor:Person)
WHERE NOT (tom)-[:ACTED_IN]->()<-[:ACTED_IN]-(coCoActor)
AND tom <> coCoActor
RETURN coCoActor.name AS recommendedActor, collect(DISTINCT coActor.name) AS commonCoActor, count(DISTINCT coActor.name) AS strength 
ORDER BY strength DESC;
```

//who must introduce **Tom Hanks** to **Tom Cruise**?
```
MATCH (hanks:Person {name:"Tom Hanks"})-[:ACTED_IN]->(m1)<-[:ACTED_IN]-(coActors),
      (coActors)-[:ACTED_IN]->(m2)<-[:ACTED_IN]-(cruise:Person {name:"Tom Cruise"})
RETURN hanks, m1, coActors, m2, cruise
```

//patterns - observe how many paths returned, when you anchor a known start point and when you do not
```
MATCH path=(a1:Person)-[:ACTED_IN]->(:Movie {title: 'Cast Away'})<-[:ACTED_IN]-(a2:Person)
RETURN path;
```
```
MATCH path=(a1:Person {name:'Tom Hanks'})-[:ACTED_IN]->(:Movie {title: 'Cast Away'})<-[:ACTED_IN]-(a2:Person)
RETURN path;
```
```
MATCH path=(a1:Person)-[:ACTED_IN]->(:Movie {title: 'That Thing You Do'})<-[:ACTED_IN]-(a2:Person)
RETURN path;
```
```
MATCH path=(a1:Person {name:'Tom Hanks'})-[:ACTED_IN]->(:Movie {title: 'That Thing You Do'})<-[:ACTED_IN]-(a2:Person)
RETURN path;
```
//patterns! are these all the same?
```
MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)<-[:ACTED_IN]-(p2:Person),(m)<-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;
```
```
MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)<-[:ACTED_IN]-(p2:Person)
MATCH (m)<-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;
```
```
MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)
MATCH (m)<-[:ACTED_IN]-(p2:Person)
MATCH (m)<-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;
```
//...so how do we disambiguate?
```
MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)<-[:ACTED_IN]-(p2:Person)
MATCH (m)<-[:ACTED_IN]-(p3:Person)
WHERE p1 <> p3 AND p2 <> p3
RETURN p1.name, p2.name, p3.name;
```
```
MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)
MATCH (m)<-[:ACTED_IN]-(p2:Person)
MATCH (m)<-[:ACTED_IN]-(p3:Person)
WHERE p1 <> p2 AND p1 <> p3 AND p2 <> p3 
RETURN p1.name, p2.name, p3.name;
```
//how many results will this query return?
```
MATCH ()-[x:ACTED_IN {roles: ["Mr. White"]}]-() RETURN x;
```
```
MATCH (x)-[ai:ACTED_IN {roles: ["Mr. White"]}]-(y) RETURN x.name, x.title, ai.roles, y.name, y.title;
```
```
MATCH (x)-[ai:ACTED_IN {roles: ["Mr. White"]}]->(y) RETURN x.name, x.title, ai.roles, y.name, y.title;
```
//fetch me a **Shortest Path** between two persons either actors/directors
```
MATCH path = shortestPath((:Person {name:'Kevin Bacon'})-[:ACTED_IN|DIRECTED*]-(:Person {name:'Clint Eastwood'})) 
RETURN path;
```
//what does **LinkedIn** for Kevin Bacon look like?
```
MATCH (kevin:Person {name:"Kevin Bacon"})
MATCH (oth:Person)
WHERE kevin <> oth AND EXISTS{ (oth)-[:ACTED_IN|DIRECTED]->() }
WITH kevin, oth, shortestPath((kevin)-[:ACTED_IN|DIRECTED*]-(oth)) AS path
WITH kevin, oth, length(path) AS hops,
[x IN NODES(path) WHERE x <> kevin AND x <> oth AND
LABELS(x)=['Person']|x] AS mutualConnections
WHERE hops > 1
WITH kevin, oth, size(mutualConnections) AS sizeMutualConnections, mutualConnections
ORDER BY sizeMutualConnections ASC
RETURN sizeMutualConnections+1 AS level, COLLECT(oth.name) AS connections,
[y IN mutualConnections | y.name] AS mutualConnections;
```
//**map projection** (+ **pattern comprehension**)
```
MATCH (m:Movie)
WHERE EXISTS(()-[:REVIEWED]->(m))
RETURN
m { .title,
.released,
actors: [(a:Person)-[:ACTED_IN]->(m)| a.name],
directors: [(d:Person)-[:DIRECTED]->(m)| d.name],
producers: [(p:Person)-[:PRODUCED]->(m)| p.name],
script: [(s:Person)-[:WROTE]->(m)| s.name],
reviews:
apoc.coll.sortMaps([(:Person)-[r:REVIEWED]->(m)| r {.rating,
.summary}], "rating")[..5]
} AS movie
LIMIT 5;
```
//unbounded paths - word of caution - check progressively on number of paths returned because there could just be millions of them!
```
MATCH sg=(p:Person {name: 'Tom Cruise'})-[:ACTED_IN|DIRECTED*1..3]-(p2:Person {name: 'Kevin Bacon'}) 
RETURN count(sg);
```
```
MATCH sg=(p:Person {name: 'Tom Cruise'})-[:ACTED_IN|DIRECTED*1..5]-(p2:Person {name: 'Kevin Bacon'}) 
RETURN count(sg);
```
```
MATCH sg=(p:Person {name: 'Tom Cruise'})-[:ACTED_IN|DIRECTED*1..17]-(p2:Person {name: 'Kevin Bacon'}) 
RETURN count(sg);
```
//creating **John Doe** (if you do not have **CONSTRAINTS** defined, CREATE will **not** ensure uniqueness)
```
CREATE (:Person {name: "John Doe"});
```
//finding and deleting **John Doe**
```
MATCH (p:Person {name: "John Doe"})
DELETE p;
```
//attaching **John Doe** to **The Matrix**
```
MATCH (m:Movie {title: "The Matrix"})
CREATE pattern=(:Person {name: "John Doe"})-[:ACTED_IN
{roles: ["Himself"]}]->(m)
RETURN pattern;
```
//deleting **John Doe** and its relationship
```
MATCH (p:Person {name: "John Doe"})
DETACH DELETE p;
```