


    virtualenv Odoo9
    source Odoo9/bin/activate
    git clone https://github.com/odoo/odoo.git
    pip install lxml
    python odoo.py
    sudo su - postgres (superuser password required)
    psql
    postgres=# create user openerp with password 'openerp';
    ALTER USER openerp CREATEDB;
    python odoo.py --addons=/Users/[username]/Odoo/Odoo/9.0/addons --db_user=openerp --db_password=openerp --xmlrpc-interface=127.0.0.1
    npm install -g less
    npm install -g less-plugin-clean-css