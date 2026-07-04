# Collating-Machine
A Machine that collects, verifies, compares and puts in order - collates.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What is the most important fact here, machine?" \
  | uvx collating-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install collating-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
collating-machine -a multilogue.txt
```
Or:
```bash
collating-machine multilogue.txt > response.txt
```
Or:
```bash
collating-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import collating_machine
```
