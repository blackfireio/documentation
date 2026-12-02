Configuring Blackfire Continuous Profiler for PHP [level: Production]
======================================================================

.. include-twig:: `youtube-iframe`
    :title: configuring continuous profiling
    :src: https://www.youtube-nocookie.com/embed/1q_E6fk2Q1Q?rel=0&showinfo=0&modestbranding=1&autoplay=0
    :width: 700px
    :height: 394px

The PHP continuous profiling is currently made across 4 dimensions:

- **CPU Time**: time spent running on the CPU

- **Wall-time**: elapsed time per function call

- **Allocated memory**: number of bytes allocated in memory

- **Allocations**: number of memory allocations

Requirements
------------

- PHP >= 8.2.0

- :doc:`Blackfire Agent </up-and-running/configuration/agent>` >= 2.13.0

Installation
------------

- Download the latest `dd-library-php release <https://github.com/DataDog/dd-trace-php/releases>`_
  corresponding to your architecture. Blackfire supports releases 1.x and 2.x.

- Extract content to ``dd-library-php`` folder.

- Find your ``PHP_API_VERSION`` with ``php -i | grep '^PHP API' | cut -f2 -d'='| sed 's/^> //'``.

- Load the extension matching your release, as described below. On a Thread Safe (ZTS) PHP build,
  such as FrankenPHP, use the file ending with ``-zts.so`` from the same folder.

.. include:: _datadog-warning.rst

Release 2.x
___________

- Load ``dd-library-php/trace/ext/{PHP_API_VERSION}/ddtrace.so``. Since release 2.0.0, the profiler
  ships inside ``ddtrace.so`` and ``datadog-profiling.so`` no longer exists.

- Remove any ``extension=datadog-profiling.so`` line left from a 1.x installation, as PHP does not
  start when both extensions are loaded.

- When loaded, you can see the extension works correctly using ``php --ri ddtrace``.

Release 1.x
___________

- Load ``dd-library-php/profiling/ext/{PHP_API_VERSION}/datadog-profiling.so``.

- When loaded, you can see the extension works correctly using ``php --ri datadog-profiling``.

Configuration
_____________

The following environment variables are available:

- ``DD_TRACE_AGENT_URL=unix:///var/run/blackfire/agent.sock``

- ``DD_TRACE_ENABLED=false``

- ``DD_PROFILING_ENABLED=true``

- ``DD_PROFILING_LOG_LEVEL=off``

- ``DD_INSTRUMENTATION_TELEMETRY_ENABLED=false``

- ``DD_TRACE_SIDECAR_TRACE_SENDER=0``

- ``DD_SERVICE="your app name"``

Since release 2.0.0, profiling is off by default, so ``DD_PROFILING_ENABLED=true`` is required.
With the same environment as your application, ``php --ri ddtrace | grep datadog.profiling.enabled``
shows ``On``. ``DD_TRACE_SIDECAR_TRACE_SENDER=0`` stops ``ddtrace.so`` from starting its background sender process,
which Blackfire does not use. Release 1.x ignores this variable, so you can keep the same configuration
for both releases.
