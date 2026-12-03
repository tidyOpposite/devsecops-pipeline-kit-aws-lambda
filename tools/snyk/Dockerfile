# Reviewed upstream Linux/amd64 image. Update the digest and expected CLI
# version together; CI checks the actual binary before AWS credentials exist.
FROM snyk/snyk:linux@sha256:44d8c063b4ade6959b6ba24facade7d893bb578ee35c551bc979f4e27fc5e61b
LABEL org.devsecops.snyk-version="1.1308.4"
# Bypass the upstream entrypoint, which can download a different CLI at runtime.
ENTRYPOINT ["/usr/local/bin/snyk"]
