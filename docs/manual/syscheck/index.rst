.. _manual-syscheck:

Syscheck
========

**Syscheck** is the name of the integrity checking process inside OSSEC. It runs periodically 
to check if any configured file (or registry entry on Windows) has changed.

Why Integrity checking?
-----------------------

This is the explanation from the `OSSEC book`_:

.. _OSSEC book: http://www.amazon.com/OSSEC-Host-Based-Intrusion-Detection-Guide/dp/159749240X

    There are multiple types of attacks and many attack vectors, but there
    is one thing unique about all of them: they leave traces and always change
    the system in some way. From viruses that modify a few files, to kernel-level
    rootkits that alters the kernel, there is always some change in the
    integrity of the system.

    Integrity checking is an essential part of intrusion detection, that
    detects changes in the integrity of the system. OSSEC does that by
    looking for changes in the MD5, SHA1, and SHA256 checksums of the key files in the
    system and on the Windows registry.

    The way it works is that the agent scans the system every few hours
    (user defined) and send all the checksums to the server. The server
    stores the checksums and look for modifications on them. An alert
    is sent if anything changes.

Quick facts
-----------

* How often does it run? 
  
  - By default every 6 hours, but the frequency or time/day are configurable.

* Where is the database stored? 
  
  - On the manager in ``/var/ossec/queue/syscheck``.

* How does it help with compliance? (PCI DSS, etc) 

  - It helps with sections 11.5 (install FIM software) and 10.5 (integrity checking of log files) of PCI.

* How much CPU does it use? 
  
  - The scans are performed slowly to avoid using too much CPU/memory.

* Are large files supported?

  - Starting with OSSEC 4.1.0, files larger than 2GB can be monitored and hashed.

* How are false positives handled? 
  
  - Files can be ignored manually in the configuration or using rules. By default when a file has changed 3 times further changes are automatically ignored.

Realtime options
----------------

``ossec-syscheckd`` is able to check file integrity in near realtime on Windows and modern Linux distros. Windows comes with support out of the box, but on Linux systems inotify packages may need to be installed. Check for inotify dev packages, and possibly an inotify-tools package.

Configuration options
---------------------

These configuration options can be specified in each agent's ossec.conf file, except 
for the ``auto_ignore`` and ``alert_new_file`` which apply to manager and local installs. The 
``ignore`` option applies to all agents if specified on the manager.


.. include:: ../../syntax/ossec_config.syscheck.trst 

Configuration Examples
----------------------

To configure syscheck, a list of files and directories must be provided. The check_all option checks md5, sha1, sha256 (enabled by default since 4.0.0), owner, and permissions of the file.

Example:

.. code-block:: xml

    <syscheck>
        <directories check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
        <directories check_all="yes">/root/users.txt,/bsd,/root/db.html</directories>
    </syscheck>

Files and directories can be ignored using the ``ignore`` option (or ``registry_ignore`` for Windows registry entries):

.. code-block:: xml

    <syscheck>
        <ignore>/etc/random-seed</ignore>
        <ignore>/root/dir</ignore>
        <ignore type="sregex">.log$|.tmp</ignore>
    </syscheck>

The ``type`` attribute can be set to sregex to specify a :ref:`regex` in the ignore option.

.. code-block:: xml

    <syscheck>
        <ignore type="sregex">^/opt/application/log</ignore>
    </syscheck>

A local rule can be used to modify the severity for changes to specific files or directories:

.. code-block:: xml

    <rule id="100345" level="12">
        <if_matched_group>syscheck</if_matched_group>
        <match>/var/www/htdocs</match>
        <description>Changes to /var/www/htdocs - Critical file!</description>
    </rule>

In the above example, a rule was created to alert with high severity (12) for changes to the files in the htdocs directory.

Real time Monitoring
--------------------

OSSEC supports realtime (continuous) file integrity monitoring on Linux (support was added kernel version 2.6.13) and Windows systems.

The configuration is very simple. In the ``<directories>`` option where you specify what directories to monitor, adding ``realtime="yes"`` will enable it.

.. warning::

   **``realtime="yes"`` does not make every ``check_*`` option instantaneous.** Realtime
   monitoring uses filesystem notifications (inotify on Linux, ``ReadDirectoryChangesW`` on
   Windows) to detect changes quickly, but only **file content integrity** (checksum/size
   changes on existing files) is evaluated in near real time. See :ref:`syscheck-realtime-limits`
   below.

For example:

.. code-block:: xml

    <syscheck>
        <directories realtime="yes" check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
        <directories check_all="yes">/bin,/sbin</directories>
    </syscheck>

In this case, the directories /etc, /usr/bin and /usr/sbin will be monitored in real time. The same applies to Windows too.

.. _syscheck-realtime-limits:

Realtime limitations
^^^^^^^^^^^^^^^^^^^^

Although ``check_all="yes"`` enables permission, ownership, group, size, and checksum
monitoring for a directory, **realtime mode only alerts immediately for content integrity
changes** (for example MD5, SHA1, or SHA256 hash changes) on files already present in the
syscheck database.

The following are **not** detected immediately when only realtime monitoring is enabled:

* **Permission changes** (``check_perm``) — ``chmod`` and similar attribute updates are
  picked up on the next **scheduled scan**, not instantly.
* **Ownership or group changes** (``check_owner``, ``check_group``) — same as permissions;
  wait for the next scheduled scan.
* **New files** — requires the ``alert_new_files`` option and a full scan; see
  :doc:`Why aren't new files creating an alert? </docs/faq/syscheck>`.

Additionally:

* **`auto_ignore`** is enforced on the manager when processing syscheck events from
  scheduled scans. It **does not apply** to alerts generated by the realtime monitoring
  path. For frequently changing files in realtime directories, use ``<ignore>`` or a local
  rule instead.

If you need immediate alerting on permission or ownership changes, combine realtime with an
appropriate scan ``frequency`` and accept that metadata-only changes may lag until the next
scan completes.

.. warning:: 

    The real time monitoring will not start immediately. First ossec-syscheckd needs to scan the file system and add each sub-directory to the realtime queue.
    It can take a while for this to finish (wait for the log "ossec-syscheckd: INFO: Starting real time file monitoring" ).

.. note:: 

    Real time only works with directories, not individual files. So you can monitor the /etc 
    or C:\\program files directory, but not an individual file like /etc/file.txt.

.. note:: 

    Both rootcheck and syscheck runs on the same thread, so when rootcheck is running, the inotify events would get queued until it finishes.


Report Changes
--------------

OSSEC supports sending diffs when changes are made to text files on Linux, Unix, and (starting in 4.6.0) Windows agents.

Configuring syscheck to show diffs is simple, add ``report_changes="yes"`` to the ``<directories`` option. 
For example:

.. code-block:: xml

    <syscheck>
        <directories report_changes="yes" check_all="yes">/etc</directories>
        <directories check_all="yes">/bin,/sbin</directories>
    </syscheck>

.. note:: 

    Report Changes is intended for text files. On Unix/Linux agents, snapshots are stored
    inside ``/var/ossec/queue/diff/local/dir/file``. On Windows agents (4.6.0+), snapshots
    are stored under ``queue/diff/local/<sha256>/`` (restricted to SYSTEM and Administrators)
    and diffs are generated with ``fc.exe /n /t`` in the same ``<`` / ``---`` / ``>`` format
    as Unix ``diff(1)``.

    When a diff exceeds the maximum message size, OSSEC truncates the output and records
    a notice in the alert rather than failing silently.
    
    If OSSEC has not been compiled with libmagic support (or on Windows), report_changes will
    copy any file designated, e.g. mp3, iso, executable, /chroot/dev/urandom (bounded by
    ``syscheck.diff_max_size`` and ``syscheck.diff_quota_size``). So unless libmagic is used,
    be very careful on which directory you enable report_changes.


MD5 whitelist database
----------------------

`ossec-analysisd` can query an sqlite database for known-good md5 hashes.
The database should contain the hashes, file names, and an optional date.
Managers that enable this feature should run 4.6.1 or later and be built
with ``USE_SQLITE``.

This feature uses code from `Xavier Mertens. <https://blog.rootshell.be/2013/05/13/improving-file-integrity-monitoring-with-ossec/>`_

Configure the database in `ossec.conf`:

.. code-block:: xml

   </global>
     <md5_whitelist>/rules/lists/md5whitelist.db</md5_whitelist>
   </global>

Schema:

.. code-block:: sql

   CREATE TABLE files (
       md5sum VARCHAR(32),
       file VARCHAR(256),
       time DATETIME
   );
   CREATE UNIQUE INDEX files_idx ON files(md5sum);



.. include:: ../../faq/syscheck.rst

See also
--------

* :ref:`ossec_config.syscheck` — configuration reference
* :ref:`ossec-syscheckd` — daemon manual page
* :ref:`upgrade-migration` — SHA-256 default behavior in 4.0.0+
