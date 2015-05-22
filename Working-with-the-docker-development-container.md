# Download container

docker pull ssuwelack/msml_dev

# Pull runtime scripts

mkdir ~/docker-runtime && cd docker-runtime
git clone https:// github . com/ssuwelack/msml-docker-runtime .

# Start container in interactive mode and mount pycharm and a working folder

/run_msml_dev.sh -t -i -v /opt/pycharm-4.0.1/:/pycharm -v /local_home/suwelack/workspace/:/workspace -v  ssuwelack/msml_dev

