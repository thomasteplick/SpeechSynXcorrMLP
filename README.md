<h3>
Synthetic Speech Classification using a Multilayer Perceptron (MLP) Neural Network with Backpropagation and Spectrogram Cross Correlation
</h3>

<p>
This is a web application written in Go that make use of the html/template package to dynamically create the web page. Start the web server at bin\mlpspeech.exe and connect to it from your web browser at http://127.0.0.1:8080/speechMLPtrain. The program creates synthetic speech and generates spectrograms from them. Spectrograms are 3-dimensional plots of the time-frequency content of the audio. The spectral power at a particular frequency and time is shown as a grayscale color, with black having the greatest power and white having the least. Short-time Fourier transforms (STFT) are used in 32 ms time frames with no overlap. between FFTs. Time domain plots of the audio waveform can be displayed as well as the spectrogram. The user can generate new synthetic speech of 2.048 seconds (16,384 samples) by selecting the New Speech radio button. Upon selecting the <i>Submit</i> button, the user will hear the speech on their computer's audio device. To hear the synthetic speech requires the <b>fmedia</b> program to be in the PATH environmental variable. A WAV file is created from the synthetic speach and submitted to the fmedia program to be played.
</p>

<p>
The FFT size is 256. The sampling rate is 8,000 Hz which produces a Nyquist critical frequency of 4,000 Hz. The grayscale consists of five colors. As stated above, black RGB(0,0,0), has the greatest power in the Power Spectral Density (PSD) bin. There are 256 bins in the 256-pt FFT and each bin is 8,000/256 = 31.25 Hz wide.
</p>

<p>
The spectrogram's PSD maximum bin for each 32ms frame is used as input to the Multilayer Perceptron Neural Network. That is, the frequency bin with the maximum power of each frame is submitted serially to the input layer of the MLP. Backpropagation is used to train the weights in the network. The Train page allows the speech and frequency domain parameters to be chosen. Upon sumitting the form in the HTML, the synthetic speech patterns are converted to spectrograms and submitted to the MLP. Next the Test page will generate variation of the synthetic speech patterns. In the Display page, you can plot the time domain or the spectrogram of one of the synthetic speech patterns.
</p>

<p>
There are two phases of operation: the training phase and the testing phase. Epochs consising of a sequence of examples are used to train the Neural Network. Each example consists of a spectrogram (STFT) of synthetic speech and a desired class output. The MLP itself consists of an input layer of nodes, one or more hidden layers containing nodes, and an output layer of nodes. The nodes are fully connected by weighted links. The weights are trained by back propagating the output layer errors forward to the input layer. The chain rule of differential calculus is used to assign credit for the errors in the output to the weights in the hidden layers. The output layer outputs are subtracted from the desired to obtain the error. The user trains first and then tests. The MLP Neural Network uses Rectified Linear Unit (ReLU) as the activation function in the hidden layers and Softmax function (normalized exponential) in the output layer. Cross-entropy loss is used to compute the error in the ouput layer with one-hot vector as the target or desired output. This is a classification problem and only one of the ouputs is one, the rest are zero. Therefore the outputs are probabilities with values between 0 and 1. The maximum probability is declared the MLP's class for the corresponding synthetic speech input.
</p>

<p>
A total of 16 sentences to be classified are generated randomly; each sentence consists of 16 words.  Each word is 16,384 samples of synthetically generated speech described below.
Spectrograms of the synthetic speech words are created as references to be cross correlated against the test synthetic speech spectrograms. The references do not have any variation in frequency, amplitude, or frame duration. The test speech samples do have variation in these parameters. The user determines how much variation to apply. As the test synthetic speech spectrograms are generated, they are cross correlated against each reference. The maximum cross correlation is declared to be the pattern. The cross correlations are done with goroutines; each spectrogram reference has a goroutine with which it does the cross correlation. Machines with more logical processors will benefit from the greater concurrency. A result channel is used by the goroutines to send their cross correlation results back to the collector goroutine. The collector goroutine will then determine which reference has the greatest cross correlation. It will be declared correct if it matches the test spectrogram.  The cross-correlated words of each sentence (each sentence is 16 words) are input to the input layer of the Neural Network.  The Neural
Network then determines which class the input sentence belongs.
</p>

<p>
The synthetic speech words are generated with a sum of sinusoids (voiced) or gaussian noise (unvoiced) in 20-30 ms frames. If voiced, the fundamental frequency is randomly chosen from between 200 and 800 Hz. Each voiced speech has 1-5 subfrequencies with a smaller amplitude than the fundamental. The amplitudes are randomly chosen and can be varied. The duration of each frame can also be varied. The variation of these parameters will test the generalization capabilities of the Neural Network. The testing phase varies the parameters based upon the user input. The percentage of correct classification is presented in graphical and tabular forms upon completion of the testing.
</p>

<h4>Learning Curve, Cross Entropy Loss/Epoch</h4>
<img width="1201" height="919" alt="image" src="https://github.com/user-attachments/assets/6b7b7554-4861-47c5-ac8b-9e268e89418b" />
<h4>Test Results, Percent Correct/Sentence
<img width="1462" height="970" alt="image" src="https://github.com/user-attachments/assets/bf6d2cfd-a39d-4a0d-ae02-c82886a64ad2" />
<h4>Synthetic Speech of one Word, Display Time Domain</h4>
<img width="1460" height="954" alt="image" src="https://github.com/user-attachments/assets/2368be6e-7808-48f0-8a1e-d018f243206d" />
<h4>Synthetic Speech of one Word, Display Spectrogram</h4>
<img width="1461" height="953" alt="image" src="https://github.com/user-attachments/assets/d5f9ee91-c13c-4be0-8b87-3c1a2eae8952" />
