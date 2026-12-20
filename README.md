# Muhammad Mubashir — Portfolio

A responsive personal portfolio for the Operating Systems course project.

## Personal information
- Name: Muhammad Mubashir
- Degree: BS Computer Science, 5th Semester
- University: Muhammad Ali Jinnah University (MAJU), Karachi
- Student ID: FA24 BSCS 0351
- Section: BM
- Location: Nazimabad No. 4, Karachi, Pakistan
- Email: desaimubashir@gmail.com
- LinkedIn: https://www.linkedin.com/in/muhammad-mubashir-ab0273457/
- Skills: HTML, CSS, Java, C++ (self-assessed level: Intermediate)

## Run locally with Docker
```bash
sudo docker --version
sudo systemctl status docker
sudo docker build -t mubashir-portfolio .
sudo docker run -d --name mubashir-portfolio-container -p 8080:80 mubashir-portfolio
```
Open http://localhost:8080. Check with `sudo docker images` and `sudo docker ps`.

Stop/remove:
```bash
sudo docker stop mubashir-portfolio-container
sudo docker rm mubashir-portfolio-container
```

## Push to GitHub using Ubuntu terminal
Create an empty GitHub repository, then run from this folder:
```bash
git init
git add .
git commit -m "Add Muhammad Mubashir portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```
Replace the sample remote URL with your own repository URL.

## GitHub Pages
In your GitHub repository, go to Settings > Pages > Deploy from a branch, select `main` and `/(root)`, then Save. GitHub Pages publishes the static website; Docker is a separate local container deployment.

## Before submission
Capture genuine screenshots of Docker version/service, image build, running container, local website, terminal Git push, GitHub repository, and live Pages website. Add your repository and live website URLs to your report.

## Career goal and interests
The portfolio describes the goal of becoming a professional web developer, gaining practical experience through available opportunities, and continuing to learn. Interests include design, exploring new tools and technologies, and personal growth.
