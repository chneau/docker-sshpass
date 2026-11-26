# docker-sshpass

Docker image bundling sshpass for scripted SSH logins.

The image contains `sshpass` on a minimal base, so CI jobs can supply a password over an environment variable without installing packages on the host.

## Usage

```bash
docker build -t docker-sshpass .
docker run --rm -e SSHPASS=secret docker-sshpass sshpass -e ssh user@host
```

## License

MIT
