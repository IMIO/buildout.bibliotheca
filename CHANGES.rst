CHANGELOG
=========

6.2.0-15 (unreleased)
---------------------

- Nothing changed yet.


6.2.0-14 (2026-12-23)
---------------------

- pas.plugins.kimug 2.0.1

  - WEB-4557 : Import the members of every group listed in ``allowed_groups`` with
    ``@@keycloak_users``, not only the first one found in Keycloak
  - WEB-4556 : Fix the settings check of the control panel when the Keycloak client has a
    relative redirect URI
  - Close the ZODB connection opened at startup to set the OIDC settings
    [remdub]

- pas.plugins.oidc 2.1.1, required by pas.plugins.kimug 2: back to the upstream release, which
  includes the changes of our ``2.0.0+imio2`` build. The query string is kept when an
  unauthorized request is redirected to login. ``@@oidc-controlpanel`` now answers 404, as
  pas.plugins.kimug does not install the browser layer it requires: use ``@@kimug-controlpanel``
  [remdub]


6.2.0-13 (2026-12-21)
---------------------

- WEB-4554 : plone.observability 2.1.0, no longer checked out from a fork: a ``gc.pause``
  span fills the gap a long garbage collection leaves in a trace, and Plone pages get their
  ``viewletmanager`` and ``viewlet`` spans
  [remdub]


6.2.0-12 (2026-12-15)
---------------------

- Plone 6.2.4: security fixes of Plone Security Hotfix 20261215 (CMFPlone, CMFEditions,
  CMFDiffTool, plone.app.standardtiles, plone.tiles, plone.app.portlets, plone.app.event,
  plone.protect, AccessControl). Docker image on plone-base 6.2.4 and zc.buildout 6.1.0.
  Drop the plone.app.querystring 3.1.2 pin: Plone 6.2.4 pins 3.1.3, which includes the
  fix of https://github.com/plone/plone.app.querystring/issues/217
  [thomlamb]


6.2.0-11 (2026-12-10)
---------------------

- plone.observability 2.0.1, no longer checked out from a fork: the root request span is
  named ``{method} {route}`` (``GET @@search``), subrequest spans after their view, and
  request metrics count logged-in requests as ``auth="authenticated"``. Drop the ``ofs``,
  ``argparse`` and ``boto`` pins and the ``sys.path`` workaround: plone.observability no
  longer requires ``ofs``
  [remdub]

- collective.upgrade 3.0.0, no longer checked out from the ``plone61`` branch
  [remdub]


6.2.0-10 (2026-11-26)
---------------------

- Trace less: the image no longer traces static resources (``++webresource++``,
  ``++resource++``, ``++plone++``, ``++theme++``) and keeps 1 trace in 10
  (``OTEL_TRACES_SAMPLER=parentbased_traceidratio``, ``OTEL_TRACES_SAMPLER_ARG=0.1``).
  docker-compose keeps every trace. The README documents both, and the root span
  named after the method alone since 6.2.0-9
  [remdub]


6.2.0-9 (2026-11-26)
--------------------

- Write the trace ID of the current request into every log line (``trace_id=<32 hex>``,
  ``0`` outside a request), so a search for a trace ID finds the log lines of that request.
  ``templates/wsgi-logging.ini`` is the recipe's default logging template with
  plone.observability's ``TraceContextFormatter`` on both formatters. plone.observability
  is checked out from the ``feat/log-trace-context`` branch of a fork until it is released
  [remdub]

- WEB-3639 : Add ``make test``: build the production image, boot it with Postgres and
  memcached, and run smoke tests (``IMIO/gha`` ``plone-image-test-notify`` checks plus
  ``tests/test_bibliotheca.py``). CI runs them on pull requests and before the staging build
  [remdub]

- WEB-3639 : Staging builds the image once: it is pushed as ``:<short sha>``, tested, then
  tagged ``:staging`` (``tag-notify``) instead of being built again after the tests.
  The image scan now scans the bibliotheca image instead of the smartweb one
  [remdub]

- collective.geolocationbehavior 2.0.0

    - Switch to PEP 420 native namespace package.
      [erral, petschki]


6.2.0-8 (2026-11-13)
--------------------

- collective.preventactions 0.4.0

    - Fix: the "Prevent actions" form now reindexes ``object_provides``, so the
      uninstall profile also unmarks objects protected through the form.
      [remdub]

    - Fix: the uninstall profile now removes the "Prevent actions" object action.
      [remdub]

    - Modernize package (Plone 6.2.3, PEP420, plone.meta, tests, french locales)
      [remdub]

    - Add behavior to choose which content types to prevent.
      [remdub]

- collective.plausible 1.0a7

    - Fix: ``@@plausible-view``, ``@@plausible-healthcheck`` and the tracking
      snippet only treat Plausible as set when it is enabled and its URL and site
      are filled in (they always did before). The object menu links no longer
      require the token.
      [remdub]

    - Fix: the healthcheck calls the Plausible API once per page with a 5 s
      timeout, and shows the PostgreSQL and sites cache statuses instead of
      repeating ClickHouse's.
      [remdub]

    - Modernize package: Plone 6.1 / 6.2 and Python 3.10 to 3.13 only, PEP 420
      native namespace, plone.meta, metadata in ``pyproject.toml``, uv Makefile.
      Drop Plone 5.2 / 6.0 support.
      [remdub]

- collective.behavior.gallery 2.0.0

    - Switch to PEP 420 native namespace package.
      [remdub]

    - Migrate dev environment and CI to Plone 6.2.3, update classifiers.
      [remdub]

- Migrate to Plone 6.2.3 and bump needed dependencies [remdub]

  - plone.app.imagecropping 4.0.0
  - eea.facetednavigation 16.5
  - collective.taxonomy 4.0.0
  - collective.easyform 5.0.2


6.2.0-7 (2026-10-23)
--------------------

- Migrate to Plone 6.2.2.1
  [remdub]


6.2.0-6 (2026-10-20)
--------------------

- bibliotheca.policy 3.1.4

    - Fix : Add upgrade step to open the "Log in" action as a regular link instead of a modal
      ``pas.plugins.kimug`` redirects ``/login`` to Keycloak, on another domain, 
      so the modal's ajax request was blocked by CORS
      [boulch, remdub]


6.2.0-5 (2026-10-15)
--------------------

- Use pylibmc2 instead of pylibmc for Python 3.14 compatibility.
  [remdub]


6.2.0-4 (2026-10-15)
--------------------

- bibliotheca.policy 3.1.3

    - Add upgrade step (1018 -> 1019) fixing two JS errors on faceted views:
      load the ``faceted.jquery`` / ``faceted.view`` bundles deferred instead of
      async so ``select2`` is defined before the multiselect widgets use it, and
      write the login modal ``loadLinksWithinModal`` option as a JSON boolean.
      [boulch]

    - Upgrade dev environment to Plone 6.2.1
      [remdub]

- bibliotheca.core 3.0.3
    - Do not index the owner data of a patrimoine for the full text search.
      Upgrade step 1006 reindexes the existing patrimoine items.
      [boulch]

    - Show the correct title of each map layer on the faceted map.
      Get the title from the map layers vocabulary, not "Titre".
      [boulch]

- bibliotheca.core 3.0.2

    - BIBLI-100 : Fix missing markers on the faceted map. 
      The GeoJSON is rendered on #faceted-results-items while the visible map is #faceted-map-container, 
      and the only bridge between them was trigger('leaflet.refresh'). 
      pat-leaflet 2.x implements no such event and reads data-geojson only once at init, 
      from its own element, so the trigger was a silent no-op. 
      Drive the pattern through its own API (init_geojson() on the instance stored 
      as el["pattern-leaflet"]) instead, both on load and after each faceted AJAX query. 
      Same fix for the hover popups, which relied on the equally non-existent 
      leaflet.openPopup / leaflet.closePopup events. 
      [boulch]

    - Migrate dev environment to Plone 6.2.1
      [remdub]

- Migrate to Plone 6.2.2
  [remdub]

- Enable OpenTelemetry tracing: plone.observability 1.1.0 with its
  ``opentelemetry`` extra and WSGI filter (plus outbound HTTP instrumentors),
  and a Jaeger collector in docker-compose.
  [bsuttor]


6.2.0-3 (2026-08-28)
--------------------

- Improve script to fix empty view_template not only on front-page.
  [bsuttor]


6.2.0-2 (2026-08-27)
--------------------

- Add script to fix empty view_template field in existingcontent tile.
  [bsuttor]

- collective.big.bang 1.2.2

  - Fix `upgrade-steps` script (and `expansion.started`) raising
  `TypeError: ('Not enough context information to get parent', None)` on
  upgrade steps that touch local utilities. The site was never registered via
  `zope.component.hooks.setSite()` before running upgrade steps, unlike
  `create_plone_site`.
  [bsuttor]


6.2.0-1 (2026-08-26)
--------------------

- add plone.observability
  [bsuttor]

- Remove unused version pins left over from ``pas.plugins.imio``, which was replaced
  by ``pas.plugins.kimug``: ``authomatic``, ``pas.plugins.authomatic`` and
  ``plone-app-changeownership``
  [remdub]

- Migrate to Plone 6.2.1
  [remdub]


6.1.0-7 (2026-07-29)
--------------------

- DEVOPS-285 : Relstorage migration
  [bsuttor, remdub]

- bibliotheca.policy 3.1.2

  - Add upgrade step (1017 -> 1018) to fix ``library.*`` -> ``bibliotheca.*`` rename
    artifacts left in existing ZODBs: rewrite the stale ``patrimoine`` FTI schema
    string (fixes a ``RecursionError`` on ``lookupSchema``), purge the orphaned
    ``ILibraryCoreLayer`` / ``ILibraryPolicyLayer`` browser layers, and register
    the renamed ``IBibliothecaCoreLayer`` / ``IBibliothecaPolicyLayer`` layers so
    views/viewlets/tiles bound to them (e.g. the ``existingcontent`` tile) work.
    [remdub]

- bibliotheca.policy 3.1.1

  - Rename to bibliotheca.policy
    [bsuttor]

- bibliotheca.core 3.0.1

  - Rename to bibliotheca.core
    [bsuttor]


6.1.0-6 (2026-07-13)
--------------------

- pas.plugins.kimug 1.9.4

  - KEYC-132 : Use a lightweight endpoint for realm_exists method
    [remdub]


6.1.0-5 (2026-07-12)
--------------------

- library.policy 3.1.0

  - KEYC-132 : Set the modal property on the login action (portal_actions/user/login) at install and via an upgrade step
    [remdub]

  - KEYC-132 : Install pas.plugins.kimug by default and add an upgrade step to install it on existing sites
    [remdub]


6.1.0-4 (2026-07-08)
--------------------

- library.core 3.0.0

  - Switch to PEP 420 native namespace package.
    [remdub]

- library.policy 3.0.0

  - Switch to PEP 420 native namespace package.
    [remdub]

  - Migrate dev environment to Plone 6.1.5, buildout 5
    [remdub]

- Remove obsolete references to library.theme in buildout files
  [remdub]


6.1.0-3 (2026-07-07)
--------------------

- library.core 2.1.8

  - Use plone.app.discussion.behaviors.IAllowDiscussion
    plone.app.dexterity.behaviors.discussion.IAllowDiscussion has been deprecated
    [remdub]

  - Migrate dev environment to Plone 6.1.5 and buildout 5
    [remdub]

  - Migrate to Plone 6.1.4
    [boulch]

- Migrate to Plone 6.1.5
  [remdub]


6.1.0-2 (2026-03-24)
--------------------

- Migrate to Plone 6.1.4
  [boulch]


6.1.0-1 (2026-02-12)
--------------------

- Upgrade plone.app.upgrade to 3.3.1
    - Fix upgrading TinyMCE plugins with invalid/outdated plugins. @petschki (#351)
  [boulch]

- collective.upgrade in auto-checkout
  [remdub]

- library.core 2.1.7

    - BIBLIBDC-134 : Fix select2 display taxonomy term identifier instead of term label
      [boulch]

- Migrate to Plone 6.1.3
  [boulch]


6.0.9-10 (2025-10-10)
---------------------

- Demo for PyCon Finland 2025.
  [bsuttor, remdub]


6.0.9-9 (2025-07-01)
--------------------

- library.policy 2.0.6

  - BIBLI-81 : Improve installation (Faceted, Taxonomies)
    [boulch]


6.0.9-8 (2025-06-24)
--------------------

- library.policy 2.0.5

  - Remove obsolete `library.theme` completely
    All themes reside in https://github.com/IMIO/imio_library_themes/
    [laulaz]

  - Move viewlets registrations from obsolete `library.theme` to `library.policy`
    [laulaz]


6.0.9-7 (2025-06-23)
--------------------

- library.policy 2.0.4

  - Uninstall obsolete `library.theme` (it will later be removed)
    [boulch, laulaz]

  - Ensure unused `plone.patternslib` is not installed as it causes errors
    [boulch, laulaz]


6.0.9-6 (2025-06-18)
--------------------

- library.core 2.1.6

  - Fix collective.behavior.gallery.behaviors.folderish_gallery interface for patrimoine
    [boulch]


6.0.9-5 (2025-05-26)
--------------------

- library.policy 2.0.3

  - BIBLIBDC-125 : Set "banner" (instead of "preview") as default scale for collective.behavior.banner "banner_scale" [boulch]
    [boulch]

- Update to Plone 6.0.14
  [boulch]


6.0.9-4 (2025-02-04)
--------------------

- BIBLI-76 : Update plone.app.discussion from 4.0.2 to 4.1.2 (Fix recaptcha validation)
  [boulch]


6.0.9-3 (2025-01-14)
--------------------

- library.core 2.1.5

  - BIBLI-75 : Ignore displaying each items if not necessary to display it when rendering a "patrimoine" content
    [boulch]

- library.core 2.1.4

  - BIBLI-75 : Ignore displaying some items when rendering a "patrimoine" content
    [boulch]

- library.policy 2.0.2

  - Reinstall collective.behavior.gallery
    [boulch]

- library.core 2.1.3

  - Remove picture from comments. That don't work!
    [boulch]


6.0.9-2 (2024-12-17)
--------------------

- Update waitress 3.0.2
  [remdub]


6.0.9-1 (2024-12-16)
--------------------

- library.policy 2.0.1

  - BIBLI-73 : Let deprecated old library.theme. Need to be uninstall manually TTW.
    [boulch]

- Get released versions of library.policy and library.core for production
  [boulch]

- library.core 2.1.2

  - BIBLI-73 : Fix js for map
    [boulch, tlambert, laulaz]

- library.core 2.1.1

  - BIBLI-73 : Add monkeypatch to fix TTW resource calling
    [boulch]

- library.core 2.1.0

  - BIBLI-73 : Update to Plone6 (6.0.9)
    [boulch]

- library.policy 2.0.0

  - BIBLI-73 : Update to Plone6 (6.0.9)
    [boulch]

  - BIBLI-73 : Change default faceted view for "explorer" folders
    [boulch]

  - Migrate to Plone 6. Next steps!
    [boulch]

  - Migration to Plone6
    [boulch]

- Update to Plone 6.0.9
  [bsuttor]

- Update collective.plausible to 1.0a3
  [remdub]

- library.policy 1.1.17

  - WEB-4074 : Install collective.plausible
    [remdub]


5.2.3-10 (2023-12-15)
---------------------

- library.core 2.0.15

  - MBIBLIHAVA-3 : Fix "Impossible to add/save existing content tile" (view_template field : required must be False) issue : plone/plone.app.standardtiles#149
    [boulch]


5.2.3-9 (2023-11-21)
--------------------

- Update Plone from 5.2.5 to 5.2.8
  [boulch]

- library.policy 1.1.13

  - Add collective.big.bang dependency
    [boulch]


5.2.3-3-quick (2021-10-29)
--------------------------

- Fix rundeck links.
  [bsuttor]

5.2.3-2 (2021-10-27)
--------------------

- Remove useless (since Plone 5.2.2) Products.PloneHotfix20200121 = 1.1
  Removing this Hotfix with Plone 5.2.5 fix a char encoging in navigation menu.
  [boulch]


5.2.3-1 (2021-09-16)
--------------------

- library.core 2.0.14

  - Add an honeypot field to comment form 
    [boulch]

- iaweb.mosaic 1.1.0

  - MWEBIMI-25: Hide slides after the first one to improve page loading
    [mpeeters]

- library.policy 1.1.12

  - Add iaweb.mosaic as a requirement (to add slider in bibliotheca). 
    [boulch]

- Initial release
