FROM golang:1.23-alpine AS builder

WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY api ./api
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/api ./api

FROM alpine:3.20

WORKDIR /app

COPY --from=builder /out/api ./api

EXPOSE 8080

CMD ["./api"]
