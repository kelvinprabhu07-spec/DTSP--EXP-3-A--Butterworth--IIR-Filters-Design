# EXP 3 : IIR-BUTTERWORTH-FITER-DESIGN

## AIM: 

 To design an IIR Butterworth filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 
~~~scilab
clc;
clear;
close;

fp = 100;
fs = 200;
Fs = 1000;

wp = 2*%pi*fp/Fs;
ws = 2*%pi*fs/Fs;

[n,wn] = buttord(wp,ws,1,40);
[b,a] = butter(n,wn,'low');

[h,f] = frmag(b,a,512);

plot(f*Fs/2,20*log10(abs(h)));
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("Butterworth Low Pass Filter");
xgrid();

~~~

## PROGRAM (HPF): 
~~~scilab
clc;
clear;
close;

fp = 200;
fs = 100;
Fs = 1000;

wp = 2*%pi*fp/Fs;
ws = 2*%pi*fs/Fs;

[n,wn] = buttord(wp,ws,1,40);
[b,a] = butter(n,wn,'high');

[h,f] = frmag(b,a,512);

plot(f*Fs/2,20*log10(abs(h)));
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("Butterworth High Pass Filter");
xgrid();
~~~

## PROGRAM (BPF):

~~~scilab
clc;
clear;
close;

Fs = 1000;
f1 = 100;
f2 = 300;

wp = [2*%pi*f1/Fs 2*%pi*f2/Fs];
ws = [2*%pi*50/Fs 2*%pi*350/Fs];

[n,wn] = buttord(wp,ws,1,40);
[b,a] = butter(n,wn,'pass');

[h,f] = frmag(b,a,512);

plot(f*Fs/2,20*log10(abs(h)));
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("Butterworth Band Pass Filter");
xgrid();
~~~

## PROGRAM (BSF):

~~~scilab
clc;
clear;
close;

Fs = 1000;
f1 = 100;
f2 = 300;

wp = [2*%pi*100/Fs 2*%pi*300/Fs];
ws = [2*%pi*150/Fs 2*%pi*250/Fs];

[n,wn] = buttord(wp,ws,1,40);
[b,a] = butter(n,wn,'stop');

[h,f] = frmag(b,a,512);

plot(f*Fs/2,20*log10(abs(h)));
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("Butterworth Band Stop Filter");
xgrid();
~~~

## OUTPUT (LPF) : 

<img width="585" height="448" alt="image" src="https://github.com/user-attachments/assets/79a2825a-19ff-4160-9b0b-65e6108021c8" />

## OUTPUT (HPF) :
<img width="650" height="438" alt="image" src="https://github.com/user-attachments/assets/5704f535-820d-4508-8799-63cd8979c395" />


## OUTPUT (BPF) : 
<img width="560" height="448" alt="image" src="https://github.com/user-attachments/assets/7d5497d7-f89d-4c61-a0bb-b90a700f9d04" />


## OUTPUT (BSF) : 
<img width="640" height="436" alt="image" src="https://github.com/user-attachments/assets/db69448a-231c-4d9b-a2cc-c2650fc62a79" />

## RESULT: 
Thus, the IIR Butterworth LPF, HPF, BPF and BSF were successfully designed using SCILAB, and their frequency responses were obtained.
