FROM golang:1.21 AS build

WORKDIR /go/src/app

COPY go.mod ./
COPY *.go .
RUN go mod tidy
RUN CGO_ENABLED=0 go build -o /dispatch .

FROM alpine:3.19

RUN apk add --no-cache ca-certificates

COPY --from=build /dispatch /dispatch

CMD ["/dispatch"]
