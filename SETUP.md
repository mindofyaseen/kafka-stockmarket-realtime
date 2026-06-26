# Setup Guide

Quick reference for setting up this project from scratch.

## Prerequisites Checklist

- [ ] Python 3.7+ installed
- [ ] AWS account with billing enabled
- [ ] AWS CLI configured (`aws configure`)
- [ ] Jupyter Notebook installed (`pip install jupyter`)
- [ ] SSH client available

## Step-by-Step Setup

### 1. Local Environment Setup

```bash
# Clone the repository
git clone <repository-url>
cd stockmarket-kafka-project

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy environment template
cp .env.example .env

# Edit .env with your configuration
# Use your preferred editor
```

### 2. AWS EC2 Setup

```bash
# Launch EC2 instance via AWS Console
# - AMI: Amazon Linux 2023
# - Instance Type: t2.small (recommended) or t2.micro
# - Key Pair: Create and download .pem file
# - Security Group: Allow SSH (22) and Kafka (9092)

# Save your .pem file to secrets/
mv ~/Downloads/your-key.pem secrets/
chmod 400 secrets/your-key.pem

# Connect to EC2
ssh -i secrets/your-key.pem ec2-user@<your-ec2-public-ip>
```

### 3. Kafka Installation on EC2

```bash
# Install Java 17
sudo yum install java-17-amazon-corretto -y
java -version

# Download and extract Kafka
wget https://downloads.apache.org/kafka/4.2.0/kafka_2.13-4.2.0.tgz
tar -xzf kafka_2.13-4.2.0.tgz
cd kafka_2.13-4.2.0

# Configure Kafka
sudo nano config/server.properties
# Update: advertised.listeners=PLAINTEXT://<your-ec2-public-ip>:9092

# Initialize Kafka storage (one-time)
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties

# Start Kafka
export KAFKA_HEAP_OPTS="-Xmx256M -Xms128M"
bin/kafka-server-start.sh config/server.properties
```

### 4. Create Kafka Topic

```bash
# In a new terminal, SSH to EC2 again
cd kafka_2.13-4.2.0

# Create topic
bin/kafka-topics.sh --create \
  --topic demo_test \
  --bootstrap-server <your-ec2-public-ip>:9092 \
  --replication-factor 1 \
  --partitions 1

# Verify topic creation
bin/kafka-topics.sh --list --bootstrap-server <your-ec2-public-ip>:9092
```

### 5. AWS S3 Setup

```bash
# Create S3 bucket
aws s3 mb s3://your-kafka-stock-market-bucket --region us-east-1

# Verify bucket
aws s3 ls

# Update .env file with bucket name
```

### 6. Configure Notebooks

Update the following in both notebooks:

**KafkaProducer.ipynb:**
```python
producer = KafkaProducer(
    bootstrap_servers=['<your-ec2-public-ip>:9092'],  # Update this
    value_serializer=lambda x: dumps(x).encode('utf-8')
)
```

**KafkaConsumer.ipynb:**
```python
consumer = KafkaConsumer(
    'demo_test',
    bootstrap_servers=['<your-ec2-public-ip>:9092'],  # Update this
    value_deserializer=lambda x: loads(x.decode('utf-8'))
)

# Update S3 bucket name
s3.open("s3://your-kafka-stock-market-bucket/stock_market_{}.json".format(count), 'w')
```

### 7. Run the Pipeline

```bash
# Start Jupyter
jupyter notebook

# Open and run KafkaProducer.ipynb
# Open and run KafkaConsumer.ipynb (in another browser tab)
```

### 8. AWS Glue & Athena Setup

**Glue Crawler:**
1. AWS Console → Glue → Crawlers → Create Crawler
2. Name: `stock-market-crawler`
3. Data source: S3 path to your bucket
4. IAM role: Create with S3 read access
5. Database: Create `stock_market_db`
6. Run crawler

**Athena:**
1. AWS Console → Athena
2. Settings → Manage → Set query result location (S3 bucket)
3. Select database: `stock_market_db`
4. Run queries on your data

## Verification Checklist

- [ ] Kafka is running on EC2 (`ps aux | grep kafka`)
- [ ] Port 9092 is accessible (`telnet <ec2-ip> 9092`)
- [ ] Topic `demo_test` exists
- [ ] Producer sends messages successfully
- [ ] Consumer receives messages
- [ ] Data appears in S3 bucket
- [ ] Glue crawler catalogs data
- [ ] Athena can query the data

## Common Issues

### Port 9092 Not Accessible
- Check EC2 Security Group inbound rules
- Verify `advertised.listeners` in server.properties
- Test locally first: `localhost:9092`

### Memory Issues on t2.micro
- Use `export KAFKA_HEAP_OPTS="-Xmx256M -Xms128M"`
- Consider upgrading to t2.small

### AWS Credentials Not Found
- Run `aws configure`
- Or attach IAM role to EC2 instance

### EC2 IP Changed
- EC2 public IPs change on restart
- Use Elastic IP for static address
- Or update notebooks after each restart

## Cost Optimization

- **Stop EC2 when not in use** - Avoid unnecessary charges
- **Use t2.micro** - Free tier eligible (750 hours/month)
- **Delete S3 objects** - After testing, clean up data
- **Use Glue on-demand** - Only run crawler when needed
- **Monitor Athena queries** - Charged per TB scanned

## Next Steps

After setup is complete:
1. Test the full pipeline end-to-end
2. Experiment with different data sources
3. Add data transformations in the consumer
4. Set up monitoring and alerting
5. Implement error handling and retry logic
6. Scale to multiple partitions and consumers

## Support

For issues or questions:
- Check the [Troubleshooting](README.md#troubleshooting) section
- Review [command_kafka.txt](command_kafka.txt) for CLI reference
- Open an issue in the repository
