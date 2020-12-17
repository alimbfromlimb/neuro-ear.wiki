**UPD: A Russian version of the website is now available! Just click the "RUS" button to read it in Russian.**

**UPD: Стала доступной русскоязычная версия сайта! Нажмите на кнопку "RUS" для перехода к ней.**

### What is the website https://bukharaev-alim.uk.r.appspot.com for?

I (Alim Bukharaev) wanted to be able to show my Machine Learning projects to my friends, family and potential employers. Most importantly, it was crucial for me that these people were able to try the models out themselves. For that reason, an interactive website was written using the Google Cloud platform. At the moment, only one project is ready for use (Neuro-Ear per se, a model capable of musical instruments detection). All the front-end of the web-site was based on the Me & Family free Bootstrap Family Website Template https://bootstrapmade.com/family-multipurpose-html-bootstrap-template-free/ . They do beautiful free web templates, so I highly recommend checking them out.

## Neuro-Ear

### What can I do with it?

As for the only model uploaded at the moment, it is capable of performing musical instrument classification on .wav files. It is highly recommended that the audio is from 4 to 30 seconds long (for better performance and to avoid any crashes). To see what instruments are likely to be played on the audio file of your choice, go to https://bukharaev-alim.uk.r.appspot.com/classify , scroll down and click on the "Select audio" button, select the audio and click "Upload".

![](https://github.com/alimbfromlimb/neuro-ear/blob/master/select_wiki.png)

Please, note that disregarding of your audio length, you'll only see a window corresponding to the first 25 seconds (if a file is shorter, say 20 seconds, the rest 5 secs will be left blank on a diagram).
After upload, you'll be redirected to a page with results, where you will see a probability map, which looks something like that:


![](https://github.com/alimbfromlimb/neuro-ear/blob/master/example_prob_map.png)

Each rectangle represents probability of an accordion, a guitar, a piano and a violin to sound during the first 25 seconds of the track. The whiter is the rectangle, the bigger is the corresponding probability. Here you can see a probability map the model drew for a 20-second audio of a highly overdriven guitar. Electric guitar has specific overtones which make its sound distinguishable from the acoustic guitar and similar in a way to the violin.  

### I'd like to create my own website to demonstrate the results of my ML-projects. How can I do it?

All you have to do is:
1. Register on Google Cloud platform
2. Install docker on your local machine
3. Download this repo:

```bash
git clone https://github.com/alimbfromlimb/neuro-ear.git
```

Edit it according to your needs (write backend for your models and write appropriate description)

4. Then test it locally using docker.

```bash
docker build -t neuro-ear neuro-ear/
docker run -p 8080:8080 neuro-ear
```

5. If everything works as it should, upload it to the Google Cloud:

```bash
git clone https://github.com/alimbfromlimb/neuro-ear.git
cd neuro-ear
gcloud app deploy
```

Enjoy!


