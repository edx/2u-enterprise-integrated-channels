2u-enterprise-integrated-channels
#################################

|pypi-badge| |ci-badge| |codecov-badge| |doc-badge| |pyversions-badge|
|license-badge| |status-badge|

Purpose
*******

This is 2U's fork of `openedx/enterprise-integrated-channels`_. It is published on PyPI
as ``2u-enterprise-integrated-channels``. The Python package (``channel_integrations``),
its Django app labels and its migrations keep their upstream names, so code that
imports ``channel_integrations`` needs no change.

.. _openedx/enterprise-integrated-channels: https://github.com/openedx/enterprise-integrated-channels

An integrated channel is an abstraction meant to represent a third-party system which provides an API that can be used to transmit EdX data to the third-party system. The most common example of such a third-party system is an enterprise-level learning management system (LMS). LMS users are able to discover content made available by many different content providers and manage the learning outcomes that are produced by interaction with the content providers. In such a scenario, EdX would be the content provider while a system like SAP SuccessFactors would be the integrated channel.


Installation
************

Install the 2U distribution::

  pip install 2u-enterprise-integrated-channels

The upstream ``enterprise-integrated-channels`` distribution installs the same
``channel_integrations`` package. Uninstall it first, so the two don't overwrite each
other's files::

  pip uninstall -y enterprise-integrated-channels

Getting Started with Development
********************************

Please see the Open edX documentation for `guidance on Python development`_ in this repo.

.. _guidance on Python development: https://docs.openedx.org/en/latest/developers/how-tos/get-ready-for-python-dev.html

Running tests locally
*********************

Once inside an LMS Devstack container, you'll want to run unit tests via tox::

  tox

tox will run tests via the ``pytest`` inside a virtual environment. If you want to pass
arguments to ``pytest``, you can pass them after a ``--`` in the command::

  tox -- tests/test_channel_integrations/test_api/test_base_views.py -v

It's necessary to use ``tox`` both because of its use of a python virtual environment (which helps
stay isolated from the edxapp python virtual environment), and because it adds the ``mock_apps/``
directory to the ``PYTHONPATH``.

Getting Help
************

Documentation
=============

Start by going through `the documentation`_.  If you need more help see below.

.. _the documentation: https://github.com/edx/2u-enterprise-integrated-channels/blob/main/src/channel_integrations/README.md


More Help
=========

If you're having trouble, we have discussion forums at
https://discuss.openedx.org where you can connect with others in the
community.

Our real-time conversations are on Slack. You can request a `Slack
invitation`_, then join our `community Slack workspace`_.

For anything non-trivial, the best path is to open an issue in this
repository with as many details about the issue you are facing as you
can provide.

https://github.com/openedx/enterprise-integrated-channels/issues

For more information about these options, see the `Getting Help <https://openedx.org/getting-help>`__ page.

.. _Slack invitation: https://openedx.org/slack
.. _community Slack workspace: https://openedx.slack.com/

License
*******

The code in this repository is licensed under the AGPL 3.0 unless
otherwise noted.

Please see `LICENSE.txt <LICENSE.txt>`_ for details.

Contributing
************

Contributions are very welcome.
Please read `How To Contribute <https://openedx.org/r/how-to-contribute>`_ for details.

This project is currently accepting all types of contributions, bug fixes,
security fixes, maintenance work, or new features.  However, please make sure
to discuss your new feature idea with the maintainers before beginning development
to maximize the chances of your change being accepted.
You can start a conversation by creating a new issue on this repo summarizing
your idea.

The Open edX Code of Conduct
****************************

All community members are expected to follow the `Open edX Code of Conduct`_.

.. _Open edX Code of Conduct: https://openedx.org/code-of-conduct/

People
******

The assigned maintainers for this component and other project details may be
found in `Backstage`_. Backstage pulls this data from the ``catalog-info.yaml``
file in this repo.

.. _Backstage: https://backstage.openedx.org/catalog/default/component/enterprise-integrated-channels

Reporting Security Issues
*************************

Please do not report security issues in public. Please email security@openedx.org.

.. |pypi-badge| image:: https://img.shields.io/pypi/v/2u-enterprise-integrated-channels.svg
    :target: https://pypi.org/project/2u-enterprise-integrated-channels/
    :alt: PyPI

.. |ci-badge| image:: https://github.com/edx/2u-enterprise-integrated-channels/workflows/Python%20CI/badge.svg?branch=main
    :target: https://github.com/edx/2u-enterprise-integrated-channels/actions
    :alt: CI

.. |codecov-badge| image:: https://codecov.io/github/edx/2u-enterprise-integrated-channels/coverage.svg?branch=main
    :target: https://codecov.io/github/edx/2u-enterprise-integrated-channels?branch=main
    :alt: Codecov

.. |doc-badge| image:: https://readthedocs.org/projects/enterprise-integrated-channels/badge/?version=latest
    :target: https://docs.openedx.org/projects/enterprise-integrated-channels
    :alt: Documentation

.. |pyversions-badge| image:: https://img.shields.io/pypi/pyversions/2u-enterprise-integrated-channels.svg
    :target: https://pypi.org/project/2u-enterprise-integrated-channels/
    :alt: Supported Python versions

.. |license-badge| image:: https://img.shields.io/github/license/edx/2u-enterprise-integrated-channels.svg
    :target: https://github.com/edx/2u-enterprise-integrated-channels/blob/main/LICENSE.txt
    :alt: License

.. TODO: Choose one of the statuses below and remove the other status-badge lines.
.. |status-badge| image:: https://img.shields.io/badge/Status-Experimental-yellow
.. .. |status-badge| image:: https://img.shields.io/badge/Status-Maintained-brightgreen
.. .. |status-badge| image:: https://img.shields.io/badge/Status-Deprecated-orange
.. .. |status-badge| image:: https://img.shields.io/badge/Status-Unsupported-red
