cd desktop
mkdir Paquio_IT120_Act1
cd Paquio_IT120_Act1

touch Profile.txt Education.txt Background.txt Readme.txt Test.py

nano Profile.txt
nano Education.txt
nano Background.txt
nano Test.py

git init
git add .
git config user.name "Micko"
git config user.email "mickmickengalan123@gmail.com"
git commit -m "Initial commit with base files"

git checkout -b Paquio_B1
nano Profile.txt
nano Readme.txt
git add .
git commit -m "Updated Profile.txt and Readme.txt in Branch 1"

git checkout master
git checkout -b Paquio_B2
nano Education.txt
nano Readme.txt
git add .
git commit -m "Updated Education.txt and Readme.txt"
