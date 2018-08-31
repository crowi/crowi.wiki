To configure search functions, Crowi requires Elasticsearch Server and its configured url passing by ENV.


## Elasticsearch

### Crowi 1.7 uses ES 6.x

Crowi 1.7 and later supports Elasticsearch 6.x.

To install ES, see [ES 6.x installation document](https://www.elastic.co/guide/en/elasticsearch/reference/6.3/docker.html).

Also, see [Japanese (kuromoji) Analysis Plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/6.3/analysis-kuromoji.html)

If you want to use Docker, refer [Dockerfile](https://github.com/crowi/crowi/blob/v1.7.0/elasticsearch/Dockerfile) on the repository.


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

## Setup and upgrade

To setup the index, access `/admin/search` and click `Build Now` button.

nstall mappings, 

You can re-build index of pages anytime from this page.


## How to use in

### Heroku

Bonsai is recommended.


## Sudachi support (for Japanese analyzer)

Sudachi is Japanese morphological analyzer.

- [Sudachi](https://github.com/WorksApplications/Sudachi)
- [Sudachi Elasticsearch plugin](https://github.com/WorksApplications/elasticsearch-sudachi)

Crowi 1.7.0 bundles optional mapping file and Dockerfile using Sudachi.

If you try Sudachi for Japanses search, move `mappings-sudachi.json` to `mappings.json` on `/resources/search` and rebuild search index.

And also refer `/elasticsearch/Dockerfile.sudachi` to setup ES with Sudachi analyzer.