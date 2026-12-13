一、我使用的是pyenv来安装的

```ba
C:\Users\DL>pyenv install 3.13.12
:: [Info] ::  Mirror: https://www.python.org/ftp/python
:: [Info] ::  Mirror: https://downloads.python.org/pypy/versions.json
:: [Info] ::  Mirror: https://api.github.com/repos/oracle/graalpython/releases
:: [Downloading] ::  3.13.12 ...
:: [Downloading] ::  From https://www.python.org/ftp/python/3.13.12/python-3.13.12-amd64.exe
:: [Downloading] ::  To   D:\developtools\pyenv\pyenv-win\install_cache\python-3.13.12-amd64.exe
:: [Installing] ::  3.13.12 ...
:: [Info] :: completed! 3.13.12

C:\Users\DL>pyenv versions
  2.7.18
  3.13.12
* 3.13.4 (set by D:\developtools\pyenv\pyenv-win\version)
C:\Users\DL>
C:\Users\DL>pyenv global 3.13.12
C:\Users\DL>pyenv versions
  2.7.18
* 3.13.12 (set by D:\developtools\pyenv\pyenv-win\version)
  3.13.4

C:\Users\DL>
```

二、在指定目录下安装虚拟环境

```bat
D:\developtools\pyenv\envs>pyenv

# 创建虚拟环境前，一定要注意版本
D:\developtools\pyenv>pyenv version
3.13.12 (set by D:\developtools\pyenv\pyenv-win\version)

D:\developtools\pyenv>python -m venv python3_13_12

# 可以看见在当前目录下创建了对应的虚拟环境

# 这里是激活虚拟环境
D:\developtools\pyenv>.\python3_13_12\Scripts\activate

(python3_13_12) 

(python3_13_12) D:\developtools\pyenv\envs>pip install langchain==1.2.12
# 查看安装是否成功！
(python3_13_12) D:\developtools\pyenv\envs>pip freeze
annotated-types==0.8.0
anyio==4.15.1
certifi==2026.7.22
charset-normalizer==3.5.2
distro==1.9.0
h11==0.16.0
httpcore==1.0.9
httpcore2==2.13.1
httpx==0.28.1
httpx2==2.13.1
idna==3.20
jsonpatch==1.35
jsonpointer==3.2.1
langchain==1.2.12
langchain-core==1.6.9
langchain-protocol==0.0.19
langgraph==1.1.10
langgraph-checkpoint==4.2.0
langgraph-prebuilt==1.0.13
langgraph-sdk==0.3.15
langsmith==0.14.7
orjson==3.13.0
ormsgpack==1.12.2
packaging==26.3
pydantic==2.14.0
pydantic_core==2.50.0
PyYAML==6.0.3
requests==2.34.2
requests-toolbelt==1.0.0
sniffio==1.3.1
tenacity==9.2.1
truststore==0.10.4
typing-inspection==0.4.4
typing_extensions==4.16.0
urllib3==2.8.0
uuid_utils==0.17.1
websockets==17.2
xxhash==4.0.1
zstandard==0.25.0

(python3_13_12) D:\developtools\pyenv\envs>
```

