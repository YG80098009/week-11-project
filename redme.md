# Contact Manager API

A REST API for managing contacts, built with FastAPI and MongoDB, orchestrated with Kubernetes.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/contacts` | Get all contacts |
| POST | `/contacts` | Create a new contact |
| PUT | `/contacts/{id}` | Update an existing contact |
| DELETE | `/contacts/{id}` | Delete a contact |

## Prerequisites

- Docker
- minikube (or other local Kubernetes)
- kubectl

## Setup Instructions

### 1. Clone the Repository

```
git clone 
cd contact_manager_2
```

### 2. Build and Push Docker Image

```
cd app
docker build -t yehudagav/contacts-api:v1 . 
docker login
docker push yehudagav/contacts-api:v1 
cd ..
```

### 3. Start Kubernetes Cluster

```
minikube start
```

### 4. Deploy All Resources
```
kubectl apply -f k8s/ 
```
or
```
kubectl apply -f k8s/mongodb-pod.yaml
kubectl apply -f k8s/mongodb-service.yaml
kubectl apply -f k8s/api-pod.yaml
kubectl apply -f k8s/api-service.yaml
```

### 5. Wait for Pods to be Ready

Wait 30-60 seconds, then verify both pods show "Running" status:

```
kubectl get pods
```

Expected output:
```
NAME      READY   STATUS    RESTARTS   AGE
api       1/1     Running   0          30s
mongodb   1/1     Running   0          45s
```

### 6. Get the API URL

```
minikube service api-service --url
```

## Testing Instructions

Replace `<API_URL>` with the URL from the previous command.

### Test 1: GET - Get all contacts (should return empty list initially)

```
curl http://127.0.0.1:8000/contacts
```

### Test 2: POST - Create a new contact
```
curl.exe -X POST http://127.0.0.1:8000/contacts -H "Content-Type: application/json" -d '{\"first_name\":\"yehuda\",\"last_name\":\"gav\",\"phone_number\":\"+1-444-1234\"}'
```

### Test 3: GET - Get all contacts again (should show the created contact)

```
curl http://127.0.0.1:8000/contacts
```

### Test 4: PUT - Update the contact
```
curl.exe --% -X PUT "http://127.0.0.1:8000/contacts/69554852148335e88cd16522" -H "Content-Type: application/json" -d "{\"first_name\": \"Yehuda\", \"last_name\": \"Gavrieli\", \"phone_number\": \"+1-222-4321\"}"
```
### Test 5: DELETE - Delete the contact
```
curl.exe --% -X DELETE "http://127.0.0.1:8000/contacts/69554852148335e88cd16522"
```
### Test 6: Verify Error Handling

Update a non-existent contact (should return 404):

```
curl.exe --% -X PUT "http://127.0.0.1:8000/contacts/000000000000000000000000" -H "Content-Type: application/json" -d "{\"first_name\": \"Yehuda\", \"last_name\": \"Gavrieli\", \"phone_number\": \"+1-777-1221\"}"
```

Delete a non-existent contact (should return 404):
```
curl.exe --% -X DELETE "http://127.0.0.1:8000/contacts/000000000000000000000000"
```

## Project Structure

```
week11_k8s_contacts/
├── README.md
├── .gitignore
├── app/
│   ├── Dockerfile
│   ├── main.py
│   ├── data_interactor.py
│   ├── models.py
│   └── requirements.txt
└── k8s/
    ├── mongodb-pod.yaml
    ├── mongodb-service.yaml
    ├── api-pod.yaml
    └── api-service.yaml
```

## Cleanup

```
kubectl delete -f k8s/
minikube stop
```
