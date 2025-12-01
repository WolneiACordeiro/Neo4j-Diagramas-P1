# Sistema de Recomendação de Filmes com Neo4j

Este projeto demonstra a modelagem e implementação de um sistema de recomendação de filmes utilizando **Neo4j**.

## 1. Modelo de Dados

O diagrama abaixo ilustra os nós (`Person`, `Movie`, `Genre`) e os relacionamentos (`WATCHED`, `ACTED_IN`, `DIRECTED`, `IN_GENRE`) utilizados no projeto.

![Diagrama do Grafo](prediagrama.png)

## 2. Configuração do Banco de Dados (Seed)

```cypher
// --- CONSTRAINTS (Restrições de Unicidade) ---
CREATE CONSTRAINT Person IF NOT EXISTS FOR (p:Person) REQUIRE p.personName IS UNIQUE;
CREATE CONSTRAINT Movie IF NOT EXISTS FOR (m:Movie) REQUIRE m.movieName IS UNIQUE;
CREATE CONSTRAINT Genre IF NOT EXISTS FOR (g:Genre) REQUIRE g.genreName IS UNIQUE;

// --- CRIAÇÃO DOS NÓS ---

// Usuários
CREATE (:Person:User {personName: 'Murilo Melo Correia'});
CREATE (:Person:User {personName: 'Kaua Almeida Castro'});
CREATE (:Person:User {personName: 'Livia Castro Azevedo'});
CREATE (:Person:User {personName: 'Mario Conteiras Dias'});
CREATE (:Person:User {personName: 'Guilherme Ribeiro Costa'});

// Atores
CREATE (:Person:Actor {personName: 'Julia Hofmann'});
CREATE (:Person:Actor {personName: 'Molly Embry'});
CREATE (:Person:Actor {personName: 'Jeremy Grattan'});

// Diretores
CREATE (:Person:Director {personName: 'Polla Timayev'});
CREATE (:Person:Director {personName: 'Bitsi Korgay'});

// Filmes
CREATE (m:Movie {movieName: 'Fúria Orbital: O Último Salto'});
CREATE (m:Movie {movieName: 'A Vingança dos Pais de Pet'});
CREATE (m:Movie {movieName: 'O Peso Silencioso da Montanha'});
CREATE (m:Movie {movieName: 'Ecos de Chronos'});
CREATE (m:Movie {movieName: 'A Casa dos Murmúrios Secos'});
CREATE (m:Movie {movieName: 'Café da Meia-Noite em Lisboa'});
CREATE (m:Movie {movieName: 'A Cidade Perdida de Aethelgard'});
CREATE (m:Movie {movieName: 'O Padrão Sombra'});
CREATE (m:Movie {movieName: 'As Crônicas da Lua Partida'});
CREATE (m:Movie {movieName: 'O Império Invisível dos Microplásticos'});

// Gêneros
CREATE (:Genre {genreName:'Ação'});
CREATE (:Genre {genreName: 'Comédia'});
CREATE (:Genre {genreName: 'Drama'});
CREATE (:Genre {genreName: 'Ficção Científica'});
CREATE (:Genre {genreName: 'Terror'});
CREATE (:Genre {genreName: 'Romance'});
CREATE (:Genre {genreName: 'Aventura'});
CREATE (:Genre {genreName: 'Suspense'});
CREATE (:Genre {genreName: 'Fantasia'});
CREATE (:Genre {genreName: 'Documentário'});

// --- CRIAÇÃO DOS RELACIONAMENTOS ---

// Movie -> Genre
MATCH (m:Movie {movieName: 'Fúria Orbital: O Último Salto'}) MATCH (g:Genre {genreName: 'Ação'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName: 'A Vingança dos Pais de Pet'}) MATCH (g:Genre {genreName: 'Ação'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName: 'A Vingança dos Pais de Pet'}) MATCH (g:Genre {genreName: 'Comédia'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName: 'O Peso Silencioso da Montanha'}) MATCH (g:Genre {genreName:'Drama'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName: 'Ecos de Chronos'}) MATCH (g:Genre {genreName: 'Ficção Científica'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName: 'A Casa dos Murmúrios Secos'}) MATCH (g:Genre {genreName: 'Terror'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName: 'Café da Meia-Noite em Lisboa'}) MATCH (g:Genre {genreName:'Romance'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName: 'A Cidade Perdida de Aethelgard'}) MATCH (g:Genre {genreName: 'Aventura'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName:'O Padrão Sombra'}) MATCH (g:Genre {genreName:'Suspense'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName: 'As Crônicas da Lua Partida'}) MATCH (g:Genre {genreName:'Fantasia'}) MERGE (m)-[:IN_GENRE]->(g);
MATCH (m:Movie {movieName:'O Império Invisível dos Microplásticos'}) MATCH (g:Genre {genreName:'Documentário'}) MERGE (m)-[:IN_GENRE]->(g);

// User -> WATCHED -> Movie
MATCH (u:Person:User {personName: 'Murilo Melo Correia'})
MATCH (m1:Movie {movieName: 'Fúria Orbital: O Último Salto'})
MATCH (m2:Movie {movieName: 'O Peso Silencioso da Montanha'})
MATCH (m3:Movie {movieName: 'As Crônicas da Lua Partida'})
MERGE (u)-[:WATCHED {rating: 5, date: date()}]->(m1)
MERGE (u)-[:WATCHED {rating: 4, date: date()}]->(m2)
MERGE (u)-[:WATCHED {rating: 5, date: date()}]->(m3);

MATCH (u:Person:User {personName: 'Kaua Almeida Castro'})
MATCH (m1:Movie {movieName: 'Ecos de Chronos'})
MATCH (m2:Movie {movieName: 'A Casa dos Murmúrios Secos'})
MERGE (u)-[:WATCHED {rating: 3, date: date()}]->(m1)
MERGE (u)-[:WATCHED {rating: 5, date: date()}]->(m2);

MATCH (u:Person:User {personName: 'Livia Castro Azevedo'})
MATCH (m1:Movie {movieName: 'O Padrão Sombra'})
MATCH (m2:Movie {movieName: 'Café da Meia-Noite em Lisboa'})
MATCH (m3:Movie {movieName: 'A Cidade Perdida de Aethelgard'})
MERGE (u)-[:WATCHED {rating: 4, date: date()}]->(m1)
MERGE (u)-[:WATCHED {rating: 4, date: date()}]->(m2)
MERGE (u)-[:WATCHED {rating: 5, date: date()}]->(m3);

// Actor -> ACTED_IN -> Movie
MATCH (p:Person:Actor {personName: 'Julia Hofmann'})
MATCH (m:Movie {movieName: 'O Peso Silencioso da Montanha'})
MERGE (p)-[:ACTED_IN {role: 'Protagonista'}]->(m);

MATCH (p:Person:Actor {personName: 'Molly Embry'})
MATCH (m:Movie {movieName: 'Ecos de Chronos'})
MERGE (p)-[:ACTED_IN {role: 'Cientista Chefe'}]->(m);

MATCH (p:Person:Actor {personName: 'Jeremy Grattan'})
MATCH (m1:Movie {movieName: 'Fúria Orbital: O Último Salto'})
MATCH (m2:Movie {movieName: 'O Padrão Sombra'})
MERGE (p)-[:ACTED_IN {role: 'Piloto'}]->(m1)
MERGE (p)-[:ACTED_IN {role: 'Investigador'}]->(m2);

// Director -> DIRECTED -> Movie
MATCH (p:Person:Director {personName: 'Polla Timayev'})
MATCH (m1:Movie {movieName: 'As Crônicas da Lua Partida'})
MATCH (m2:Movie {movieName: 'A Cidade Perdida de Aethelgard'})
MERGE (p)-[:DIRECTED]->(m1)
MERGE (p)-[:DIRECTED]->(m2);

MATCH (p:Person:Director {personName: 'Bitsi Korgay'})
MATCH (m1:Movie {movieName: 'A Casa dos Murmúrios Secos'})
MATCH (m2:Movie {movieName: 'Café da Meia-Noite em Lisboa'})
MERGE (p)-[:DIRECTED]->(m1)
MERGE (p)-[:DIRECTED]->(m2);
```
![Resultado](visualisation.png)
