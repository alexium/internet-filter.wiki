# Development

Run pylint on the code:

```
pip3 install pylint-flask
pylint --indent-string='  ' --indent-after-paren=2 router/*.py
pylint3 --indent-string='  ' --indent-after-paren=2  --load-plugins pylint_flask portal/*.py portal/tests/*.py              
```

Run unit tests:

```
pip3 install mock
export PYTHONPATH=/home/$USER/internet-filter
./portal/tests/portal_test.py
```