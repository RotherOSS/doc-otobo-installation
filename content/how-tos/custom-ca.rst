Use an Internal Certificate Authority with Docker
=================================================

OTOBO connects to other servers over TLS.
Examples are mail servers, LDAP directories, web services and OpenID Connect providers.
Some of these servers may use certificates of an internal certificate authority (CA).
OTOBO rejects these connections by default:
the OTOBO Docker image only trusts public CAs.

The file ``docker-compose/otobo-override-custom-ca.yml`` solves this.
It mounts the trust anchor of the Docker host into the containers *web* and *daemon*.
OTOBO then trusts every CA that the host trusts.

.. contents:: Page Contents
   :local:
   :depth: 1


Prerequisites
-------------

- OTOBO runs with Docker, see :doc:`../installation/installation-docker`.
- You have the root certificate of your internal CA in PEM format.
- You have root access to the Docker host.


Add the CA to the Trust Anchor of the Host
------------------------------------------

To add the CA on Ubuntu or Debian:

#. Copy the root certificate to the directory for local CAs.
   The file name must end with ``.crt``.

   .. code-block:: bash

      sudo cp <CA_CERTIFICATE>.crt /usr/local/share/ca-certificates/

#. Update the trust anchor.

   .. code-block:: bash

      sudo update-ca-certificates

   The command adds the CA to ``/etc/ssl/certs/ca-certificates.crt``.

.. seealso::

   - `Install a root CA certificate in the trust store <https://ubuntu.com/server/docs/how-to/security/install-a-root-ca-certificate-in-the-trust-store/>`__ in the Ubuntu Server documentation.
   - `Red Hat Enterprise Linux 10 documentation <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/>`__, search for *Using shared system certificates*.


Activate the Override File
--------------------------

To mount the trust anchor into the containers:

#. Change to the directory of your OTOBO Docker installation.

   .. code-block:: bash

      cd /opt/otobo-docker

#. Open the file ``.env``.

#. Append ``:docker-compose/otobo-override-custom-ca.yml`` to ``COMPOSE_FILE``.

   .. code-block:: bash

      COMPOSE_FILE=docker-compose/otobo-base.yml:docker-compose/otobo-override-https.yml:docker-compose/otobo-override-custom-ca.yml

#. If the trust anchor is not ``/etc/ssl/certs/ca-certificates.crt``, set ``OTOBO_CUSTOM_TRUST_ANCHOR`` to its path.

   .. note::

      On Red Hat Enterprise Linux, the trust anchor is ``/etc/pki/tls/certs/ca-bundle.crt``.
      Add the following line:

      .. code-block:: bash

         OTOBO_CUSTOM_TRUST_ANCHOR=/etc/pki/tls/certs/ca-bundle.crt

#. Recreate the containers.

   .. code-block:: bash

      docker compose up -d

.. note::

   The containers keep the version of the trust anchor that was present when they started.
   After every change of the trust anchor on the host, restart the containers with ``docker compose restart web daemon``.


Check the Connection
--------------------

To check that OTOBO trusts the internal CA, connect from the *web* container to a server that uses a certificate of this CA.
Replace ``<HOST>`` and ``<PORT>``, for example with ``ldap.example.com`` and ``636``.

.. code-block:: bash

   docker compose exec web perl -MIO::Socket::SSL -e 'IO::Socket::SSL->new(PeerAddr => "<HOST>:<PORT>") or die "$IO::Socket::SSL::SSL_ERROR\n"; print "OK\n"'

The command prints ``OK`` if the certificate is trusted.
Otherwise it prints the TLS error, for example ``certificate verify failed``.
