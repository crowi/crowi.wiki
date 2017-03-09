To configure search functions, Crowi requires Elasticsearch Server and its configured url passing by ENV.



## Elasticsearch

### Crowi 1.6 and ES 2.x / 5.x

- Crowi 1.6 and later supports Elasticsearch 5.x (Both ES 2.x)

To install ES, see [ES's installation document](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/_installation.html).

Also, see [Japanese (kuromoji) Analysis Plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/2.4/analysis-kuromoji.html)

### Crowi 1.5.x and ES 2.x

Crowi 1.5.x requires Elasticsearch 2.x with Kuromoji Analysis Plugin.

## ENV

To enable search Launch Crowi with `ELASTICSEARCH_URI` env.

e.g.

```
$ (... other ENVs) ELASTICSEARCH_URI=http://127.0.0.1:19200/crowi npm start
```


## Setup

To setup the index, access `/admin/search` and click `Build Now` button.

nstall mappings, 

You can re-build index of pages anytime from this page.


## How to use in

### Heroku

Bonsai is recommended.

### Docker

You can use `sotarok/elasticsearch-kuromoji`.