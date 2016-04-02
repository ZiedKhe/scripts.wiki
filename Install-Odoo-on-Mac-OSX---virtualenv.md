


    virtualenv Odoo9
    source Odoo9/bin/activate

_To make sure that you use Python 2_
    
    _virtualenv -p /usr/bin/python2.7 ~/.virtualenvs/odoo-louve/_

Install Odoo and Pycharm
http://bloopark.de/blog/the-bloopark-times-1/post/setup-odoo-development-on-os-x-with-pycharm-109

When starting localhost:8069 you could have some issues with "lesscss"
    brew install npm
    npm install less --global
    npm install less-plugin-clean-css

    git clone --depth 1 https://github.com/odoo/odoo.git
    pip install lxml
    pip install passlib
    pip install werkzeug
    pip install decorator python-dateutil pytz psycopg2
    python odoo.py
    sudo su - postgres (superuser password required)
    psql
    postgres=# create user openerp with password 'openerp';
    ALTER USER openerp CREATEDB;
    python odoo.py --addons=/Users/[username]/Odoo/Odoo/9.0/addons --db_user=openerp --db_password=openerp --xmlrpc-interface=127.0.0.1
    npm install -g less
    npm install -g less-plugin-clean-css