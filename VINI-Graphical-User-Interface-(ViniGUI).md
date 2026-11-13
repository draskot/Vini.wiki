Introduction
This is a guide for developing the Vini graphical user interface on a supercomputer using Flask for back-end development and Visual Studio Code (VS Code) for remote development. It includes user verification functionality via usernames and SSH key-based authentication.

Author: Tia Rapo, Faculty of Electrical Engineering and Computing (FER), University of Zagreb 

1. Prerequisites:
	• Ensured SSH access to the supercomputer on which Vini is installed.
	• SSH key-based authentication for secure login.
2. Development Environment:
	• Local machine with VS Code software and its extensions for remote development installed.
	• Supercomputer on which Vini, Python, Flask, and Paramiko are installed.
3. Tools and Libraries:
	• Flask: Python web framework for developing back-end and front-end web applications.
	• Paramiko: Python library for SSH communication (for interacting with Vini).
4. VS Code Extensions:
	• Remote - SSH: Enables connecting Visual Studio Code tools with the supercomputer via SSH.
	• Python: Provides support for the Python language and its tools.
	• Jinja: Provides support for the Jinja templating language, which is commonly used in Flask applications to create HTML templates.
	• Flask Snippets: A collection of snippets for common Flask operations, which can be quickly and easily inserted into Flask code.
	• Live Server: A local development server with live reload capability for static and dynamic web pages.
	• Pylance: Fast and accurate Python code analysis and IntelliSense (code auto-completion and tips for writing code faster with fewer errors).
5. Setting up an Apache server for Flask on a virtual machine. Here we use the eth.irb.hr VM!
	• On eth.irb.hr, Apache is already installed. Otherwise, it needs to be installed with:
sudo apt install apache2 -y
	• Install mod_wsgi so Apache can serve Python applications:
sudo apt install libapache2-mod-wsgi-py3 -y
	• Create a WSGI file (flaskapp.wsgi) for the Flask application in the Flask application folder with the following content:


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

• Enable the new site and the mod_wsgi module:
  sudo a2enmod wsgi
  sudo a2ensite flaskapp

• Apache restart:
  sudo systemctl restart apache2

• Configure Apache to use HTTPS:
  sudo apt install certbot python3-certbot-apache -y
  sudo certbot --apache -d eth.irb.hr


6. Developing the Vini GUI Software
• Open VS Code and install the Remote - SSH extension.
• Use the command Remote-SSH: Connect to Host... in the VS Code Command Palette (Ctrl+Shift+P or Cmd+Shift+P).
• Enter the SSH connection details for the supercomputer (username, hostname/IP).
• SSH into the supercomputer → create a directory for your Flask project.
• Install the Flask and Paramiko software using pip.
• Create the Flask application and test it.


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

