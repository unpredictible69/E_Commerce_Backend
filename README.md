# E_Commerce_Backend
First we create a folder project_e_commerece to store our project files using 
```
mkdir project_e_commerce
```
then we install uv (a new python project manager written in rust)
(Linux)
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```
or
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```
(On Arch linux install uv simply using)
```
sudo pacman -S python-uv
```
Now, we initialize our project folder using uv then create a virtual environment. We can use specific version of python using
'uv python list' then use that specific version with our project venv. Here, we're using beta 3.15.
```
cd project_e_commerce
uv init
uv python list
uv install 
