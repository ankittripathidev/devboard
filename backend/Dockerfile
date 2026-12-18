# ============================================================
# Stage 1: Build Go Application
# ============================================================

FROM dhi.io/golang:1-alpine AS builder

# Set working directory
WORKDIR /app

# Copy dependency files
COPY go.mod go.sum ./

# Download Go dependencies
RUN go mod download

# Copy application source code
COPY . .

# Build a statically linked Go binary
RUN CGO_ENABLED=0 go build -o devboard-backend .


# ============================================================
# Stage 2: Production Image
# ============================================================

FROM dhi.io/golang:1-alpine

# Set working directory
WORKDIR /app

# Copy compiled binary from builder stage
COPY --from=builder /app/devboard-backend ./devboard-backend

# Ensure binary has execution permissions
RUN chmod +x ./devboard-backend

# Run application as non-root user
USER nonroot

# Expose application port
EXPOSE 8080

# Start application using exec form
ENTRYPOINT ["./devboard-backend"]
