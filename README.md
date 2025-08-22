ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"


git remote set-url origin git@github.com:ashutoshbins/Backendtask.git

git remote -v
