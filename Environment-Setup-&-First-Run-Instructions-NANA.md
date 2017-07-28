1.  Clone NANA repo & change to the NANA folder.  

2.  Make a **python 2.7.13** _virtualenv_ via your favorite method.  

    [**Conda**](https://conda.io/docs/using/envs.html#create-an-environment) ||  [**virtualenv**](https://virtualenv.pypa.io/en/stable/userguide/#usage)  ||  [**virtualenvwrapper**](https://virtualenvwrapper.readthedocs.io/en/latest/command_ref.html)  
 
3.  Activate the environment  

    *source activate* [environment] || *source activate* [environment] || *workon* [environment]  

4.  Either *conda install* or *pip install*  from the *requirements.txt* file under the main NANA folder:  
    **pip** - at command prompt for env:  **_pip install -r requirements.txt_**  

    **conda** - at command prompt for env:  
    **_while read requirement; do conda install --yes $requirement; done < requirements.txt_**  

5.  Once all dependancies have been installed, start the server from your active environment:  

    at the command prompt inside the virtualenv:  **_python server.py_**

6.  The server should be running on _http://0.0.0.0:5000/_  
 
    Pasting the following URL into the [Analyze] field should produce a cleaned recipe:  
      http://www.manjulaskitchen.com/carrot-ginger-soup/
