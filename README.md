# Lab 5 - Orchard CMS with AWS RDS (MySQL)
## Architecture
User → EC2 (Orchard CMS) → RDS (MySQL)

## EC2 Setup
1. Launched Ubuntu EC2 instance (t2.micro)
2. Installed dependencies:
   - .NET SDK
   - Nginx
3. Created Orchard CMS app:
   dotnet new occms -n OrchardApp
4. Published app:
   dotnet publish -c Release -o /var/www/orchard
5. Configured systemd service for Orchard
6. Configured Nginx reverse proxy (port 80 → 5000)


## RDS Setup
1. Created Amazon RDS MySQL instance (Free Tier)
2. DB Name: orcharddb
3. Username: admin
4. Port: 3306
5. Public access: Enabled
6. Security Group:
   - Allowed MySQL (3306) from EC2 security group only


## Connecting Orchard to RDS
Connection string used:
Server=<lab5-db.cto2osagobvb.eu-north-1.rds.amazonaws.com>;
Port=3306;
Database=orcharddb;
Uid=admin;
Pwd=<password>;
Configured during Orchard setup screen.

## CRUD Operations
- Create: Created new Page content
- Read: Viewed content items
- Update: Edited page title/content
- Delete: Deleted page
All operations stored in RDS database.

## Security
- RDS inbound rules allow only EC2 Security Group
- No public database access (0.0.0.0/0 not used)

## Result

Successfully deployed Orchard CMS on EC2 and connected to AWS RDS MySQL with full CRUD functionality.








