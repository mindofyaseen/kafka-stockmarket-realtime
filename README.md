# Stock Market Real-Time Data Pipeline with Apache Kafka

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![Kafka](https://img.shields.io/badge/Apache%20Kafka-4.2.0-black.svg)](https://kafka.apache.org/)
[![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20EC2%20%7C%20Glue%20%7C%20Athena-orange.svg)](https://aws.amazon.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> A production-ready data engineering pipeline demonstrating real-time stock market data streaming using Apache Kafka, AWS S3, Glue, and Athena.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project implements an end-to-end real-time data pipeline for stock market data processing. It demonstrates industry-standard practices for:

- **Real-time data streaming** with Apache Kafka
- **Cloud-native architecture** using AWS services
- **Scalable data storage** with S3 data lake
- **Automated data cataloging** with AWS Glue
- **SQL-based analytics** with Amazon Athena

**Use Cases:**
- Real-time stock market monitoring
- Financial data analytics
- Event-driven architecture patterns
- Stream processing demonstrations

## 🏗️ Architecture

![Architecture Diagram](./images/architecture.jpg)

### Data Flow

```
Stock Data → Kafka Producer → Kafka Broker (EC2) → Kafka Consumer → AWS S3
                                                                      ↓
                                                                  AWS Glue Crawler
                                                                      ↓
                                                                  Data Catalog
                                                                      ↓
                                                                Amazon Athena
```

### Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Data Source** | CSV Dataset | Historical stock market data |
| **Producer** | Python + kafka-python | Simulates real-time data streaming |
| **Message Broker** | Apache Kafka 4.2.0 (KRaft) | Distributed event streaming |
| **Consumer** | Python + kafka-python | Consumes and processes messages |
| **Storage** | AWS S3 | Data lake for raw and processed data |
| **Catalog** | AWS Glue | Metadata management and ETL |
| **Analytics** | Amazon Athena | Serverless SQL query engine |

## ✨ Features

- ✅ Real-time data streaming with Apache Kafka
- ✅ KRaft mode (Zookeeper-free) for Kafka 4.x
- ✅ Scalable producer-consumer architecture
- ✅ AWS S3 integration for data persistence
- ✅ Automated schema discovery with AWS Glue
- ✅ SQL analytics with Amazon Athena
- ✅ Jupyter notebooks for interactive development
- ✅ Production-ready error handling
- ✅ Comprehensive documentation

## 📦 Prerequisites

### Required

- **Python** 3.7 or higher
- **AWS Account** with access to EC2, S3, Glue, and Athena
- **SSH Client** for EC2 connection
- **Jupyter Notebook** or JupyterLab

### AWS Services

Ensure you have permissions for:
- EC2 (launch instances, manage security groups)
- S3 (create buckets, read/write objects)
- Glue (create crawlers, access data catalog)
- Athena (run queries)
- IAM (create roles and policies)

### System Requirements

- 4GB+ RAM recommended
- Stable internet connection
- Terminal/command-line access

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd stockmarket-kafka-project
```

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment

```bash
cp .env.example .env
# Edit .env with your AWS and Kafka configuration
```

### 4. Set Up AWS Infrastructure

Follow the [Installation Guide](#installation) to:
- Launch EC2 instance
- Install and configure Kafka
- Set up S3 bucket
- Configure security groups

### 5. Run the Pipeline

```bash
# Start Kafka Producer
jupyter notebook KafkaProducer.ipynb

# Start Kafka Consumer (in another terminal)
jupyter notebook KafkaConsumer.ipynb
```

## 📥 Installation

### Step 1: Launch AWS EC2 Instance

1. Open AWS Console → EC2 → Launch Instance
2. **AMI:** Amazon Linux 2023 or Ubuntu 22.04
3. **Instance Type:** t2.micro (free tier) or t2.small
4. **Key Pair:** Create and download `.pem` file
5. **Security Group:** Configure inbound rules:
   - SSH (22) from your IP
   - Custom TCP (9092) from your IP or 0.0.0.0/0

```bash
# Set key permissions
chmod 400 your-key.pem

# Connect to EC2
ssh -i your-key.pem ec2-user@<your-ec2-public-ip>
```

### Step 2: Install Java 17

Kafka 4.x requires Java 17 or higher.

```bash
# Amazon Linux 2023
sudo yum install java-17-amazon-corretto -y

# Ubuntu
sudo apt update
sudo apt install openjdk-17-jdk -y

# Verify installation
java -version
```

### Step 3: Install Apache Kafka

```bash
# Download Kafka 4.2.0
wget https://downloads.apache.org/kafka/4.2.0/kafka_2.13-4.2.0.tgz

# Extract
tar -xzf kafka_2.13-4.2.0.tgz
cd kafka_2.13-4.2.0
```

### Step 4: Configure Kafka

Edit `config/server.properties`:

```bash
sudo nano config/server.properties
```

Update the following line with your EC2 public IP:

```properties
advertised.listeners=PLAINTEXT://<your-ec2-public-ip>:9092
```

**Example:**
```properties
advertised.listeners=PLAINTEXT://54.89.203.129:9092
```

Save and exit (Ctrl+X → Y → Enter).

### Step 5: Start Kafka (KRaft Mode)

Kafka 4.x uses KRaft mode (no Zookeeper required).

```bash
# Generate cluster ID
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"

# Format storage (one-time only)
bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties

# Set heap size for t2.micro
export KAFKA_HEAP_OPTS="-Xmx256M -Xms128M"

# Start Kafka
bin/kafka-server-start.sh config/server.properties
```

### Step 6: Verify Kafka is Running

```bash
# Check process
ps aux | grep kafka | grep -v grep

# List topics
bin/kafka-topics.sh --list --bootstrap-server localhost:9092
```

### Step 7: Create Kafka Topic

```bash
bin/kafka-topics.sh --create \
  --topic demo_test \
  --bootstrap-server <your-ec2-public-ip>:9092 \
  --replication-factor 1 \
  --partitions 1
```

### Step 8: Configure AWS S3

```bash
# Create S3 bucket
aws s3 mb s3://your-kafka-stock-market-bucket

# Verify bucket
aws s3 ls
```

## ⚙️ Configuration

### Environment Variables

Copy `.env.example` to `.env` and configure:

```bash
# Kafka Configuration
KAFKA_BOOTSTRAP_SERVERS=54.89.203.129:9092
KAFKA_TOPIC=demo_test

# AWS Configuration
AWS_REGION=us-east-1
AWS_S3_BUCKET=your-kafka-stock-market-bucket

# EC2 Configuration
EC2_PUBLIC_IP=54.89.203.129
EC2_KEY_PATH=./secrets/your-key.pem
EC2_USER=ec2-user
```

### AWS Credentials

Configure AWS credentials using one of these methods:

**Option 1: AWS CLI**
```bash
aws configure
```

**Option 2: Environment Variables**
```bash
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

**Option 3: IAM Role (Recommended for EC2)**
Attach an IAM role with S3 access to your EC2 instance.

## 🎮 Usage

### Running the Producer

The producer reads stock market data from CSV and streams it to Kafka.

1. Open `KafkaProducer.ipynb` in Jupyter
2. Update the bootstrap server IP in the notebook
3. Run all cells

**Key Configuration:**
```python
producer = KafkaProducer(
    bootstrap_servers=['<your-ec2-public-ip>:9092'],
    value_serializer=lambda x: dumps(x).encode('utf-8')
)
```

### Running the Consumer

The consumer reads from Kafka and writes to S3.

1. Open `KafkaConsumer.ipynb` in Jupyter
2. Update the bootstrap server IP and S3 bucket name
3. Run all cells

**Key Configuration:**
```python
consumer = KafkaConsumer(
    'demo_test',
    bootstrap_servers=['<your-ec2-public-ip>:9092'],
    value_deserializer=lambda x: loads(x.decode('utf-8'))
)
```

### Setting Up AWS Glue Crawler

1. Open AWS Console → Glue → Crawlers
2. Click **Create Crawler**
3. Configure:
   - **Name:** stock-market-crawler
   - **Data Source:** S3 path to your bucket
   - **IAM Role:** Create or select role with S3 access
   - **Database:** Create new database (e.g., stock_market_db)
4. Run the crawler
5. Verify tables in Glue Data Catalog

### Querying with Amazon Athena

1. Open AWS Console → Athena
2. Set query result location (S3 bucket)
3. Select database created by Glue
4. Run SQL queries:

```sql
-- View all data
SELECT * FROM stock_market_table LIMIT 10;

-- Aggregate by date
SELECT date, AVG(close) as avg_close
FROM stock_market_table
GROUP BY date
ORDER BY date DESC;
```

## 📁 Project Structure

```
stockmarket-kafka-project/
├── README.md                      # This file
├── .gitignore                     # Git ignore rules
├── .env.example                   # Environment variables template
├── requirements.txt               # Python dependencies
├── KafkaProducer.ipynb           # Producer implementation
├── KafkaConsumer.ipynb           # Consumer implementation
├── command_kafka.txt              # Kafka CLI commands reference
├── NOTES.md                       # Kafka fundamentals notes
├── naming-convention.txt          # Resource naming conventions
├── data/
│   └── indexProcessed.csv        # Stock market dataset (gitignored)
├── images/
│   ├── architecture.jpg          # Architecture diagram
│   └── kafka-running-on-ec2.png  # Setup screenshot
└── secrets/                       # SSH keys (gitignored)
    └── your-key.pem
```

## 🔧 Troubleshooting

### Common Issues

#### 1. Connection Timeout to Kafka

**Symptoms:** Producer/consumer cannot connect to Kafka broker

**Solutions:**
- Verify Kafka is running: `ps aux | grep kafka`
- Check EC2 security group has port 9092 open
- Confirm `advertised.listeners` is set to public IP
- Test locally first: `localhost:9092`

#### 2. Java Version Error

**Error:** `UnsupportedClassVersionError: class file version 61.0`

**Solution:** Install Java 17+
```bash
sudo yum install java-17-amazon-corretto -y
```

#### 3. Memory Issues on t2.micro

**Error:** `Cannot allocate memory`

**Solution:** Reduce Kafka heap size
```bash
export KAFKA_HEAP_OPTS="-Xmx256M -Xms128M"
```

#### 4. Topic Creation Timeout

**Symptoms:** `Timed out waiting for a node assignment`

**Solutions:**
1. Verify Kafka is running
2. Check security group port 9092 rule
3. Test with localhost first
4. Verify `advertised.listeners` configuration

#### 5. S3 Access Denied

**Error:** `botocore.exceptions.NoCredentialsError`

**Solutions:**
- Configure AWS credentials: `aws configure`
- Attach IAM role to EC2 instance
- Verify S3 bucket permissions

#### 6. EC2 Public IP Changed

**Issue:** IP changes after instance restart

**Solution:** 
- Use Elastic IP for static address
- Or update IP in notebooks after each restart

### Debug Commands

```bash
# Check Kafka process
ps aux | grep kafka | grep -v grep

# Verify port 9092 is listening
ss -tlnp | grep 9092

# Test Kafka locally
bin/kafka-topics.sh --list --bootstrap-server localhost:9092

# Check Kafka logs
tail -f logs/server.log

# Verify advertised listeners
grep -E "^listeners|^advertised" config/server.properties
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📚 Additional Resources

### Documentation
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)
- [AWS Glue Documentation](https://docs.aws.amazon.com/glue/)
- [Amazon Athena Documentation](https://docs.aws.amazon.com/athena/)

### Tutorials
- [Kafka KRaft Mode Guide](https://kafka.apache.org/documentation/#kraft)
- [AWS Glue Crawler Tutorial](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)
- [Athena Getting Started](https://docs.aws.amazon.com/athena/latest/ug/getting-started.html)

### Related Projects
- [Kafka Python Client](https://github.com/dpkp/kafka-python)
- [AWS SDK for Python (Boto3)](https://github.com/boto/boto3)

## 🙏 Acknowledgments

- Apache Kafka community for the excellent streaming platform
- AWS for cloud infrastructure services
- Open-source contributors to kafka-python and related libraries

---

**Built with ❤️ for the data engineering community**

For questions or support, please open an issue in the repository.
