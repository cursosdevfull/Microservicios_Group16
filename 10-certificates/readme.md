# Certificados

### Crear certificado privado
```
openssl genrsa -out ms16.key 2048
```

### Crear la solicitud
```
openssl req -new -key ms16.key -out ms16.csr -subj "/CN=ms16/O=developers"
```

### Crear certificado final
```
openssl x509 -req -in ms16.csr -CA \\wsl.localhost\docker-desktop\tmp\docker-desktop-root\run\config\pki\ca.crt -CAkey \\wsl.localhost\docker-desktop\tmp\docker-desktop-root\run\config\pki\ca.key -CAcreateserial -out ms16.crt --days 365
```