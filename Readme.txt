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
git commit -m "Updated Profile.txt and Readme.txt in Branch1"

git checkout master
git checkout -b Paquio_B2
nano Education.txt
nano Readme.txt
git add .
git commit -m "Updated Education.txt and Readme.txt in Branch2"

git checkout master
git checkout -b Paquio_B3
nano Background.txt
rm Test.py
nano Readme.txt
git add .
git commit -m "Updated Background.txt, Readme.txt, and removed Test.py in Branch3"

git checkout master
git checkout -b Paquio_B4
rm Test.py
nano Readme.txt
git add .
git commit -m "All commands added and Test.py remove in Branch4"

git remote add origin https://github.com/MICKOOOO1/IT120_Project.git
git push -u origin master
git push -u origin Paquio_B1
git push -u origin Paquio_B2
git push -u origin Paquio_B3
git push -u origin Paquio_B4
