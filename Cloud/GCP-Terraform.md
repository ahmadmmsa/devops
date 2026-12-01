# GCP: Terraform

Managing GCP resources with Terraform.

← [Cloud](README.md)

```bash
terraform init      # download provider plugins, init backend
terraform plan      # preview what apply will change
terraform apply     # create/update real infrastructure
terraform destroy   # tear it down
terraform fmt       # auto-format to canonical style
```

```hcl
# layout
# instances/
#   main.tf  providers.tf  variables.tf  outputs.tf
# terraform.tfstate   (created/updated automatically; can live remotely)
```

```hcl
provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}

variable "project_id"     { description = "Your GCP project ID" }
variable "region"         { description = "The region where resources will be created" }
variable "num_webservers" {
  description = "Number of web server instances to create"
  default     = 2
}

resource "google_compute_network" "vpc_network" {
  name                = "my-vpc-network"
  auto_create_subnets = false
}

# multiple subnets with for_each
resource "google_compute_subnetwork" "subnet" {
  for_each      = toset(range(var.num_webservers))
  name          = "my-subnet-${each.key}"
  region        = google_compute_network.vpc_network.region
  ip_cidr_range = "10.1.${each.key}.0/16"
  network       = google_compute_network.vpc_network.self_link
}

resource "google_compute_firewall" "allow_http" {
  name    = "allow-http-traffic"
  network = google_compute_network.vpc_network.self_link
  allow {
    protocol = "tcp"
    ports    = ["80"]
  }
  source_ranges = ["0.0.0.0/0"]
}

# web servers with count
resource "google_compute_instance" "web_server" {
  count        = var.num_webservers
  name         = format("my-webserver-%d", count.index)
  machine_type = "e2-micro"
  zone         = "${google_compute_region.region.zones[0]}"

  boot_disk {
    initialize_params { image = "debian-cloud/debian-11" }
  }
  network_interface {
    network    = google_compute_network.vpc_network.self_link
    subnetwork = google_compute_subnetwork.subnet[count.index].self_link
    access_config { nat_ip = "AUTO_ONLY" }
  }
  depends_on = [google_compute_firewall.allow_http]   # firewall first
}

resource "google_compute_region" "region" {
  name = var.region
}
```

A full HTTPS LB in Terraform wires together: an SSL cert
(`google_compute_ssl_certificate`) with your PEM cert + key; a backend service
(`google_compute_backend_service`, protocol HTTPS) bound to a health check
(`google_compute_health_check`); an instance group exposing port 443; a URL map
(`google_compute_url_map`) routing to the backend; and a forwarding rule
(`google_compute_forwarding_rule`) on 443 referencing the cert and an `ssl_policy`.

```hcl
resource "google_compute_ssl_certificate" "webserver_cert" {
  name              = "my-webserver-cert"
  description       = "SSL certificate for web server"
  certificate       = base64decode(var.certificate_pem)
  private_key       = base64decode(var.private_key_pem)
  certificate_chain = ""   # add your chain if applicable
}

resource "google_compute_backend_service" "webserver_backend" {
  name                  = "my-webserver-backend"
  protocol              = "HTTPS"
  load_balancing_scheme = "INTERNAL"
  health_checks         = [google_compute_health_check.webserver_check.self_link]
  backend_config {
    port          = 443   # where the web server listens for HTTPS
    instance_pool = google_compute_instance_group.webserver_pool.self_link
  }
}

resource "google_compute_health_check" "webserver_check" {
  name                  = "my-webserver-healthcheck"
  type                  = "HTTP"
  port                  = 443
  request_path          = "/"
  check_interval        = "60"
  timeout_after_seconds = "5"
}

resource "google_compute_instance_group" "webserver_pool" {
  name        = "my-webserver-pool"
  zone        = "${google_compute_region.region.zones[0]}"
  named_ports = [{ name = "https", port = 443 }]
  # ... instance template config
}

resource "google_compute_url_map" "webserver_map" {
  name            = "my-webserver-map"
  default_service = google_compute_backend_service.webserver_backend.self_link
  path_matcher {
    name            = "webserver-path-matcher"
    default_service = google_compute_backend_service.webserver_backend.self_link
    path_rule { paths = ["/*"] }
  }
}

resource "google_compute_forwarding_rule" "webserver_https_rule" {
  name            = "my-webserver-https-rule"
  port_range      = 443
  target          = google_compute_url_map.webserver_map.self_link
  region          = google_compute_region.region.name
  backend_service = google_compute_backend_service.webserver_backend.self_link
  ssl_certificate = google_compute_ssl_certificate.webserver_cert.self_link
  ssl_policy      = "TLS_V1_2"
}
```

```hcl
# minimal single-instance example
terraform {
  required_providers {
    google = { source = "hashicorp/google" }
  }
}

provider "google" {
  project = "qwiklabs-gcp-03-2ace8308b124"
  region  = "us-west1"
  zone    = "us-west1-c"
}

resource "google_compute_instance" "terraform" {
  name         = "terraform"
  machine_type = "e2-medium"
  tags         = ["web", "dev"]
  boot_disk {
    initialize_params { image = "debian-cloud/debian-11" }
  }
  network_interface {
    network = "default"
    access_config {}
  }
  allow_stopping_for_update = true
}
```

```hcl
# count vs for_each
resource "google_compute_instance" "dev_vm" {
  count = 3
  name  = "dev_vm${count.index + 1}"
  zone  = "us-central-1"
}

resource "google_compute_instance" "dev_vm" {
  for_each = toset(["us-central-1", "asia-east1-b", "europe-west4-a"])
  name     = "dev-${each.value}"
  zone     = each.value
}

# input validation
variable "mybucket_storageclass" {
  type        = string
  description = "set the storage class of the bucket"
  validation {
    condition     = contains(["STANDARD", "MULTI_REGIONAL", "REGIONAL"], var.mybucket_storageclass)
    error_message = "Allowed storage classes are STANDARD, MULTI_REGIONAL and REGIONAL."
  }
}
```

```hcl
# remote state in a GCS bucket: locking + IAM + encryption (vs local: no lock,
# no shared access, sensitive data exposed in the local state file)
provider "google" {
  project = "Project ID"
  region  = "Region"
}
resource "google_storage_bucket" "test-bucket-for-state" {
  name                        = "Project ID"
  location                    = "US"   # EU for Europe
  uniform_bucket_level_access = true
}
terraform {
  backend "gcs" {
    bucket = "Project ID"
    prefix = "terraform/state"
  }
}
```

> **Output value** arguments: `value`, `description`, `sensitive`.
