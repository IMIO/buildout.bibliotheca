Buildout Bibliotheca
====================
This buildout is used to build dev and production environment for imio iA.Bibliotheca app.

dev
---
Run these commands::

    make buildout
    ./bin/instance fg

prod
----

Production is build via Jenkins. A docker image is build in each commit and pushed on staging.
To run locally a production service, you can use docker-compose

First

Add imio user to your environment::

    sudo addgroup --gid 209 imio
    sudo usermod -a -G imio $USERNAME
    sudo chmod 664 -R var/filestorage/*
    sudo chown $USERNAME:imio -R var/filestorage

Second get eggs to build quickly and build image::

    make eggs
    docker-compose build

Finally start docker-compose::

    docker-compose up

and you can go to http://portal.localhost now

tests
-----

``make test`` checks the stack as a whole after a pin or source change: it builds the
production image (``prod.cfg``), starts it with ``tests/docker-compose.test.yml``
(throwaway Postgres and memcached, random host ports, nothing mounted from ``var/``),
lets ``collective.big.bang`` create the site, then runs:

- the generic Plone checks from IMIO/gha ``plone-image-test-notify`` (health probes,
  add-ons installed with no pending upgrade, site root and its JS/CSS, control panels,
  no error in the instance log);
- ``tests/test_bibliotheca.py`` (Bibliotheca content types).

Log records that are known noise go in ``tests/log_allowlist.txt``. Building needs
``docker login harbor.imio.be`` (private base image). To work on the generic checks,
point ``PLONE_IMAGE_TEST`` at a local clone of IMIO/gha::

    make test PLONE_IMAGE_TEST=/path/to/gha/plone-image-test-notify

CI runs the same tests on pull requests (``tests.yml``) and before each staging build:
in ``staging.yml``, ``build-push`` needs the ``test`` job, so a failing image never gets
the ``:staging`` tag.

tracing
-------

`plone.observability <https://plone.github.io/plone.observability/>`_ sends
OpenTelemetry traces (one root span per request, with publishing, catalog,
rendering and commit children) to an OTLP collector. Tracing is off until
``OTEL_EXPORTER_OTLP_ENDPOINT`` is set. The exporter speaks **gRPC**, so point
it at the collector's 4317 port (not the 4318 HTTP port)::

    OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317

The image already sets ``OTEL_SERVICE_NAME=bibliotheca``. With
``OTEL_PYTHON_WSGI_EXCLUDED_URLS`` (comma-separated regexes searched in the
path), it excludes the ``/ok`` healthcheck and the static resources
(``++webresource++``, ``++resource++``, ``++plone++``, ``++theme++``).
``PLONE_OBSERVABILITY_OTEL_INSTRUMENTORS=1`` adds outbound HTTP child spans.
SQL spans are not available here: the instrumentor targets psycopg 3, while
RelStorage uses psycopg2.

The image keeps 1 trace in 10 (``OTEL_TRACES_SAMPLER=parentbased_traceidratio``,
``OTEL_TRACES_SAMPLER_ARG=0.1``). An incoming ``traceparent`` header decides
instead. To keep every trace, set ``OTEL_TRACES_SAMPLER=parentbased_always_on``.
Metrics that a collector derives from spans (``traces_spanmetrics_*``) only
count the sampled requests, so multiply them by 10. The exact request counts
are in the ``@@metrics`` Prometheus endpoint.

The root span of a request is named after its method and the published view
(``GET @@search``); a request that ends before traversal, such as a 404, keeps
the method alone (``GET``). Subrequest spans are named after their view
(``subrequest @@plone.app.standardtiles.html``). The path is in the
``url.path`` / ``http.target`` attribute: a path in the span name gave the
collector's spanmetrics connector one series per URL.

docker-compose runs a Jaeger collector with these variables set: browse
http://localhost:16686 to see the traces. To trace the dev instance too::

    docker compose up -d jaeger
    OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317 OTEL_SERVICE_NAME=bibliotheca-dev bin/instance fg

Every log line carries the trace ID of the request that logged it
(``trace_id=<32 hex>``, ``0`` outside a request): search the logs for a trace ID
to find its lines. ``templates/wsgi-logging.ini`` sets this up with
plone.observability's ``TraceContextFormatter``. In the event log the ID comes
before the message; in the access log it is appended, after the combined log
format.
