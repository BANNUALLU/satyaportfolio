# ASM Portfolio

A static DevOps and AWS portfolio by Allu Satyanarayana Murthy.

**[Live portfolio](https://asmportfolio.site)** · **[View résumé](portfolio/assets/resume.pdf)**

[![ASM Portfolio homepage showing the navigation, introduction, and portrait]
<img width="1920" height="1141" alt="image" src="https://github.com/user-attachments/assets/9bfe3e8f-8923-49ed-897e-836d1c7e46e6" />


## AWS Deployment

| Item | Configuration |
| --- | --- |
| AWS region | Asia Pacific (Sydney), `ap-southeast-2` |
| EC2 instance | `t3.micro`, 2 vCPUs and 1 GiB RAM |
| Storage | Amazon EBS. See the instance’s Storage tab for the volume type and size. |
| Web server | Nginx on Ubuntu, serving `/var/www/html/` |
| Domain | `asmportfolio.site`, registered with Hostinger through 30 November 2027 |
| Registrant | Allu Satyanarayana Murthy |
| DNS | Hostinger root `A` record points to the EC2 public IPv4 address |
| HTTPS | Let’s Encrypt certificate managed by Certbot |
| Contact form | Google Apps Script sends a notification and an automatic acknowledgment |

## Run Locally

In PowerShell, with Git and Python 3 installed:

```powershell
git clone https://github.com/BANNUALLU/satyaportfolio.git
cd satyaportfolio
py -m http.server 8000 --directory portfolio
```

Open [http://localhost:8000](http://localhost:8000). Press `Ctrl+C` to stop the server.

## Commit and Push

From the local repository root:

```powershell
git status --short
git add -- portfolio/
git diff --cached --stat
git commit -m "Update portfolio"
git push origin main
```

For a documentation-only update, stage `README.md` and `docs/portfolio-preview.png` instead.

## Deploy on EC2

For the first deployment, connect to the Ubuntu instance and run:

```bash
sudo apt update
sudo apt install -y nginx git
git clone --branch main https://github.com/BANNUALLU/satyaportfolio.git ~/satyaportfolio
sudo cp -a ~/satyaportfolio/portfolio/. /var/www/html/
sudo systemctl enable --now nginx
curl -I http://localhost/index.html
```

Allow inbound HTTP on port 80 and HTTPS on port 443. Point the Hostinger root `A` record to the EC2 public IPv4 address. An auto-assigned IPv4 address can change after a stop and start.

### Configure HTTPS

In the existing Nginx server block, set `server_name asmportfolio.site;`. Once DNS resolves to EC2:

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d asmportfolio.site --redirect
sudo certbot renew --dry-run
curl -I https://asmportfolio.site/
```

### Update the Live Site

After pushing to GitHub, run on EC2:

```bash
git -C ~/satyaportfolio pull --ff-only origin main &&
  sudo cp -a ~/satyaportfolio/portfolio/. /var/www/html/
```

## AWS Credits and Running Cost

I used **$150 in AWS Free Tier credits** to launch this portfolio. Estimates below assume 730 hours of operation, before credits.

| Component | Estimated cost |
| --- | --- |
| Sydney `t3.micro` compute | $0.0132/hour, about $9.64/month |
| Public IPv4 | $0.005/hour, about $3.65/month |
| Compute and IPv4 subtotal | About $13.29/month |
| EBS storage | Additional, based on volume type and size |
| Domain registration | Billed separately by Hostinger. See the invoice for the INR total. |
| TLS certificate | Free through Let’s Encrypt |

At these rates, $150 could cover about 343 days of compute and IPv4 alone. EBS and other charges reduce this estimate. On the AWS Free plan, the actual limit is six months from account creation or until the credits run out, whichever comes first. Check AWS Console Home for plan days remaining and **Billing → Credits** for the balance and expiry.
