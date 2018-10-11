# Building with pyinstaller for Windows

> python -m pip install -r requirements.txt --upgrade

> pyinstaller -D -n pacli - pa.ico --hidden-import certifi --hiden-import win32timezone --clean pacli\__main__.py

copy the C:\Users\$USER\AppData\Local\Programs\Python\Python36-32\Lib\site-packages\colorful\data to dist\pacli\colorful