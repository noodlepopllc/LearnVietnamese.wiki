One of the most important tasks when using AI for locally is evaluating existing models. The things need to look at is performance, accuracy and memory use. I picked 5 models for translation and created a notebook for evaluating them. To evaluate I took first 5 paragraphs from Alice in Wonderland, translated it to Vietnamese using the models and then took those translations and had every model translate them back to English. Then I compared the resulting English translation with the original. 

### Getting started
Make sure python, cuda, git and drivers are installed first

https://github.com/noodlepopllc/LearnVietnamese/blob/main/docs/GettingStarted.md

Open a command prompt and in the command prompt paste the following. 

git clone https://github.com/noodlepopllc/LearnVietnamese.git
cd LearnVietnamese\Notebooks

py -m venv .venv --prompt Notebooks
.venv\Scripts\activate python -m pip install pip --upgrade
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements.txt

### Then start jupyter lab
jupyter lab

Click on EvaluateTranslators.ipynb as in image below 
<img width="1280" height="700" alt="image" src="https://github.com/user-attachments/assets/6a799b35-b02a-4558-bfcf-7ab86c3b250d" />

Click on the double arrows at the top to restart kernel and rerun all cells, this will take a few minutes to download all the models and run all the cells

The data folder will then have a json file with all the results and an html file summarizing them.

https://htmlpreview.github.io/?https://github.com/noodlepopllc/LearnVietnamese/blob/main/Notebooks/data/index.html



