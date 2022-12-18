### Pycharm Setup New Flask Proj

### virtual Env Setup

### Install packages
> in pycharm terminal, this is already activate the virtual Env
* pip install flask

### Output requirement file

### run the application
** in the virtual env:  
-> set FLASK_APP="app.py"  
-> set FLASK_ENV="development"  
-> python -m flask run  

** this seems setup var in global shell  
PS C:\Users\16881\Desktop\coding\flask> set $env:FLASK_APP="flashcards.py"  
PS C:\Users\16881\Desktop\coding\flask> set $env:FLASK_ENV = "development"  
PS C:\Users\16881\Desktop\coding\flask> python -m flask run   

### list all endpoints:
-> import app_name
-> app_name.app.url_map <go>