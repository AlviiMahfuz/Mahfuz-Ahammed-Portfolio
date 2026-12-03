# Mahfuz Ahammed Portfolio
Static site (no build step). Open `index.html` or deploy as-is.

## Push to GitHub
```
git init && git add . && git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/AlviiMahfuz/Mahfuz-Ahammed-Portfolio.git
git push -u origin main
```
## Deploy: vercel.com → Add New → Project → import repo → Framework "Other" → Deploy.
## Add a project: edit the `projects` array in `index.html`:
`{title:"Name",desc:"About",stack:["React","Tailwind"],live:"https://...",github:"https://..."}`
