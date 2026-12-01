# ASM Portfolio

A static DevOps and AWS portfolio by Allu Satyanarayana Murthy.

**[Live portfolio](https://asmportfolio.site)** · **[View résumé](portfolio/assets/resume.pdf)**

## AWS Deployment

| Item | Configuration |
| --- | --- |
| AWS region | Asia Pacific (Sydney), `ap-southeast-2` |
| EC2 instance | `t3.micro`, 2 vCPUs, 1 GiB RAM |
| Operating system | Ubuntu |
| Storage | Amazon EBS. Volume type and size are listed under the instance’s **Storage** tab. |
| Public address | One auto-assigned public IPv4 address |
| Web server | Nginx |
| Web root | `/var/www/html/` |
| Domain | `asmportfolio.site` |
| Registrar | Hostinger |
| Registrant | Allu Satyanarayana Murthy |
| Domain registration | One year, through 30 November 2027 |
| DNS | Hostinger `A` record pointing to the EC2 public IPv4 address |
| HTTPS | Let’s Encrypt certificate managed by Certbot |
| Contact form | Google Apps Script sends the message and an automatic confirmation email |

## 1. Run Locally

In Windows PowerShell, with Git and Python 3 installed:

```powershell
git clone https://github.com/BANNUALLU/satyaportfolio.git
cd satyaportfolio
py -m http.server 8000 --directory portfolio
```

Open [http://localhost:8000](http://localhost:8000). Press `Ctrl+C` to stop the local server.

## 2. Commit and Push to GitHub

From the local repository root on the `main` branch:

```powershell
git status --short
git add -- portfolio/
git diff --cached --stat
git commit -m "Update portfolio"
git push origin main
```

For a README-only update, use `git add -- README.md` as the staging command.

## 3. Deploy on AWS EC2

Connect to the Ubuntu instance using EC2 Instance Connect or SSH. For the first deployment:

```bash
sudo apt update
sudo apt install -y nginx git
git clone --branch main https://github.com/BANNUALLU/satyaportfolio.git ~/satyaportfolio
sudo cp -a ~/satyaportfolio/portfolio/. /var/www/html/
sudo systemctl enable --now nginx
curl -I http://localhost/index.html
```

The EC2 security group allows inbound HTTP on port `80` and HTTPS on port `443`. In Hostinger DNS, the root `A` record (`@`) points to the instance’s public IPv4 address. An auto-assigned address can change after a stop and start, so check the DNS record if that happens.

## 4. Configure HTTPS

In the Nginx site configuration, set the domain in the existing `server` block:

```nginx
server_name asmportfolio.site;
```

After DNS points to EC2, install Certbot and request the certificate:

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d asmportfolio.site --redirect
```

Verify the redirect, HTTPS response, and renewal:

```bash
curl -I http://asmportfolio.site/
curl -I https://asmportfolio.site/
sudo certbot renew --dry-run
```

## 5. Update the Live Site

After pushing changes to GitHub, run on EC2:

```bash
git -C ~/satyaportfolio pull --ff-only origin main &&
  sudo cp -a ~/satyaportfolio/portfolio/. /var/www/html/
```

A Git push updates GitHub. The commands above publish the static files to Nginx.

## AWS Credits and Running Cost

I used **$150 in AWS Free Tier credits** to launch this portfolio. The table shows estimated charges before credits, based on 730 hours of continuous operation.

| Component | Estimated cost |
| --- | --- |
| Sydney `t3.micro` compute | $0.0132/hour, about $9.64/month |
| Public IPv4 | $0.005/hour, about $3.65/month |
| Compute and IPv4 subtotal | About $13.29/month |
| EBS storage | Additional, based on volume type and provisioned size |
| Domain registration | Billed separately by Hostinger. The exact INR amount is on the invoice. |
| TLS certificate | Free through Let’s Encrypt |

At those rates, **$150 would cover about 343 days of compute and public IPv4 alone**. Storage and other AWS usage reduce that estimate.

The **AWS Free plan** ends six months after account creation or when credits run out, whichever comes first. The 343-day figure is a cost calculation. Check **AWS Console Home** for your plan’s days remaining and **Billing → Credits** for the actual balance and expiry.
