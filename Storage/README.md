# Storage

Shared storage for the homelab: NFS for POSIX mounts, and three self-hosted S3-compatible object stores.

- [NFS.md](NFS.md): NFS server for POSIX mounts
- [MinIO.md](MinIO.md): S3 API match with a full admin UI
- [Garage.md](Garage.md): lightweight, masterless S3
- [SeaweedFS.md](SeaweedFS.md): fast for millions of small files

## Object storage compared

### [MinIO](MinIO.md)
Advantages: 
* Perfect 1:1 AWS S3 API match; 
* gorgeous, powerful admin UI; 
* enterprise-grade security features.

Disadvantages: 
* Heavy on CPU/RAM; 
* strict AGPLv3 license; 
* rigid, complex drive scaling; 
* chokes on millions of tiny files.

### [SeaweedFS](SeaweedFS.md)
Advantages: 
* Blazing fast for millions of small files; 
* highly permissive Apache 2.0 license; 
* flexible, on-the-fly drive scaling.

Disadvantages: 
*  Complex architecture (requires managing separate Masters, Volume servers, and Filers); 
*  messy documentation.

### [Garage](Garage.md)
Advantages: 
* Ultra-lightweight (runs on 20MB RAM); 
* masterless architecture with zero central coordination; 
* built for syncing across cheap, geographically distributed nodes.

Disadvantages: 
* Bare-bones S3 feature set; 
* command-line only (no official UI); 
* not designed for large enterprise or petabyte-scale data centers.

<br>
