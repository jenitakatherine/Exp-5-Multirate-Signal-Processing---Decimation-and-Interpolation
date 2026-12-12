# Multirate Signal Processing- Decimation and Interpolation
#          Multirate Signal Processing- Decimation and Interpolation
# AIM: 
          
  To perform decimation and interpolation operations on a disctrete time signal and study the spectrum using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for Decimation
~~~

clc;
clear;
clf;

// DECIMATION BY A FACTOR OF 2

Fs = 1000;
f = 100;
t = 0:1/Fs:0.1;

// Generate input signal
x = sin(2*%pi*f*t);

// Decimation factor
M = 2;

// Anti-aliasing low-pass filter
fc = Fs/(2*M);
N = 50;

h = zeros(1,N+1);

for k = 0:N
    if k == N/2 then
        h(k+1) = 2*fc/Fs;
    else
        h(k+1) = sin(2*%pi*fc/Fs*(k-N/2))/(%pi*(k-N/2));
    end
end

// Filter the input signal
y = convol(x,h);

// Downsample by M
x_dec = y(1:M:$);

// Plot input signal
scf(1);
subplot(2,1,1);
plot(t,x);
title("Original Input Signal");
xlabel("Time (seconds)");
ylabel("Amplitude");
xgrid();

// Plot decimated signal
subplot(2,1,2);
plot(x_dec);
title("Decimated Signal");
xlabel("Sample Index");
ylabel("Amplitude");
xgrid();
~~~

# PROGRAM for Interpolation

~~~

clc;
clear;
clf;

// INTERPOLATION BY A FACTOR OF 2

Fs = 1000;
f = 100;
t = 0:1/Fs:0.1;

// Generate input signal
x = sin(2*%pi*f*t);

// Interpolation factor
L = 2;

// Insert zeros between samples
x_int = zeros(1,length(x)*L);
x_int(1:L:$) = x;

// Anti-imaging low-pass filter
fc = Fs/(2*L);
N = 50;

h = zeros(1,N+1);

for k = 0:N
    if k == N/2 then
        h(k+1) = 2*fc/Fs;
    else
        h(k+1) = sin(2*%pi*fc/Fs*(k-N/2))/(%pi*(k-N/2));
    end
end

// Filter and compensate interpolation gain
x_interp = L*convol(x_int,h);

// Plot original signal
scf(2);
subplot(2,1,1);
plot(x);
title("Original Input Signal");
xlabel("Sample Index");
ylabel("Amplitude");
xgrid();

// Plot interpolated signal
subplot(2,1,2);
plot(x_interp);
title("Interpolated Signal");
xlabel("Sample Index");
ylabel("Amplitude");
xgrid();
~~~




# OUTPUT and spectrum for Decimation
<img width="1905" height="1011" alt="image" src="https://github.com/user-attachments/assets/f06265c2-b610-4d87-9596-4023971698eb" />


# OUTPUT and spectrum for Interpolation
<img width="1912" height="996" alt="image" src="https://github.com/user-attachments/assets/396a769d-6c18-4aa9-82cc-2431e715c23f" />

# RESULT
Thus, The code for Multirate Signal Processing- Decimation and Interpolation was run successfully.
