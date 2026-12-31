.. _upgrade-migration:

Upgrading to OSSEC 4.x
======================

This guide covers breaking changes and recommended upgrade order when moving from
OSSEC 3.8.x or earlier to 4.0.0 and later, including 4.4.0.

Recommended upgrade order
-------------------------

Prefer Atomicorp **RPM/DEB package upgrades** when available; they update
binaries and restart OSSEC through the service unit. See :ref:`manual-updates`.

1. **Upgrade all managers first** (server and local installs) to 4.0.0 or later.
2. **Verify manager connectivity** and that ``ossec-authd`` (if used) is running.
3. **Upgrade agents** one group at a time, validating connectivity after each batch.
4. **Review FIM baselines** after upgrade; SHA-256 defaults may produce one-time change alerts.

.. warning::

   OSSEC 4.0.0 agents use **AES-256** encryption by default. This is **not** compatible
   with managers running 3.8.0 or older. Always upgrade managers before agents.

Agent encryption (4.0.0+)
-------------------------

Starting with 4.0.0, agent-manager traffic uses AES-256-CBC by default. Legacy Blowfish
keys and connections are still supported on 4.0+ managers when configured.

Crypto interoperability matrix
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

+------------------+------------------+---------------------------+
| Manager          | Agent            | Result                    |
+==================+==================+===========================+
| 4.0+ (default)   | 4.0+ (default)   | AES — works               |
| 4.0+ (default)   | 3.8 or older     | **Fails** — upgrade agent |
| 4.0+ (default)   | 4.0+ blowfish    | Works if manager accepts  |
| 3.8 or older     | 4.0+ (default)   | **Fails** — upgrade mgr   |
+------------------+------------------+---------------------------+

Manager configuration
^^^^^^^^^^^^^^^^^^^^^

Restrict the manager to AES-only connections:

.. code-block:: xml

   <remote>
     <crypto_accept>aes</crypto_accept>
   </remote>

Accept both AES and Blowfish during a transition (default on 4.0+):

.. code-block:: xml

   <remote>
     <crypto_accept>any</crypto_accept>
   </remote>

Agent configuration
^^^^^^^^^^^^^^^^^^^

Force legacy Blowfish on a 4.0+ agent (temporary migration aid only):

.. code-block:: xml

   <client>
     <crypto_method>blowfish</crypto_method>
   </client>

New agent keys generated with ``manage_agents`` on 4.0+ use AES. See also
:ref:`aes_encryption` for background on key formats.

File integrity monitoring (4.0.0+)
----------------------------------

SHA-256 checksums are **enabled by default** for all monitored directories in 4.0.0.
No configuration change is required for new installations.

Disable SHA-256 on specific paths (compatibility only):

.. code-block:: xml

   <syscheck>
     <directories check_sha256sum="no">/path</directories>
   </syscheck>

Large files (>2GB) are supported starting with 4.1.0 when the platform build enables
64-bit file offsets.

Re-keying agents after crypto changes
-------------------------------------

If agents fail to connect after a manager upgrade:

1. Confirm the manager ``<remote>`` ``crypto_accept`` setting allows the agent's method.
2. On the manager, use ``manage_agents`` to list and verify the agent key exists.
3. If keys were generated on an older version, extract a fresh key and re-import on the agent.
4. Restart ``ossec-agentd`` on the agent after updating ``client.keys``.

Email and reporting (4.1.0+)
----------------------------

SMTP TLS and authentication options in ``<global>`` apply to both ``ossec-maild`` and
``ossec-monitord`` report email. See :ref:`manual-out-email` and
:ref:`ossec_config.global`.

Analysisd and managers (4.2.0+)
-------------------------------

Linux server installs of 4.2.0 use an always-on multi-threaded ``analysisd``
pipeline. Manager daemons also use pthreads and a shared thread pool. No
configuration change is required for a normal upgrade; after upgrading the
manager, confirm ``ossec-analysisd`` starts cleanly and that alert volume
matches expectations under load.

Windows agents (4.2.0+)
-----------------------

The Windows agent installer for 4.2.0 bundles the MinGW/OpenSSL runtime DLLs
required by the agent. Prefer the official 4.2.0 installer over copying an
older ``.exe`` and pairing it with system DLLs.

GeoIP and JSON alerts (4.4.0+)
------------------------------

GeoIP lookups use libmaxminddb and a GeoLite2 ``.mmdb`` file (``<geoipdb>``,
and optionally ``<geoipasn>``). A build needs ``USE_GEOIP=1``. GeoIP Legacy
``.dat`` paths are not the lookup source. Point ``<geoipdb>`` at a GeoLite2
City or Country database after upgrading.

``<jsonout_output>`` stays on when the tag is omitted. Set it to ``no`` if a
manager should not write ``alerts.json``. ``ossec-csyslogd`` JSON syslog
output forwards those analysisd JSON alerts, including ``agent_name``.

Windows ``check_attrs`` and ``check_acl`` stay off unless set on a
``<directories>`` entry. Turning either on re-baselines those paths once.

OSSEC 4.5.0 Migration Notes
---------------------------

**Hostname and Agent Identity in Rules (#1668)**
  Starting in 4.5.0, agent-forwarded syslog lines preserve the device hostname
  reported in the syslog header for ``<hostname>`` rule matching. The reporting
  OSSEC agent identity is separated and matched using ``<agent_name>`` or
  ``<agent_name_pcre2>``, and the log file path or queue location is matched using
  ``<location>`` or ``<location_pcre2>``. Custom rules that previously relied on
  ``<hostname>`` matching the OSSEC agent name should be reviewed and migrated to
  ``<agent_name>``.

**Database Output: MySQL Location ID Widening**
  The MySQL schema for ``location.id`` has been widened from ``SMALLINT UNSIGNED``
  to ``INT UNSIGNED`` to prevent ID exhaustion in environments with large numbers
  of unique log locations. Existing database installations should apply the migration
  script provided in the source repository:
  ``contrib/upgrade-location-id-mysql.sql``.

**Log Rotation for ossec.log (#704)**
  ``ossec-monitord`` on the manager now handles daily rotation of ``ossec.log``
  into ``logs/ossec/YYYY/Mon/ossec-DD.log``, with optional GPG signing and compression.
  Logrotate configurations on managers no longer rotate ``ossec.log`` using
  ``copytruncate``. Standalone agent installations continue to use an agent-specific
  logrotate configuration.

**Retired Syscheck Prefilter Command**
  The ``<prefilter_cmd>`` option in ``<syscheck>`` has been retired. The tag will
  emit a warning during configuration loading and is ignored.

OSSEC 4.6.1 Migration Notes
---------------------------

**Syscheck MD5 allowlist**
  Managers that enable ``<md5_allowlist>`` / ``<md5_whitelist>`` should
  upgrade to 4.6.1 and keep the manager built with ``USE_SQLITE``.
  This is a maintenance fix for the SQLite lookup; the database path and
  schema are unchanged.

**Windows agent OpenSSL startup**
  Starting in 4.6.1, Windows agents initialize OpenSSL with configuration
  loading disabled and point ``OPENSSL_CONF``, ``OPENSSL_MODULES``, and
  ``OPENSSL_ENGINES`` at the reserved ``NUL`` device. Upgrade Windows
  agents to pick up this hardening. Until then, pre-creating ``C:\usr``
  with ACLs that deny write access to non-administrators remains a
  workaround.

**Non-regular symlink hashes**
  Syscheck now keeps a stable hash for a symlink whose target is not a
  regular file (dangling, directory, FIFO, or device). After upgrading,
  the first scan may emit a one-time integrity change if earlier 4.6.0
  scans stored alternating ``none`` and target-path hashes.

OSSEC 4.6.0 Migration Notes
---------------------------

**Windows Agent File Diffs (report_changes)**
  Starting in 4.6.0, Windows agents with ``report_changes="yes"`` store file
  content snapshots under ``queue/diff/local/<sha256>/`` and include content
  diffs in subsequent FIM alerts. The first scan after enabling or upgrading
  creates the initial baseline snapshot without diff text; diffs appear on
  later changes. ``queue/diff`` and ``queue/diff/local`` are restricted to
  SYSTEM and Administrators (protected DACL).

**Database Output: Location Index Scripts**
  Existing MySQL and PostgreSQL ``ossec-dbd`` installations can apply the
  location index upgrade scripts in ``src/os_dbd/upgrade-location-index-mysql.sql``
  and ``src/os_dbd/upgrade-location-index-postgresql.sql`` to speed up location
  lookups.

See also
--------

* :ref:`aes_encryption`
* :ref:`ossec_config.client`
* :ref:`ossec_config.remote`
* :ref:`ossec_config.syscheck`
* :ref:`changelog`
