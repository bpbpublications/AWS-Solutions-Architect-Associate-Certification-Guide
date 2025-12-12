# AWS Solutions Architect Associate Exam Guide: CloudWatch Hands-On Labs

## Introduction

Amazon CloudWatch is a monitoring and observability service that provides data and actionable insights for AWS resources and applications. These hands-on labs will help you understand how to use CloudWatch for monitoring EC2 instances and creating custom metrics and dashboards, which are essential skills for the AWS Solutions Architect Associate exam.

## Lab Prerequisites

- An AWS account (Free Tier eligible)
- Basic understanding of AWS services, particularly EC2
- AWS CLI installed and configured (for Lab 2)

## Lab 1: Monitor EC2 Instance for Critical Workloads Using CloudWatch

**Duration:** Approximately 45 minutes

### Objective

Learn how to set up detailed monitoring for an EC2 instance, create alarms for critical metrics, and configure notifications for when thresholds are breached.

### Step 1: Launch an EC2 Instance with Enhanced Monitoring

1. **Access the EC2 Console**
   - Sign in to the AWS Management Console
   - Navigate to the EC2 service
   - Verify your AWS Region in the top navigation bar

2. **Launch an EC2 Instance**
   - Click **Launch instance**
   - Name your instance "CloudWatch-Monitoring-Lab"
   - Select **Amazon Linux 2023** AMI
   - Choose **t2.micro** instance type (Free Tier eligible)
   - Create or select an existing key pair
   - Configure network settings:
     - Use default VPC
     - Enable Auto-assign public IP
     - Create a security group allowing SSH (port 22) from your IP

3. **Enable Detailed Monitoring**
   - Expand the **Advanced details** section
   - Find **Detailed CloudWatch monitoring**
   - Select **Enable** (Note: This incurs additional charges)

4. **Add User Data to Generate Load**
   - Still in the Advanced details section, scroll to **User data**
   - Enter the following script to generate CPU load periodically:

   ```bash
   #!/bin/bash
   yum update -y
   yum install stress -y
   
   # Create a script that will generate CPU load
   cat > /usr/local/bin/stress-cpu.sh << 'EOF'
   #!/bin/bash
   # Run stress for 5 minutes, then sleep for 2 minutes
   while true; do
     echo "Starting CPU stress test..."
     stress --cpu 1 --timeout 300s
     echo "CPU stress test completed. Sleeping for 2 minutes..."
     sleep 120
   done
   EOF
   
   chmod +x /usr/local/bin/stress-cpu.sh
   
   # Create a systemd service
   cat > /etc/systemd/system/stress-cpu.service << 'EOF'
   [Unit]
   Description=CPU Stress Test Service
   After=network.target
   
   [Service]
   Type=simple
   ExecStart=/usr/local/bin/stress-cpu.sh
   Restart=always
   
   [Install]
   WantedBy=multi-user.target
   EOF
   
   # Enable and start the service
   systemctl enable stress-cpu.service
   systemctl start stress-cpu.service
   ```

5. **Launch the Instance**
   - Click **Launch instance**

### Step 2: Create a CloudWatch Alarm for High CPU Utilization

1. **Navigate to CloudWatch**
   - In the AWS Management Console, go to the CloudWatch service

2. **Create an Alarm**
   - In the left navigation pane, click **Alarms**
   - Click **Create alarm**
   - Click **Select metric**
   - Navigate through: **EC2 > Per-Instance Metrics**
   - Find your instance (search by instance ID if needed)
   - Select the **CPUUtilization** metric
   - Click **Select metric**

3. **Define Alarm Conditions**
   - For **Statistic**, select **Average**
   - For **Period**, select **1 minute**
   - For **Threshold type**, select **Static**
   - For **Condition**, select **Greater than or equal to**
   - For **Threshold value**, enter `70` (percent)
   - Under **Additional configuration**:
     - For **Datapoints to alarm**, enter `3`
     - For **Evaluation periods**, enter `3`
     - This means the alarm will trigger if CPU is ≥ 70% for 3 consecutive periods of 1 minute

4. **Configure Actions**
   - Under **Notification**:
     - Select **Create new topic**
     - Enter a topic name: "EC2-High-CPU-Alert"
     - Enter your email address
     - Click **Create topic**
   - Click **Next**

5. **Add Name and Description**
   - Name: "EC2-High-CPU-Utilization"
   - Description: "Alarm when CPU exceeds 70% for 3 minutes"
   - Click **Next**

6. **Review and Create**
   - Review your settings
   - Click **Create alarm**

7. **Confirm Subscription**
   - Check your email for a subscription confirmation message from AWS
   - Click the **Confirm subscription** link in the email

### Step 3: Create a CloudWatch Dashboard for EC2 Monitoring

1. **Create a Dashboard**
   - In the CloudWatch console, click **Dashboards** in the left navigation pane
   - Click **Create dashboard**
   - Enter "EC2-Monitoring-Dashboard" for the name
   - Click **Create dashboard**

2. **Add Widgets to the Dashboard**
   - Select **Line** widget
   - Click **Next**
   - Search for your EC2 instance metrics:
     - Select **EC2 > Per-Instance Metrics**
     - Find your instance
     - Select the following metrics:
       - CPUUtilization
       - NetworkIn
       - NetworkOut
       - DiskReadBytes
       - DiskWriteBytes
   - Click **Create widget**

3. **Add a CPU Utilization Gauge**
   - Click **Add widget**
   - Select **Gauge**
   - Click **Next**
   - Select **EC2 > Per-Instance Metrics**
   - Find your instance and select **CPUUtilization**
   - Click **Create widget**
   - Configure the gauge:
     - Set the min value to 0
     - Set the max value to 100
     - Add thresholds: Yellow at 50, Red at 70

4. **Save the Dashboard**
   - Click **Save** in the top-right corner

### Step 4: Monitor and Observe

1. **Watch the Dashboard**
   - Observe how the metrics change as the stress test runs
   - Note when the CPU utilization alarm triggers
   - Check your email for alarm notifications

2. **View Alarm History**
   - In the CloudWatch console, go to **Alarms**
   - Select your alarm
   - Click the **History** tab to see when the alarm state changed

3. **View Detailed Metrics**
   - In the CloudWatch console, go to **Metrics > All metrics**
   - Navigate to **EC2 > Per-Instance Metrics**
   - Find your instance and explore the available metrics

### Step 5: Clean Up Resources

1. **Delete the Alarm**
   - In the CloudWatch console, go to **Alarms**
   - Select your alarm
   - Click **Actions > Delete**
   - Confirm deletion

2. **Delete the Dashboard**
   - In the CloudWatch console, go to **Dashboards**
   - Select your dashboard
   - Click **Actions > Delete**
   - Confirm deletion

3. **Terminate the EC2 Instance**
   - Go to the EC2 console
   - Select your instance
   - Click **Instance state > Terminate instance**
   - Confirm termination

4. **Delete the SNS Topic**
   - Go to the SNS console
   - Click **Topics**
   - Select your topic
   - Click **Delete**
   - Confirm deletion

## Lab 2: Publish Custom Metrics and Create a CloudWatch Dashboard

**Duration:** Approximately 60 minutes

### Objective

Learn how to publish custom metrics to CloudWatch and create a comprehensive dashboard to visualize both standard and custom metrics.

### Step 1: Launch an EC2 Instance

1. **Access the EC2 Console**
   - Sign in to the AWS Management Console
   - Navigate to the EC2 service

2. **Launch an EC2 Instance**
   - Click **Launch instance**
   - Name your instance "CloudWatch-Custom-Metrics-Lab"
   - Select **Amazon Linux 2023** AMI
   - Choose **t2.micro** instance type
   - Create or select an existing key pair
   - Configure network settings:
     - Use default VPC
     - Enable Auto-assign public IP
     - Create a security group allowing SSH (port 22) from your IP

3. **Create and Attach IAM Role**
   - Expand the **Advanced details** section
   - For **IAM instance profile**, click **Create new IAM profile**
   - In the new window that opens:
     - Click **Create role**
     - Select **AWS service** as the trusted entity
     - Select **EC2** as the use case
     - Click **Next**
     - Search for and select the **CloudWatchFullAccess** policy
     - Click **Next**
     - Name the role "EC2-CloudWatch-CustomMetrics"
     - Click **Create role**
   - Return to the EC2 launch wizard and refresh the IAM role list
   - Select the newly created role

4. **Launch the Instance**
   - Click **Launch instance**

### Step 2: Connect to the Instance and Install Required Packages

1. **Connect to Your Instance**
   - Use SSH to connect to your instance:
   ```bash
   ssh -i /path/to/your-key.pem ec2-user@your-instance-public-dns
   ```

2. **Install Required Packages**
   ```bash
   sudo yum update -y
   sudo yum install -y aws-cli jq python3 python3-pip
   pip3 install awscli --upgrade --user
   ```

### Step 3: Create a Script to Publish Custom Metrics

1. **Create a Custom Metrics Script**
   ```bash
   mkdir -p ~/cloudwatch-scripts
   cd ~/cloudwatch-scripts
   ```

2. **Create the Script File**
   ```bash
   cat > publish-custom-metrics.sh << 'EOF'
   #!/bin/bash

   # Get instance ID
   INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
   
   # Get memory usage
   MEM_TOTAL=$(free -m | grep Mem | awk '{print $2}')
   MEM_USED=$(free -m | grep Mem | awk '{print $3}')
   MEM_USED_PERCENT=$(echo "scale=2; $MEM_USED/$MEM_TOTAL*100" | bc)
   
   # Get disk usage
   DISK_TOTAL=$(df -m / | tail -1 | awk '{print $2}')
   DISK_USED=$(df -m / | tail -1 | awk '{print $3}')
   DISK_USED_PERCENT=$(echo "scale=2; $DISK_USED/$DISK_TOTAL*100" | bc)
   
   # Get number of processes
   PROCESS_COUNT=$(ps -ef | wc -l)
   
   # Get system load average (1 min)
   LOAD_AVG=$(uptime | awk -F'load average:' '{print $2}' | awk -F, '{print $1}' | tr -d ' ')
   
   echo "Publishing metrics for instance $INSTANCE_ID"
   echo "Memory Used: $MEM_USED_PERCENT%"
   echo "Disk Used: $DISK_USED_PERCENT%"
   echo "Process Count: $PROCESS_COUNT"
   echo "Load Average: $LOAD_AVG"
   
   # Publish memory usage metric
   aws cloudwatch put-metric-data \
     --metric-name MemoryUtilization \
     --namespace "Custom/System" \
     --unit Percent \
     --value $MEM_USED_PERCENT \
     --dimensions InstanceId=$INSTANCE_ID
   
   # Publish disk usage metric
   aws cloudwatch put-metric-data \
     --metric-name DiskUtilization \
     --namespace "Custom/System" \
     --unit Percent \
     --value $DISK_USED_PERCENT \
     --dimensions InstanceId=$INSTANCE_ID
   
   # Publish process count metric
   aws cloudwatch put-metric-data \
     --metric-name ProcessCount \
     --namespace "Custom/System" \
     --unit Count \
     --value $PROCESS_COUNT \
     --dimensions InstanceId=$INSTANCE_ID
   
   # Publish load average metric
   aws cloudwatch put-metric-data \
     --metric-name SystemLoadAverage \
     --namespace "Custom/System" \
     --unit None \
     --value $LOAD_AVG \
     --dimensions InstanceId=$INSTANCE_ID
   EOF
   ```

3. **Make the Script Executable**
   ```bash
   chmod +x publish-custom-metrics.sh
   ```

4. **Test the Script**
   ```bash
   ./publish-custom-metrics.sh
   ```

### Step 4: Set Up a Cron Job to Publish Metrics Regularly

1. **Edit the Crontab**
   ```bash
   crontab -e
   ```

2. **Add the Following Line to Run the Script Every Minute**
   ```
   * * * * * ~/cloudwatch-scripts/publish-custom-metrics.sh >> ~/cloudwatch-scripts/metrics.log 2>&1
   ```

3. **Save and Exit the Editor**
   - If using vi/vim: Press `Esc`, type `:wq`, and press `Enter`

4. **Verify the Cron Job**
   ```bash
   crontab -l
   ```

### Step 5: Create a CloudWatch Dashboard with Custom Metrics

1. **Navigate to CloudWatch**
   - In the AWS Management Console, go to the CloudWatch service

2. **Create a Dashboard**
   - In the left navigation pane, click **Dashboards**
   - Click **Create dashboard**
   - Enter "Custom-Metrics-Dashboard" for the name
   - Click **Create dashboard**

3. **Add Standard EC2 Metrics**
   - Click **Add widget**
   - Select **Line** widget
   - Click **Next**
   - Select **EC2 > Per-Instance Metrics**
   - Find your instance and select:
     - CPUUtilization
     - NetworkIn
     - NetworkOut
   - Click **Create widget**

4. **Add Custom Metrics**
   - Click **Add widget**
   - Select **Line** widget
   - Click **Next**
   - Select **Custom/System**
   - Find your instance and select all custom metrics:
     - MemoryUtilization
     - DiskUtilization
     - ProcessCount
     - SystemLoadAverage
   - Click **Create widget**

5. **Add Memory and Disk Utilization Gauges**
   - Click **Add widget**
   - Select **Gauge**
   - Click **Next**
   - Select **Custom/System**
   - Find your instance and select **MemoryUtilization**
   - Click **Create widget**
   - Configure the gauge:
     - Set the min value to 0
     - Set the max value to 100
     - Add thresholds: Yellow at 60, Red at 80
   
   - Repeat the process for **DiskUtilization**

6. **Add a Text Widget with Dashboard Information**
   - Click **Add widget**
   - Select **Text**
   - Enter the following text:
   ```markdown
   # System Monitoring Dashboard
   
   This dashboard displays both standard EC2 metrics and custom system metrics:
   
   ## Standard Metrics
   - CPU Utilization
   - Network In/Out
   
   ## Custom Metrics
   - Memory Utilization
   - Disk Utilization
   - Process Count
   - System Load Average
   
   Instance ID: [Your-Instance-ID]
   ```
   - Replace `[Your-Instance-ID]` with your actual instance ID
   - Click **Create widget**

7. **Arrange the Dashboard**
   - Drag and resize widgets to create a logical layout
   - Group related metrics together

8. **Save the Dashboard**
   - Click **Save** in the top-right corner

### Step 6: Create an Alarm for Memory Utilization

1. **Navigate to Alarms**
   - In the CloudWatch console, click **Alarms** in the left navigation pane
   - Click **Create alarm**

2. **Select Metric**
   - Click **Select metric**
   - Navigate to **Custom/System**
   - Find your instance and select **MemoryUtilization**
   - Click **Select metric**

3. **Define Alarm Conditions**
   - For **Statistic**, select **Average**
   - For **Period**, select **1 minute**
   - For **Threshold type**, select **Static**
   - For **Condition**, select **Greater than**
   - For **Threshold value**, enter `80` (percent)
   - Under **Additional configuration**:
     - For **Datapoints to alarm**, enter `3`
     - For **Evaluation periods**, enter `3`

4. **Configure Actions**
   - Under **Notification**:
     - Select **Create new topic**
     - Enter a topic name: "Memory-Utilization-Alert"
     - Enter your email address
     - Click **Create topic**
   - Click **Next**

5. **Add Name and Description**
   - Name: "High-Memory-Utilization"
   - Description: "Alarm when memory utilization exceeds 80% for 3 minutes"
   - Click **Next**

6. **Review and Create**
   - Review your settings
   - Click **Create alarm**

7. **Confirm Subscription**
   - Check your email for a subscription confirmation message from AWS
   - Click the **Confirm subscription** link in the email

### Step 7: Generate Load to Test Custom Metrics

1. **Connect to Your Instance**
   - If not already connected, SSH into your instance

2. **Install the Stress Tool**
   ```bash
   sudo yum install -y stress
   ```

3. **Generate Memory Load**
   ```bash
   # Allocate 256MB of memory for 5 minutes
   stress --vm 1 --vm-bytes 256M --timeout 300s
   ```

4. **Monitor the Dashboard**
   - Observe how the memory utilization increases
   - Check if the alarm triggers when the threshold is exceeded
   - Verify that you receive an email notification

### Step 8: Clean Up Resources

1. **Stop the Cron Job**
   ```bash
   crontab -r
   ```

2. **Delete the Alarm**
   - In the CloudWatch console, go to **Alarms**
   - Select your alarm
   - Click **Actions > Delete**
   - Confirm deletion

3. **Delete the Dashboard**
   - In the CloudWatch console, go to **Dashboards**
   - Select your dashboard
   - Click **Actions > Delete**
   - Confirm deletion

4. **Terminate the EC2 Instance**
   - Go to the EC2 console
   - Select your instance
   - Click **Instance state > Terminate instance**
   - Confirm termination

5. **Delete the IAM Role**
   - Go to the IAM console
   - Click **Roles**
   - Search for and select "EC2-CloudWatch-CustomMetrics"
   - Click **Delete**
   - Confirm deletion

6. **Delete the SNS Topic**
   - Go to the SNS console
   - Click **Topics**
   - Select your topic
   - Click **Delete**
   - Confirm deletion

## Key Concepts for the Exam

- **CloudWatch Metrics**: Standard metrics are collected at 5-minute intervals by default; detailed monitoring provides 1-minute intervals
- **Custom Metrics**: Can be published at minimum 1-minute intervals (standard resolution) or 1-second intervals (high resolution)
- **CloudWatch Alarms**: Monitor metrics and trigger actions when thresholds are breached
- **CloudWatch Dashboards**: Customizable home pages in the CloudWatch console that you can use to monitor your resources
- **Metric Namespaces**: Container for metrics; AWS services use the pattern "AWS/service"
- **Dimensions**: Name/value pairs that uniquely identify a metric
- **Statistics**: Metric data aggregations over specified periods
- **Percentiles**: Indicate the relative standing of a value in a dataset

## Exam Tips

- CloudWatch retains metric data as follows:
  - Data points with a period of less than 60 seconds are available for 3 hours
  - Data points with a period of 60 seconds are available for 15 days
  - Data points with a period of 5 minutes are available for 63 days
  - Data points with a period of 1 hour are available for 455 days (15 months)

- EC2 instances need the CloudWatch agent installed to collect memory and disk metrics
- Custom metrics can be published using the AWS CLI, SDKs, or the CloudWatch agent
- CloudWatch Events (now EventBridge) can be used to respond to state changes in AWS resources
- CloudWatch Logs can be used to monitor, store, and access log files from EC2 instances, Lambda functions, and other sources

## Additional Resources

- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Publishing Custom Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html)
- [Using Amazon CloudWatch Dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)
- [Using Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
