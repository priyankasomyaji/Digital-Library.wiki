
<!DOCTYPE html>
<!-- saved from url=(0065)file:///C:/Users/HP/OneDrive/Documents/my%20project/digilib.html# -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8"><title>W3.CSS Template</title>

<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="./digilib_files/w3.css">
<link rel="stylesheet" href="file:///C:/Users/HP/OneDrive/Documents/my%20project/website_files/css">
<style>
body,h1,h2,h3,h4,h5 {font-family: "Poppins", sans-serif}
body {font-size:16px;}
.w3-half img{margin-bottom:-6px;margin-top:16px;opacity:0.8;cursor:pointer}
.w3-half img:hover{opacity:1}
.center {
  margin: auto;
  width: 50%;
  border: 3px solid green;
  padding: 10px;
}
shadow {
  color: white;
  text-shadow: 1px 1px 2px black, 0 0 25px blue, 0 0 5px darkblue;
}
s {
  color: white;
  text-shadow: 1px 1px 2px black, 0 0 25px rgb(233, 15, 15), 0 0 5px darkblue;
}
h5 {
  font-size: 10px;
}
.button {
  border-radius: 4px;
  background-color: #f7c12ece;
  border: none;
  color: #e7feff;
  text-align: center;
  font-size: 16px;
  padding: 20px;
  width: 200px;
  transition: all 0.5s;
  cursor: pointer;
  margin: 5px;
}

.button span {
  cursor: pointer;
  display: inline-block;
  position: relative;
  transition: 0.5s;
}

.button span:after {
  content: '\00bb';
  position: absolute;
  opacity: 0;
  top: 0;
  right: -20px;
  transition: 0.5s;
}

.button:hover span {
  padding-right: 25px;
}

.button:hover span:after {
  opacity: 1;
  right: 0;
}
h6 {
  text-shadow: 2px 2px 5px rgb(60, 26, 184);
  font-size: 40px;
}
h4 {
  text-shadow: 2px 2px 5px rgb(46, 197, 84);
}

</style>
</head><body>

<!-- Sidebar/menu -->
<nav class="w3-sidebar w3-deep-orange w3-collapse w3-top w3-large w3-padding" style="z-index:3;width:300px;font-weight:bold;" id="mySidebar"><br>
  <a href="javascript:void(0)" onclick="w3_close()" class="w3-button w3-hide-large w3-display-topleft" style="width:100%;font-size:22px">Close Menu</a>
  <div class="w3-container">
    <img src="./digilib_files/lab.png" style="width:100%" onclick="onClick(this)" alt="some text">
  <shadow><h2 class="w3-padding-64"><b>ANALOG ELECTRONIC 
      ULTRA<br> CONCURRENT<br> REMOTE LAB
      </b></h2></shadow>
  </div>
  <div class="w3-bar-block">
    <shadow><a href="#Home" onclick="w3_close()" class="w3-bar-item w3-button w3-hover-white">Home</a> 
    <a href="#Images" onclick="w3_close()" class="w3-bar-item w3-button w3-hover-white">Images</a> 
    <a href="#Objective" onclick="w3_close()" class="w3-bar-item w3-button w3-hover-white">Objective</a> 
    <a href="#Experiment" onclick="w3_close()" class="w3-bar-item w3-button w3-hover-white">Experiment</a> 
    <a href="#Video" onclick="w3_close()" class="w3-bar-item w3-button w3-hover-white">Video</a> 
    <a href="#DeveloperDetails" onclick="w3_close()" class="w3-bar-item w3-button w3-hover-white">DeveloperDetails</a></shadow>
  </div>
</nav>

<!-- Top menu on small screens -->
<header class="w3-container w3-top w3-hide-large w3-red w3-xlarge w3-padding">
  <a href="javascript:void(0)" class="w3-button w3-red w3-margin-right" onclick="w3_open()">☰</a>
  <span></span>
</header>

<!-- Overlay effect when opening sidebar on small screens -->
<div class="w3-overlay w3-hide-large" onclick="w3_close()" style="cursor:pointer" title="close side menu" id="myOverlay"></div>

<!-- !PAGE CONTENT! -->
<div class="w3-main" style="margin-left:340px;margin-right:40px">
  <!-- Header -->
  <div class="w3-container" style="margin-top:80px" id="Images">
    <center><img src="./digilib_files/logo.png" style="width:15%" onclick="onClick(this)" alt="some text">
    <h6 style="text-shadow"><b>Siddaganga Institute Of Technology, Tumakuru</b></h6>
    <h4 class="w3-text-black"><b>Department of Electronics and Telecommunication Engineering</b></h4>
    <hr style="width:100px;border:5px solid red" class="w3-round">
    </center>
  </div>
  
  

<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
* {box-sizing: border-box;}
body {font-family: Verdana, sans-serif;}
.mySlides {display: none;}
img {vertical-align: middle;}

/* Slideshow container */
.slideshow-container {
  max-width: 500px;
  position: relative;
  margin: auto;
}
.center {
  display: block;
  margin-left: auto;
  margin-right: auto;
  width: 50%;
}

/* Caption text */
.text {
  color: #f2f2f2;
  font-size: 15px;
  padding: 8px 12px;
  position: absolute;
  bottom: 8px;
  width: 100%;
  text-align: center;
}

/* Number text (1/6 etc) */
.numbertext {
  color: #f2f2f2;
  font-size: 12px;
  padding: 8px 12px;
  position: absolute;
  top: 0;
}

/* The dots/bullets/indicators */
.dot {
  height: 15px;
  width: 15px;
  margin: 0 2px;
  background-color: #bbb;
  border-radius: 50%;
  display: inline-block;
  transition: background-color 0.6s ease;
}

.active {
  background-color: #717171;
}

/* Fading animation */
.fade {
  -webkit-animation-name: fade;
  -webkit-animation-duration: 1.5s;
  animation-name: fade;
  animation-duration: 1.5s;
}

@-webkit-keyframes fade {
  from {opacity: .4} 
  to {opacity: 1}
}

@keyframes fade {
  from {opacity: .4} 
  to {opacity: 1}
}

/* On smaller screens, decrease text size */
@media only screen and (max-width: 500px) {
  .text {font-size: 10px}
}
</style>
<!-- Images -->
<div class="w3-container" id="Images" style="margin-top:75px">
  <h1 class="w3-xxxlarge w3-text-red"><b>Images</b></h1>
  <hr style="width:100px;border:5px solid red" class="w3-round">
  <br></div></br>

<div class="slideshow-container">

<div class="mySlides fade" style="display: none;">
  <div class="numbertext">1 / 6</div>
  <img src="./digilib_files/remotelab.png" style="width:100%">
  <div class="text"></div>
</div>

<div class="mySlides fade" style="display: block;">
  <div class="numbertext">2 / 6</div>
  <img src="./digilib_files/phase1.png" style="width:100%">
  <div class="text">Phase 1</div>
</div>

<div class="mySlides fade" style="display: none;">
  <div class="numbertext">3 / 6</div>
  <img src="./digilib_files/phase2.jpg" style="width:100%">
  <div class="text">Phase 2</div>
</div>
  
<div class="mySlides fade" style="display: none;">
  <div class="numbertext">4 / 6</div>
  <img src="./digilib_files/phase3.jpg" style="width:100%">
  <div class="text">Phase 3</div>
</div>

<div class="mySlides fade" style="display: none;">
  <div class="numbertext">5 / 6</div>
  <img src="./digilib_files/phase4.jpg" style="width:100%">
  <div class="text">Phase 4</div>
</div>
<div style="text-align:center">
  <span class="dot"></span> 
  <span class="dot active"></span>
  <span class="dot"></span>
  <span class="dot"></span>
  <span class="dot"></span> 
</div>
</div>


 <!-- Home -->
 <div class="w3-container" id="Home" style="margin-top:75px">
  <h1 class="w3-xxxlarge w3-text-red"><b>Home</b></h1>
  <hr style="width:100px;border:5px solid red" class="w3-round">
  <h2>What is Remote Laboratory System?</h2>
  <p>• Remote Laboratory is a way to provide opportunity to conduct experiments in real time at there own pace, from anywhere and anytime </p>
  <p>• The remote laboratories are used for experiential learning and will help to understand concepts by "Learn by doing"</p>
  <h2>Remote Laboratory System at ETE</h2>
  <h4>• Remote Laboratory System for Analog Electronics</h4>
  <p>• More than 40 experiments,250 +variations</p>
  <h4>• Feature of Remote Laboratory System</h4>
  <p>• Guaranteed output more time circuit analysis</p>
  <p>• Easy procedure</p>
  <p>• Option to modify the signal parameter at users wish!!</p>
  <p>• Sufficient pre-defined component variations</p>
  <p>• Time and frequency response</p>
  <p>• Measurement and doccumentation is easy</p>
  <br></br>
  <h2>Details of Remote Lab</h2>

  <img src="C:\Users\HP\OneDrive\Documents\my project\details1.jpg" alt=" " width="600" height="300"><br><p></p>
</br>
  <img src="C:\Users\HP\OneDrive\Documents\my project\details2.jpg" alt=" " width="600" height="300"><br><p></p>
</br>
  <img src="C:\Users\HP\OneDrive\Documents\my project\details3.jpg" alt=" " width="600" height="300"><br><p></p>
</br>

</div>


<script>
var slideIndex = 0;
showSlides();

function showSlides() {
  var i;
  var slides = document.getElementsByClassName("mySlides");
  var dots = document.getElementsByClassName("dot");
  for (i = 0; i < slides.length; i++) {
    slides[i].style.display = "none";  
  }
  slideIndex++;
  if (slideIndex > slides.length) {slideIndex = 1}    
  for (i = 0; i < dots.length; i++) {
    dots[i].className = dots[i].className.replace(" active", "");
  }
  slides[slideIndex-1].style.display = "block";  
  dots[slideIndex-1].className += " active";
  setTimeout(showSlides, 5000); // Change Image every 2 seconds
}
</script>


 
  <!-- Modal for full size Images on click-->
  <div id="modal01" class="w3-modal w3-black" style="padding-top:0" onclick="this.style.display=&#39;none&#39;">
    <span class="w3-button w3-black w3-xxlarge w3-display-topright">×</span>
    <div class="w3-modal-content w3-animate-zoom w3-center w3-transparent w3-padding-64">
      <img id="img01" class="w3-image">
    </div>
  </div>
  
  

  <!-- Objective -->
  <div class="w3-container" id="Objective" style="margin-top:75px">
    <h1 class="w3-xxxlarge w3-text-red"><b>Objective</b></h1>
    <hr style="width:100px;border:5px solid red" class="w3-round">
    <h3>TO provide necessary support to conduct the
    experiments smoothly</h3>
    <p>• It includes</p>
    <p>• Access information of the remote lab system</p>
    <p>• Introductory videos of each experiment</p>
    <p>• Analysis Videos</p>
    <p>• Theoretical background</p>
    <p>• Conduction procedure</p>
    <p>• Sample report format</p>
    <p>• Limitations</p>
    <p>• Applications</p>
  </div>
  
  <!-- Experiment -->
  <div class="w3-container" id="Experiment" style="margin-top:75px">
    <h1 class="w3-xxxlarge w3-text-red"><b>List of Experiments</b></h1>
    <hr style="width:100px;border:5px solid red" class="w3-round">
  </div>

  <!-- The Team -->
  <div>
    <h6 style="text-align:center" class="w3-text-black"><b>Schmitt Trigger Circuit</b></h6>
  <h2>Merits </h2>
    <p>• The main purpose of a Schmitt trigger is to eliminate noise and interference on data lines and provide a nice clean digita output with fast edge transitions.</p>
    <p>• They are also used in closed loop negative feedback configurations to implement relaxation oscillator.</p>
    <p>• They are used in function generators and switching power supplies.</p>
    <p>• They serve a purpose in any kind of high-speed data communication system with some form of digital signal processing.</p>
    <p>• The main benefit that a schmitt trigger provides over filers is that it doesn't slow down the data rate, and actually speeds it up in some cases via conversion of slow waveforms into fast waveforms. </p>
  
  <h2>Demerits </h2>
    <p>• For a very slow varying input, the output swing can be rather slow.</p>
    <p>• If the input is noisy, the output may make several transitions as the input passes through yhe trigger point.</p>
    
  <h2>Applications of Schmitt Trigger </h2>
    <p>• They are typically used in open loop configurations for noise immunity and closed configurations to implement function generators.</p>
    <p>• It is effectively a one bit analog-digital converter.When the signal reaches a given level it switchesfrom its low to high state.</p>
    <p>• It is able to provide level detection.When undertaking this application, it is necessary that the hysteresis voltage is taken in to account so that the circuit switches on the required voltage.</p>
    <p>• It increases the noise immunity in a circuit with only a single input thrshold.</p>
   
<br> <br>
<h6 style="text-align:center" class="w3-text-black"><b>Inverting Schmitt Trigger</b></h6>
  <button class="button"><span><a href="file:///C:/Users/HP/OneDrive/Documents/my%20project/InvertingSchmittTrigger-converted.pdf" target="_blank">Theoretical background</a></span></button>
  <br>
  <button class="button"><span><a href="file:///C:/Users/HP/OneDrive/Documents/my%20project/Invertingschmitttrigger_manual-converted.pdf" target="_blank">Manual</a></span></button>
  <br>

  <br>
  <h6 style="text-align:center" class="w3-text-black"><b>Non-Inverting Schmitt Trigger</b></h6>
  
  <button class="button"><span><a href="file:///C:/Users/HP/Downloads/Non-InvertingSchmittTrigger-converted.pdf" target="_blank">Theoretical equation</a></span></button>
  <br>
  <button class="button"><span><a href="file:///C:/Users/HP/Downloads/Non-InvertingSchmittTrigger_manual-converted.pdf" target="_blank">Manual</a></span></button>
  <br>
  <br>
  <h6 style="text-align:center" class="w3-text-black"><b>Monostable Multivibrator</b></h6>
  <h2>Merits  </h2>
    <p>• Monostable multivibrators generate output signals at timed intervals in the form of square waves.</p>
    <p>• They are half the size of astable Multivibartors therefore, they can be used in more diverse situations.</p>
    <p>• Monostable multivibrators can be connected to one another to provide additional functionality.</p>
    <p>• They are relatively simple in design and are inexpensive when compared with other types of oscillators.</p>
    <p>• Monostable multivibrator is used to generate a clean pulse of the correct height and duration for a digital system.</p>
    <p>•They are used to turn circuits or external components on or off for a specific length of time.</p>
    <p>• They can be cascaded to create a variety of sequential timing pulses.These pulses can allow you to time and sequence a number of related operations.</p>

  <h2>Demerits  </h2>
    <p>•One main diasadvantage of Monostable Multivibartors is that the time between the application of the next trigger pulse T has to be greater than the RC time constant of the circuit</p>
    

  <h2>Applications  </h2>
    <p>• The Monostable multivibrator is used as delay and timing circuits</p>
    <p>• It is also used for temporary memories</p>
    <p>• It is often used to trigger another pulse generator.</p>
    <p>• It is used to regenerate old and worn out pulses</p>
   
  <button class="button"><span><a href="file:///C:/Users/HP/Downloads/Monostablemultivibrator-converted.pdf" target="_blank">Theoretical equation</a></span></button>
  <br>
  <button class="button"><span><a href="file:///C:/Users/HP/Downloads/Monostablemv_manual-converted.pdf" target="_blank">Manual</a></span></button>
  <br>
  <h6 style="text-align:center" class="w3-text-black"><b>Low Pass Filter</b></h6>
  <h2>Merits </h2>
    <p>• They are used in an audio processing system that filters unwanted noise.</p>
    <p>• They are used in various applications such as a broadcast receiver to select desired channel frequency.</p>
    <p>• When the use of a Butterworth filter has the magnitude response is zero at the geometric center of the passband. It has a simple transfer function where the coefficients of the polynomials are easy to calculate.</p>
    <p>• Low-pass filters can easily remove aliasing effects from a circuit, which makes the cicruit working smoothly.</p>
    <p>• They are cost-effective so that it can be used easily.</p>
    <p>• They have low output impedance thus, it prevents the filters cut-off frequency from being affected because of the load</p>
    <p>• Duty cycle to voltage cnversion as in PWM demodulation and in phase detection in PLL's use LPF./p>
    <p>• This configuration provides good stability to the filter.</p>
  
  <h2>Demerits </h2>
    <p>• Its main disadvantage is that it has no voltage gain above one.However, although the voltage gain is unity the power gain is very high as its output impedance is much lower than its input impedance.</p>
    <p>• If the component value is not selected correctly then we end up filtering the frequency which we actually need.</p>
    <p>• When using a filter if we don't select correct components then we get unwanted ripples in the passband or the stopband or unwanted phase shifts in certain frequencies.</p>
    <p>• They filter out od the DC offset of the signal.</p>
   
  <h2>Applications </h2>
    <p>• LPF is used in audio speakers to reduce high frequency.</p>
    <p>• LPF can be used as an audio amplifier and an equalizer.</p>
    <p>• In an Analog to Digital converter, LPF is used as anti-aliasing filers to control signals.</p>
    <p>• LPF is used in image smoothening, image blurring.</p>
    <p>• LPF is also used in radio transmitters to block harmonic emissions.</p>
    <p>• These filters are used in music systems to filter the high-frequency sounds, causing echo at higher sounds.</p>
    <p>• Telephone system uses a LPF to convert the audio frequencies of the speaker to a band limited 0.3KHZ to 3.4 KHZ voice band signal.</p>
    <p>• The diode detector in AM radio uses an LPF to convert the AM modulated IF signal to audio signal.</p>

  <button class="button"><span><a href="file:///C:/Users/HP/Downloads/LowPassFilter-converted.pdf" target="_blank">Theoretical equation</a></span></button>
  <br>
  <button class="button"><span><a href="file:///C:/Users/HP/OneDrive/Documents/my%20project/b.pdf" target="_blank">Manual</a></span></button>
  <br>
  <h6 style="text-align:center" class="w3-text-black"><b>High Pass Filter</b></h6>
  <h2>Merits </h2>
    <p>• They are used in an audio  processing system that filters unwanted noise.</p>
    <p>• Butterworth filter has the magnitude response zero at the geometric center of the passband.It has the simple transfer function where the coeffecients of the polynomials are easy to calculate.</p>
    <p>• It is used in image processing for sharpening the images.</p>
    <p>• It prevents amplification of DC current which can harm amplifiers.</p>
    <p>• They are applied for AC coupling.</p>
    <p>• They are used in various control systems,audio processing</p>
    <p>• Whenever there is small signal present, an active HPF is used to increase the amplification factor, which also increases the amplitude of those small signals.</p>
    <p>• Due to very high input impedance, active HPF's can transfer efficient signals without any loss in any preceding circuit.</p>
    <p>• This type of filters gives us smooth frequencies.</p>
    <br> </br>
    <h2>Demerits </h2>
    <p>• If component values is not selected correctly then we end up filtering the frequency which we actually need.</p>
    <p>• They filter out the DC offset of a signal.</p>
    <p>• When using active filters, if we don't select correct components then we get unwanted ripples in the passband or yhe stopband, or unwanted phase shifts in certain frequencies.</p>
    
  <h2>Applications </h2>
  <p>• They are used in an audio  processing system that filters unwanted noise.</p>
  <p>• HPF's are used in speakers for amplification.</p>
  <p>• It is used in image processing for sharpening the images.</p>
  <p>• It prevents amplification of DC current which can harm amplifiers.</p>
  <p>• They are applied for AC coupling.</p>
  <p>• They are used in various control systems,audio processing</p>
  <p>• They are used in various applications such as broadcast receivers to select desired channel frequency.</p>
  <p>• We often use HPF as a treble boost filter and treble equalizer.</p>
  <p>• To transmit higher frequency in case of vedio related filters.</p>
  <p>• It is used in DSL splitters in telephones.</p>

  <button class="button"><span><a href="file:///C:/Users/HP/Downloads/highpassfilter-converted.pdf" target="_blank">Theoretical equation</a></span></button>
  <br>
  <button class="button"><span><a href="file:///C:/Users/HP/OneDrive/Documents/my%20project/a.pdf" target="_blank">Manual</a></span></button>
  <br>
</div>
  <p>



<br>


</p>
<!-- Video -->
  <div class="w3-container" id="Video" style="margin-top:75px">
    <h1 class="w3-xxxlarge w3-text-red"><b>Reference vedios</b></h1>
    <hr style="width:100px;border:5px solid red" class="w3-round">
    <iframe width="560" height="315" src="https://www.youtube.com/embed/ln7wWiAYfdo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

  <p>        

  </p>

  <iframe width="560" height="315" src="https://www.youtube.com/embed/mIEvLdqRGRQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

  <p>


  </p>

  <iframe width="560" height="315" src="https://www.youtube.com/embed/pUhOFnDi2Zg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

  <p>


  </p>

  
<iframe width="560" height="315" src="https://www.youtube.com/embed/zAeY3iDs9zE" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

  <p>


  </p>

  <iframe width="560" height="315" src="https://www.youtube.com/embed/StRKD8BV9ro" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

  <p>


  </p>
</div>
  <!-- DeveloperDetails -->
  <div class="w3-container" id="DeveloperDetails" style="margin-top:75px">
    <h1 class="w3-xxxlarge w3-text-red"><b>Developer Details</b></h1>
    <hr style="width:100px;border:5px solid red" class="w3-round">
    NAME USN
    <h3>PRIYANKA TS - 1SI18TE407 </h3>  
    <h3>MOHAMMED NADEEM - 1SI19TE403 </h3> 
  </div>

<!-- End page content -->
</div>


<script>
// Script to open and close sidebar
function w3_open() {
  document.getElementById("mySidebar").style.display = "block";
  document.getElementById("myOverlay").style.display = "block";
}
 
function w3_close() {
  document.getElementById("mySidebar").style.display = "none";
  document.getElementById("myOverlay").style.display = "none";
}

// Modal Image Gallery
function onClick(element) {
  document.getElementById("img01").src = element.src;
  document.getElementById("modal01").style.display = "block";
  var captionText = document.getElementById("caption");
  captionText.innerHTML = element.alt;
}
</script>

</div></body></html>