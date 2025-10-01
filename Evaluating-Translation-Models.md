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

## Observations
- - -

NlpHUST/t5-en-vi-small - not surprising is the worst, this is a small model based on an older text2text processing model, though this is the only model that was able to translate daisy-chain

VietAI/envit5-translation - was really good and it only requires a single model for vietnamese and english translations, it did get have some issues with Orange Marmalade instead translating Marmalade Outside when original English was "Orange Marmalade" outside referring to the label of the vial. It does appear to have translated it correctly to Vietnamese since the other model was able to translate it back into English correctly.

vinai/vinai-translate-en2vi-v2 - This model did pretty well though also not perfect, it refers to daisy's as chamomile, the two flowers are from the same family and are easy to confuse, plus there is the minor issue with how daisy-chain is translated to a link which is accurate though not precise

Since I am going to use this for a document about learning Vietnamese, I believe I will use both of the best models, show both potential translations and how they are conjugated from the original English I feel this would be an excellent learning exercise





