FROM golang:1.26-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o service-b

FROM alpine:latest
RUN apk --no-cache add ca-certificates tzdata
WORKDIR /app
COPY --from=builder /app/service-b .
EXPOSE 8080
ENV OTEL_RESOURCE_ATTRIBUTES="service.name=service-b,service.version=0.1.0"
ENV OTEL_EXPORTER_OTLP_ENDPOINT="http://simplest-collector:4318/"
CMD ["./service-b"]
