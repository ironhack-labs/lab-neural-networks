![Ironhack logo](https://i.imgur.com/1QgrNNw.png)

# Challenge 2: Tensorflow Hyperparameter Tuning

## Getting Started

From the lesson and Challenge 1 you should have noticed that understanding the concepts in neural network analysis such as *learning rate*, *epoch*, *optimizer*, *loss function* and so on is essential for you to optimize the neural network models you build. In this challenge you will study several learning pieces that discuss the hyperparameters in Tensorflow. 

**[Neural Networks: Structure](https://developers.google.com/machine-learning/crash-course/introduction-to-neural-networks/anatomy)**

**[Understanding Deep Learning with TensorFlow Playground](https://medium.com/@andrewt3000/understanding-tensorflow-playground-c20cdb7a250b)**

After that, complete [this exercise](https://developers.google.com/machine-learning/crash-course/introduction-to-neural-networks/playground-exercises) on tuning the Tensorflow hyperpamameters in the [Tensorflow Playground](https://playground.tensorflow.org/).

Finally, using what you have learned, try tuning the hyperparameters for the spiral dataset in order to reach training and test loss <0.05 as shown in the following:

![spiral output](challenge-2.png)

After you're done, submit a screenshot of your Playground including the following information:

* Epoch
* Learning rate
* Activation function
* Features included
* Hidden layers and neurons
* Test and training loss

**Do not google for the end solution!**

## Ergebnis des Spiral-Experiments

| Einstellung | Wert |
| --- | --- |
| Epoche | 323 |
| Lernrate | 0.03 |
| Aktivierung | Tanh |
| Features | X₁, X₂, X₁², X₂², sin(X₁), sin(X₂) |
| Versteckte Schichten | 4 Schichten mit je 8 Neuronen |
| Training / Test | 70 % / 30 % |
| Batchgröße | 10 |
| Rauschen / Regularisierung | 0 / keine |
| Training Loss | **0.006** |
| Test Loss | **0.016** |

Beide Loss-Werte liegen unter 0.05. Die quadratischen Features geben dem Netz Informationen über den Abstand vom Mittelpunkt. Die Sinus-Features liefern zusätzliche nichtlineare Eingangssignale. Der Lauf prüft die Kombination dieser Features mit der gewählten Architektur.

[Playground mit den Einstellungen öffnen](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=spiral&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=8,8,8,8&seed=0.87716&showTestData=true&discretize=false&percTrainData=70&x=true&y=true&xTimesY=false&xSquared=true&ySquared=true&cosX=false&sinX=true&cosY=false&sinY=true&collectStats=false&problem=classification&initZero=false&hideText=false). Der Link lädt die Konfiguration. Der Screenshot unten zeigt den pausierten Trainingslauf.

![TensorFlow Playground bei Epoche 323 mit Training Loss 0.006 und Test Loss 0.016](challenge-2-result.jpg)
