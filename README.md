docker pull lukasclarysse/docufix_group05:latest

make sure you have a .env file 
these models have been tested and verified:
qwen2.5:3b
qwen2.5:7b
llama3


docker run -d --name docufix_group05 --network ollama-net -p 8000:8000 --env-file .env lukasclarysse/docufix_group05:latest

# DocuFix (Group 05)

## Run the container

1. Make sure the `ollama-net` Docker network exists (or create it):
```bash
docker network create ollama-net
```
2. Create a .env file (see .env.example in this repo)
choose your LLM_MODEL, below is a list of the models that have been tested and are verified
- qwen2.5:3b
- qwen2.5:7b
- llama3

3. pull and start the container
```bash
docker pull lukasclarysse/docufix_group05:latest
docker run -d --name docufix_group05 --network ollama-net -p 8000:8000 --env-file .env lukasclarysse/docufix_group05:latest
```