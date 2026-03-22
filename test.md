아래 그대로 **Neo4j Browser에 한 번에 붙여넣고 실행**하면 돼.

```cypher
// ======================================================
// 0. 기존 데이터 삭제
// ======================================================
MATCH (n)
DETACH DELETE n;


// ======================================================
// 1. 샘플 노드 생성
// ======================================================
CREATE
  (p1:Player {
    name: 'HeungMin Son',
    position: 'Forward'
  }),
  (p2:Player {
    name: 'Harry Kane',
    position: 'Striker'
  }),
  (p3:Player {
    name: 'Dejan Kulusevski',
    position: 'Winger'
  }),

  (c1:Club {
    name: 'Hamburg',
    country: 'Germany'
  }),
  (c2:Club {
    name: 'Leverkusen',
    country: 'Germany'
  }),
  (c3:Club {
    name: 'Tottenham',
    country: 'England'
  }),
  (c4:Club {
    name: 'Bayern Munich',
    country: 'Germany'
  }),
  (c5:Club {
    name: 'Juventus',
    country: 'Italy'
  }),

  (co1:Country {
    name: 'Germany'
  }),
  (co2:Country {
    name: 'England'
  }),
  (co3:Country {
    name: 'Italy'
  }),

  (t1:Transfer {
    age: 16,
    fee: 0,
    year: 2008
  }),
  (t2:Transfer {
    age: 21,
    fee: 10000000,
    year: 2013
  }),
  (t3:Transfer {
    age: 30,
    fee: 95000000,
    year: 2023
  }),
  (t4:Transfer {
    age: 21,
    fee: 35000000,
    year: 2022
  });


// ======================================================
// 2. 관계 생성
// ======================================================
MATCH
  (p1:Player {name: 'HeungMin Son'}),
  (p2:Player {name: 'Harry Kane'}),
  (p3:Player {name: 'Dejan Kulusevski'}),
  (c1:Club {name: 'Hamburg'}),
  (c2:Club {name: 'Leverkusen'}),
  (c3:Club {name: 'Tottenham'}),
  (c4:Club {name: 'Bayern Munich'}),
  (c5:Club {name: 'Juventus'}),
  (co1:Country {name: 'Germany'}),
  (co2:Country {name: 'England'}),
  (co3:Country {name: 'Italy'}),
  (t1:Transfer {year: 2008, age: 16}),
  (t2:Transfer {year: 2013, age: 21}),
  (t3:Transfer {year: 2023, age: 30}),
  (t4:Transfer {year: 2022, age: 21})
CREATE
  // Son transfer history
  (p1)-[:OF_PLAYER]->(t1),
  (t1)-[:FROM_CLUB]->(c1),
  (t1)-[:TO_CLUB]->(c2),

  (p1)-[:OF_PLAYER]->(t2),
  (t2)-[:FROM_CLUB]->(c2),
  (t2)-[:TO_CLUB]->(c3),

  // Kane transfer history
  (p2)-[:OF_PLAYER]->(t3),
  (t3)-[:FROM_CLUB]->(c3),
  (t3)-[:TO_CLUB]->(c4),

  // Kulusevski transfer history
  (p3)-[:OF_PLAYER]->(t4),
  (t4)-[:FROM_CLUB]->(c5),
  (t4)-[:TO_CLUB]->(c3),

  // club -> country
  (c1)-[:IN_COUNTRY]->(co1),
  (c2)-[:IN_COUNTRY]->(co1),
  (c3)-[:IN_COUNTRY]->(co2),
  (c4)-[:IN_COUNTRY]->(co1),
  (c5)-[:IN_COUNTRY]->(co3);


// ======================================================
// 3. 전체 그래프 확인
// ======================================================
MATCH p = ()-->()
RETURN p;
```

아래는 **붙여넣기 후 따로 실행해볼 테스트 쿼리들**이야.

---

## 1hop 테스트

`Player -> Transfer`

```cypher
MATCH path = (:Player {name: 'HeungMin Son'})-[*1]->(n)
RETURN path;
```

---

## 2hop 테스트

`Player -> Transfer -> Club`

```cypher
MATCH path = (:Player {name: 'HeungMin Son'})-[*2]->(n)
RETURN path;
```

---

## 3hop 테스트

`Player -> Transfer -> Club -> Country`

```cypher
MATCH path = (:Player {name: 'HeungMin Son'})-[*3]->(n)
RETURN path;
```

---

## 1~3hop 전체 보기

```cypher
MATCH path = (:Player {name: 'HeungMin Son'})-[*1..3]->(n)
RETURN path;
```

---

## 방향 무시하고 3hop까지 보기

같은 클럽을 공유한 다른 선수의 transfer 쪽으로도 더 넓게 볼 수 있음.

```cypher
MATCH path = (:Player {name: 'HeungMin Son'})-[*1..3]-(n)
RETURN path;
```

---

## 손흥민 이적 이력 테이블처럼 보기

```cypher
MATCH (p:Player {name: 'HeungMin Son'})-[:OF_PLAYER]->(t:Transfer)
MATCH (t)-[:FROM_CLUB]->(from:Club)
MATCH (t)-[:TO_CLUB]->(to:Club)
RETURN p.name AS player, t.year AS year, t.age AS age, t.fee AS fee, from.name AS fromClub, to.name AS toClub
ORDER BY year;
```

---

## 토트넘과 연결된 선수/이적 보기

```cypher
MATCH (c:Club {name: 'Tottenham'})<-[:TO_CLUB|FROM_CLUB]-(t:Transfer)<-[:OF_PLAYER]-(p:Player)
RETURN p, t, c;
```

---

**3hop이 명확히 나오도록 `Country` 노드를 추가한 버전**임.
