We've used Jenkins as our CI/CD tool. To run test:

```bash
source env/bin/activate
echo "Installing requirements"
pip3 install -r python-app/requirements.txt
pip3 install -r python-app/utility/requirements.txt
python3 -m pytest --junitxml results.xml *.py
```

For deployment 

```bash
#!/bin/bash
source env/bin/activate
echo "Killing consumer process"
pkill -f consumer
echo "starting consumer deployment"
cd ..
#By default jenkins kills all processes that it starts, this prevents jenkins for killing the python server that'll start next
export BUILD_ID=dontKillMe 
nohup python3 utility/consumer.py > ~/consumer.log 2>&1 &
ls
echo "Process id of deployed consumer: `pgrep -f consumer`"
echo "Consumer logs in /home/jenkins/consumer.log"
```

