# DocuFix (Group 05)

## Run the container

1. Make sure the `ollama-net` Docker network exists (or create it) and ollama exists:
```bash
docker network create ollama-net

docker run -d --name ollama --network ollama-net -p 11434:11434 -v ollama_data:/root/.ollama ollama/ollama

```
2. Create a .env file (see .env.example in this repo)
choose your LLM_MODEL, below is a list of the models that have been tested and are verified
- qwen2.5:3b
- qwen2.5:7b
- llama3

pull one of these models
```bash
docker exec -it ollama ollama pull qwen2.5:3b
```

1. pull and start the container
```bash
docker pull lukasclarysse/docufix_group05:latest
docker run -d --name docufix_group05 --network ollama-net -p 8000:8000 --env-file .env lukasclarysse/docufix_group05:latest
```

the app will be available at `http://localhost:8000/`