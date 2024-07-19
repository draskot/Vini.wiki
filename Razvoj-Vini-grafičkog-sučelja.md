****Razvoj Vini grafičkog sučelja s korisničkom provjerom na superračunalu****

Uvod

Ovo je vodič za razvoj Vini grafičkog sučelja na superračunalu koristeći Flask za pozadinski razvoj i Visual Studio Code (VS Code) za daljinski razvoj. Uključuje funkcionalnost provjere korisnika putem korisničkih imena i provjere autentičnosti temeljene na SSH ključevima.

1. Preduvjeti:
              o Osiguran SSH pristup superračunalu na kojem je Vini instaliran.
              o Autentifikacija temeljenu na SSH ključu za sigurnu prijavu.

2. Razvojno okruženje:
             o Lokalni stroj s instaliranim VS Code softverom i njegovim ekstenzijama za razvoj na daljinu.
             o Superračunalo na kojem su instalirani Vini, Python, Flask i Paramiko.

3. Alati i biblioteke:
            o Flask: Python web framework za razvoj back-end i front-end web aplikacija.
            o Paramiko: Python biblioteka za SSH komunikaciju (za interakciju s Vini).
            
4. VS Code ekstenzije: 

o Remote - SSH: Omogućuje povezivanje Visual Studio Code alata sa superračunalom preko SSH.
o Python: Pruža podršku za Python jezik i njegove alate.
o Jinja: Pruža podršku za Jinja jezik za izradu predložaka, koji se obično koristi u Flask aplikacijama za stvaranje HTML predložaka (template-a).
o Flask Snippets: Skup programa za uobičajene Flask operacije, koji se mogu brzo i jednostavno umetnuti u Flask kod.
o Live Server: Lokalni razvojni poslužitelj s mogućnošću ponovnog uživo (live) učitavanja za statične i dinamičke web stranice.
o Pylance: Brza i točna analiza Python koda i IntelliSense (Automatsko dovršavanje koda i savjeti za brže pisanje koda s manje pogrešaka).

5. Postavljanje Apache servera za Flask na nekoj virtualki. Ovdje koristimo eth.irb.hr virtualku!

• Na eth.irb.hr je Apache već instaliran. Inače ga treba instalirati sa:
  sudo apt install apache2 -y

• Instalirati mod_wsgi kako bi Apache mogao opsluživati Python aplikacije: 
  sudo apt install libapache2-mod-wsgi-py3 –y

• Kreirati WSGI datoteku (flaskapp.wsgi ) za Flask aplikaciju u Flask aplikacijskom folderu slijedećeg sadržaja:

import sys
import logging
logging.basicConfig(stream=sys.stderr)
sys.path.insert(0, "/path/to/your/flask/app")
from app import app as application
application.secret_key = 'Add your secret key'
Kreirati novu Apache konfiguracijsku datoteku /etc/apache2/sites-available/flaskapp.conf  za Flask aplikaciju . Sadržaj datoteke:
<VirtualHost *:80>
    ServerName eth.irb.hr
    WSGIDaemonProcess flaskapp threads=5
    WSGIScriptAlias / /path/to/your/flask/app/flaskapp.wsgi
    <Directory /path/to/your/flask/app>
        Require all granted
    </Directory>
    Alias /static /path/to/your/flask/app/static
    <Directory /path/to/your/flask/app/static>
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/flaskapp_error.log
    CustomLog ${APACHE_LOG_DIR}/flaskapp_access.log combined
</VirtualHost>

• Napraviti <enable> novog sajta i mod_wsgi modula:
  sudo a2enmod wsgi
  sudo a2ensite flaskapp

• Apache restart:
  sudo systemctl restart apache2

• Konfigurirati Apache kako bi mogao koristiti https:
  sudo apt install certbot python3-certbot-apache -y
  sudo certbot --apache -d eth.irb.hr




6. Izrada Vini GUI softvera

• Otvoriti VS Code i instalirati Remote - SSH proširenje.
• Koristiti naredbu Remote-SSH: Connect to Host... u paleti naredbi VS Code (Ctrl+Shift+P ili Cmd+Shift+P).
• Unijeti detalje SSH veze za superračunalo (korisničko ime, ime hosta/IP).
• SSH na superračunalo  kreirati direktorij za svoj Flask projekt.
• Instalirati Flask i Paramiko softver koristeći pip.
• Kreirati Flask aplikaciju i testirati je


Appendix

Primjer Flask aplikacije (app.py) I Flask predloška (index.html). Aplikacija za input parametre prima naziv lijeka i naziv cancer cell linije, pokreće Vini, čeka dok Vini ne završi posao, te vraća rezultat na ekran
app.py

 import paramiko
import time
from flask import Flask, render_template, request, redirect, url_for, session, jsonify
from functools import wraps

app = Flask(__name__)
app.secret_key = 'your_secret_key'

# Configuration for SSH
SC_HOST = 'your_supercomputer_hostname'
SC_PORT = 22

# Dictionary to store job statuses (for demonstration)
job_statuses = {}

def login_required(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        if 'username' not in session:
            return redirect(url_for('login'))
        return f(*args, **kwargs)
    return decorated_function

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        private_key = request.form['private_key']

        if verify_ssh_key(username, private_key):
            session['username'] = username
            return redirect(url_for('home'))
        else:
            return 'Invalid username or SSH key'
    return render_template('login.html')

@app.route('/logout')
def logout():
    session.pop('username', None)
    return redirect(url_for('login'))

@app.route('/')
@login_required
def home():
    return render_template('index.html', title='Home Page', username=session['username'])

@app.route('/run_vini', methods=['POST'])
@login_required
def run_vini():
    drug_name = request.form['drug_name']
    cell_line = request.form['cell_line']
    
    # Submit job to Vini and wait for completion
    job_id = submit_job_to_vini(drug_name, cell_line)
    job_statuses[job_id] = {'status': 'running'}
    
    while job_statuses[job_id]['status'] == 'running':
        time.sleep(5)  # Adjust interval based on your application
        job_statuses[job_id]['status'] = check_job_status(job_id)
    
    # Job is finished, retrieve results
    results = retrieve_job_results(job_id)
    return jsonify(results)

def submit_job_to_vini(drug_name, cell_line):
    try:
        # Connect via SSH and execute Vini command
        ssh_client = paramiko.SSHClient()
        ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        ssh_client.connect(SC_HOST, port=SC_PORT, username=session['username'], key_filename=f'/path/to/private_key_for_{session["username"]}')
        
        # Example command to run Vini
        command = f'Vini --drug {drug_name} --cell {cell_line}'
        
        # Execute the command
        stdin, stdout, stderr = ssh_client.exec_command(command)
        
        # Read output to get job ID or status
        output = stdout.read().decode('utf-8').strip()
        
        # For demonstration, assuming output contains job ID or status
        job_id = output  # Replace with logic to extract job ID
        ssh_client.close()
        
        return job_id
    except Exception as e:
        print(f"Error submitting job: {e}")
        return None

def check_job_status(job_id):
    # Placeholder function to check job status (e.g., query job scheduler via SSH)
    # Replace with actual implementation based on your environment
    import random
    if random.random() < 0.8:
        return 'running'
    else:
        return 'finished'

def retrieve_job_results(job_id):
    # Placeholder function to retrieve job results (e.g., fetch results file via SSH)
    # Replace with actual implementation based on your environment
    return {'result': f'Example result for job_id {job_id}'}

def verify_ssh_key(username, private_key):
    try:
        key = paramiko.RSAKey.from_private_key(private_key)
        client = paramiko.SSHClient()
        client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        client.connect(SC_HOST, port=SC_PORT, username=username, pkey=key)
        client.close()
        return True
    except Exception as e:
        print(f"SSH authentication failed: {e}")
        return False

if __name__ == '__main__':
    app.run(debug=True)

index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Vini GUI</title>
</head>
<body>
    <h1>Welcome, {{ username }}!</h1>
    <p>This is the Vini GUI.</p>
    
    <h2>Run Vini</h2>
    <form action="{{ url_for('run_vini') }}" method="post">
        <label for="drug_name">Drug Name:</label>
        <input type="text" id="drug_name" name="drug_name" required>
        <br>
        <label for="cell_line">Cancer Cell Line:</label>
        <input type="text" id="cell_line" name="cell_line" required>
        <br>
        <button type="submit">Submit</button>
    </form>

    <h2>Job Status</h2>
    <div id="job_status">
        {% if job_id %}
            Job ID: {{ job_id }}<br>
            Status: {{ job_status }}
        {% endif %}
    </div>
    
    <h2>Job Results</h2>
    <div id="job_results">
        {% if job_results %}
            Result: {{ job_results }}
        {% endif %}
    </div>

    <a href="{{ url_for('logout') }}">Logout</a>
</body>
</html>

