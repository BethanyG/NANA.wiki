1.  Clone NANA repo & change to the NANA folder.  

2.  Make a **python 2.7.13** _virtualenv_ via your favorite method.  

    [**Conda**](https://conda.io/docs/using/envs.html#create-an-environment) ||  [**virtualenv**](https://virtualenv.pypa.io/en/stable/userguide/#usage)  ||  [**virtualenvwrapper**](https://virtualenvwrapper.readthedocs.io/en/latest/command_ref.html)  
 
3.  Activate the environment  

    *source activate* [environment] || *source activate* [environment] || *workon* [environment]  

4.  Either *pip install*  from the *requirements.txt* file (Mac) or *requirements_win.txt* (Win) under NANA folder:  
    **pip on Windows** - at command prompt for env:  
      *  **_pip install wheel_**  
      *  **_pip install http://www.voidspace.org.uk/python/pycrypto-2.6.1/pycrypto-2.6.1-cp27-none-win_amd64.whl_** 
      * **_pip install -r requirements_win.txt_**

    **pip on Mac** - at command prompt for env:  
      *  **_pip install -r requirements.txt_**

5.  Once all dependancies have been installed, start the server from your active environment:  

    at the command prompt inside the virtualenv:  **_python server.py_**

6.  The server should be running on _http://0.0.0.0:5000/_  
    (**_http://localhost:5000_** for Windows)
 
    Pasting the following URL into the [Analyze] field should produce a cleaned recipe:  
      http://www.manjulaskitchen.com/carrot-ginger-soup/
