# Terraform I

## Getting Started

### 1. Install Terraform 

```
brew install terraform
```

### 2. Login into AWS from the CLI with 
```
aws login
```

### 3. Export credentials to the environment
```
eval "$(aws configure export-credentials --format env)"
```

### 4. Setup Terraform
```terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.25.0"
    }
  }

  required_version = ">= 1.2"
}

provider "aws" {
  region = "us-west-2"
}
```

### 5. Create an EC2 instance
```terraform
data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  owners = ["099720109477"] # Canonical
}

resource "aws_instance" "app_server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t2.micro"

  tags = {
    Name = "learn-terraform"
  }
}
```

