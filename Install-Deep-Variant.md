# Install Deep Variant 

### 1.Check the space on the disk and root partitions
    sudo lsblk
* Drive:/mnt/disks/
* It should have 400GB or more

### 2.Update the local repository sources to get the latest versions of the packages needed to install later
    sudo apt-get update 

### 3.Check if Python 3 is installed
    whereis python3 

### 3.1 If its installed, clear a symlink to /usr/bin/python 
    sudo ln -s /usr/bin/python3 /usr/bin/python

### 3.2 If its not installed, install it using APT
    sudo apt-get install python3 

### 4.Install Docker using APT
    sudo apt install docker.io 

### 5.Start the docker service and enable auto-start on reboot
    sudo systemctl start docker 
    sudo systemctl enable docker 

### 5.1 Check Docker version 
    docker --version

### 6.Install Docker-Compose using APT.
    
### 6.1 Install curl if it is not yet installed  
    sudo apt-get update 
    sudo apt-get curl 

### 6.2 Download docker-compose into the system Path location 
    sudo curl -L "https://github.com/docker/compose/releases/download/1.25.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose 

### 6.3 Add execution permission to the docker-compose executable and change owner to the local user 
    sudo usermod -aG docker ubuntu 
    sudo chown ubuntu:ubuntu /var/run/docker.sock 

### 6.4 Check the docker version 
    docker-compose --version

### 7.Pull docker Image(Optional)
    docker pull google/deepvariant:1.1.0
* This step is optional because in the next step when we run the deep variant command,the docker image of the google deep variant will be pulled automatically.

### 8.Deep Variant Command for Variant Calling
    BIN_VERSION="1.1.0" 
    sudo docker run  
    -v "/mnt/disks/snpvariant/deepvariant/input":"/input"  
    -v "/mnt/disks/snpvariant/deepvariant/output":"/output"  
    google/deepvariant:"${BIN_VERSION}" /opt/deepvariant/bin/run_deepvariant  
    --model_type=WGS  
    --ref=/input/GRCh38.fasta  
    --reads=/input/SRR098401.bam  
    --output_vcf=/output/output.vcf.gz  
    --output_gvcf=/output/output.g.vcf.gz  
    --intermediate_results_dir /output/intermediate_results_dir  
    --num_shards=12 