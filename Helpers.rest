=======
Helpers
=======

The Symfony Framework offers a Helper System.
http://symfony.com/doc/current/components/console/introduction.html#console-helpers

n98-magerun comes with a list of special helpers for the command line.

---------------
Database Helper
---------------

Run DB-Query:

.. code-block:: php

  $db = $this->getHelper('database')->getConnection($output);
  $db->query('DELETE FROM foo');

Get all tables:

.. code-block:: php

  $tables = $this->getHelper('database')->getTables();

Check MySQL Privileges:

.. code-block:: php

  $hasPrivileges = $this->getHelper('database')->mysqlUserHasPrivilege('select');

Get MySQL Connection String (for external MySQL cli client)

.. code-block:: php

  $connectionString = $this->getHelper('database')->getMysqlClientToolConnectionString();

Get PDO DSN:

.. code-block:: php

  $dsn = $this->getHelper('database')->dsn();

Return value of a MySQL variable:

.. code-block:: php

  $waitTimeout = $this->getHelper('database')->getMysqlVariableValue('wait_timeout');

----------------
Parameter Helper
----------------

**Ask Store**

Evaluates the parameter "store". As third parameter you can specify a different argument name
if it's not the recommended name "store".

.. code-block:: php

  $this->getHelper('parameter')->askStore($input, $output);

**Ask for website**

.. code-block:: php

  $this->getHelper('parameter')->askWebsite($input, $output);

**Ask for Email**

.. code-block:: php

  $this->getHelper('parameter')->askEmail($input, $output);

**Ask for Password**

.. code-block:: php

  $this->getHelper('parameter')->askPassword($input, $output);

------------
Table Helper
------------

.. code-block:: php

  $table = array();
  $table[] = ('line' => '1', 'firstname' => 'Peter');
  $table[] = ('line' => '2', 'firstname' => 'Lena');
  $this->getHelper('table')->write($output, $table);

----------
TwigHelper
----------

Renders a Twig Template. See [[Twig]] for configuration options.

.. code-block:: php

  $this->getHelper('twig')->render('template_name.twig', array('var1' => 'value1');

Render Twig code directly.

.. code-block:: php

  $this->getHelper('twig')->renderString('{{description | lower}} {{var1}}', array('var1' => 'value1');