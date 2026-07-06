## Elasticsearch (v7.6.2)

_Notes that_ jq _will be used with CURL for json rendering. To install:_ `apt install jq`

### Target Information

Example response:

```json
{
  "name": "396144ab3d30",
  "cluster_name": "docker-cluster",
  "cluster_uuid": "soG0u48lTgOty1HOpoU-Ug",
  "version": {
    "number": "7.6.2"
  },
  "tagline": "You Know, for Search"
}
```

---

### Step 1 - Verify Elasticsearch

Identify the product and version.

```bash
curl http://localhost:9200
```

Look for:

```json
{
  "version": {
    "number": "7.6.2"
  }
}
```

Useful information:

- Elasticsearch version
- Cluster name
- Node name

---

### Step 2 - Check Cluster Health

```bash
curl http://localhost:9200/_cluster/health?pretty
```

Useful fields:
```
- status
- number_of_nodes
- active_shards
```

---

### Step 3 - Enumerate Nodes

```bash
curl http://localhost:9200/_cat/nodes?v
```

Example:

```text
ip          heap.percent ram.percent cpu
172.17.0.2  20           70          5
```

---

### Step 4 - Enumerate Indices

Equivalent to listing database tables.

```bash
curl http://localhost:9200/_cat/indices?v
```

Example:

```text
health status index docs.count
green  open   users 150
green  open   logs 45000
```

Record interesting indices for further investigation.

---

### Step 5 - Inspect Mappings

Mappings reveal available fields.

```bash
curl http://localhost:9200/users/_mapping | jq
```

Example:

```json
{
  "properties": {
    "name": {
      "type": "text"
    },
    "email": {
      "type": "keyword"
    },
    "country": {
      "type": "keyword"
    }
  }
}
```

Now you know which fields can be searched.

---

### Step 6 - Search Documents

Many deployments reject:

```bash
curl http://localhost:9200/users/_search
```

Example error:

```json
{
  "error": {
    "type": "parse_exception",
    "reason": "request body is required"
  }
}
```

In that case, use POST with a JSON query body.

---

### Dump All Documents

```bash
curl -X POST \
http://localhost:9200/users/_search \
-H "Content-Type: application/json" \
-d '{
  "query": {
    "match_all": {}
  }
}' | jq
```

---

### Limit Results

```bash
curl -X POST \
http://localhost:9200/users/_search \
-H "Content-Type: application/json" \
-d '{
  "size": 10,
  "query": {
    "match_all": {}
  }
}' | jq
```

---

### Search Specific Values

```bash
curl -X POST \
http://localhost:9200/users/_search \
-H "Content-Type: application/json" \
-d '{
  "query": {
    "match": {
      "name": "john"
    }
  }
}' | jq
```

---

### Exact Match

```bash
curl -X POST \
http://localhost:9200/users/_search \
-H "Content-Type: application/json" \
-d '{
  "query": {
    "term": {
      "country.keyword": "Canada"
    }
  }
}' | jq
```

---

### Multiple Conditions

```bash
curl -X POST \
http://localhost:9200/users/_search \
-H "Content-Type: application/json" \
-d '{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "name": "john"
          }
        },
        {
          "term": {
            "country.keyword": "Canada"
          }
        }
      ]
    }
  }
}' | jq
```

Equivalent SQL:

```sql
SELECT *
FROM users
WHERE name LIKE '%john%'
AND country = 'Canada';
```

---

### Step 7 - Search Across All Indices

Useful when you do not know where data is stored.

```bash
curl -X POST \
http://localhost:9200/_search \
-H "Content-Type: application/json" \
-d '{
  "size": 100,
  "query": {
    "match_all": {}
  }
}' | jq
```

---

### Step 8 - Additional Enumeration

### Aliases

```bash
curl http://localhost:9200/_cat/aliases?v
```

### Settings

```bash
curl http://localhost:9200/_all/_settings?pretty
```

### Cluster State

```bash
curl http://localhost:9200/_cluster/state?pretty
```

---

### Step 9 - Administrative Operations

### Create Index

```bash
curl -X PUT http://localhost:9200/users
```

### Create Document

```bash
curl -X POST \
http://localhost:9200/users/_doc \
-H "Content-Type: application/json" \
-d '{
  "name":"John Doe",
  "email":"john@example.com"
}'
```

### Retrieve Document

```bash
curl http://localhost:9200/users/_doc/1
```

### Update Document

```bash
curl -X POST \
http://localhost:9200/users/_update/1 \
-H "Content-Type: application/json" \
-d '{
  "doc": {
    "country":"USA"
  }
}'
```

### Delete Document

```bash
curl -X DELETE http://localhost:9200/users/_doc/1
```

### Delete Index

```bash
curl -X DELETE http://localhost:9200/users
```

---

### Quick Reference

```http
GET /
GET /_cat/indices?v
GET /_cat/nodes?v
GET /_cluster/health

PUT /users

POST /users/_doc

GET /users/_doc/1

GET /users/_search

POST /users/_update/1

DELETE /users/_doc/1

DELETE /users
```
