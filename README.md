echo "# My Dockerized Flask App" > README.md
echo "Build: \`docker build -t myapp .\`" >> README.md
echo "Run: \`docker run -p 5000:5000 myapp\`" >> README.md
git add README.md
git commit -m "Add README"
git push
