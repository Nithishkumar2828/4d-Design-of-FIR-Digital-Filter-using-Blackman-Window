# FIR-FILTER-DESIGN
# EXP 4 d: Design-of-FIR-Digital-Filter-using-Blackman-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Blackman-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc ; 
        close ; 
        M=input('Enter the Odd Filter Length ='); 
        Wc=input('Enter the Digital Cut off frequency ='); 
        alpha= (M -1)/2 // Center Value 
        for n = 1:M 
        if (n ==alpha+1) 
        hd(n) = Wc/ %pi ; 
        else 
        hd(n) = sin(Wc *((n -1)-alpha)) /(((n -1)-alpha)*%pi); 
        end 
        end 
        // Blackman Window 
        for n = 1:M 
        W(n) = 0.42-(0.5*cos((2*%pi*(n-1))/(M-1)))+(0.08*cos((4*%pi*(n-1))/(M-1))); 
        end 
        //Windowing filter coefficients 
        h = hd.*W; 
        disp(h,'Filter Coefficients are') 
        [hzm,fr]= frmag (h,256) ; 
        subplot(2 ,1 ,1) 
        plot(2*fr, hzm) 
        xlabel( ' Normalized Digital Frequency w'); 
        ylabel( 'Magnitude '); 
        title( ' Frequency Response of FIR LPF using Blackman Window ') 
        hzm_dB = 20* log10 (hzm); 
        subplot (2 ,1 ,2); 
        plot(2*fr , hzm_dB); 
        xlabel( ' Normalized Digital Frequency W' ); 
        ylabel( 'Magnitude in dB'); 
        title('Frequency Response of FIR LPF using Blackman Window');

# CALCULATION :
<img width="899" height="1599" alt="4eef692c-dce4-417c-9445-eec01b40ae83" src="https://github.com/user-attachments/assets/0eb05ce1-b5a3-4fbf-9c2f-2d7859d87eb7" />

<img width="899" height="1599" alt="4333671d-52c1-45c0-878a-f0902ea8de60" src="https://github.com/user-attachments/assets/88ed62a4-dcf4-49e6-a0ca-0bf53ebe16a1" />

<img width="899" height="1599" alt="b0f18852-b2ec-426d-97ee-f14dab3a0173" src="https://github.com/user-attachments/assets/6dc5bc00-8662-43db-8e40-1b253efef2b7" />
<img width="899" height="1599" alt="77c28fa0-6426-4f36-860e-40341df2c10f" src="https://github.com/user-attachments/assets/eb33acb3-304f-417b-ac6e-77aeee9e70e8" />




# OUTPUT: 

<img width="1600" height="1046" alt="f4697816-91ea-400c-880c-2ec86a3df758" src="https://github.com/user-attachments/assets/1881016a-1d26-4adf-bc93-b2463e45d971" />

# RESULT: 

Thus design of low pass FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc;
        clear;
        close;
        
        N = 21;               
        wc = %pi / 2;         
        alpha = (N - 1) / 2;  
        
        hd = zeros(1, N);
        for n = 0 : N-1
            if n == alpha then
                hd(n+1) = 1 - (wc / %pi);
            else
                hd(n+1) = -sin(wc * (n - alpha)) / (%pi * (n - alpha));
            end
        end
        
        w = zeros(1, N);
        for n = 0 : N-1
            w(n+1) = 0.42 - 0.5 * cos((2 * %pi * n) / (N - 1)) + 0.08 * cos((4 * %pi * n) / (N - 1));
        end
        
        h = hd .* w;         
        
        [H, w_freq] = frmag(h, 256); 
        
        figure;
        subplot(2, 1, 1);
        plot2d3(0:N-1, h);          
        plot(0:N-1, h, 'ro');       
        xtitle('Impulse Response', 'n', 'h(n)');
        xgrid(1);
        
        subplot(2, 1, 2);
        H_dB = 20 * log10(H);       
        plot(w_freq, H_dB);
        xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
        xgrid(1);

# OUTPUT: 

<img width="1917" height="893" alt="image" src="https://github.com/user-attachments/assets/a295231f-d212-4f26-aadc-3476079f5e6e" />

# RESULT: 
Thus design of HIGH pass FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc;
        clear;
        close;
        
        N = 21;               
        wc1 = %pi / 4;        
        wc2 = 3 * %pi / 4;    
        alpha = (N - 1) / 2;  
        
        hd = zeros(1, N);
        for n = 0 : N-1
            if n == alpha then
                hd(n+1) = (wc2 - wc1) / %pi;
            else
                hd(n+1) = (sin(wc2 * (n - alpha)) - sin(wc1 * (n - alpha))) / (%pi * (n - alpha));
            end
        end
        
        w = zeros(1, N);
        for n = 0 : N-1
            w(n+1) = 0.42 - 0.5 * cos((2 * %pi * n) / (N - 1)) + 0.08 * cos((4 * %pi * n) / (N - 1));
        end
        
        h = hd .* w;         
        
        [H, w_freq] = frmag(h, 256); 
        
        figure;
        subplot(2, 1, 1);
        plot2d3(0:N-1, h);          
        plot(0:N-1, h, 'ro');       
        xtitle('Impulse Response', 'n', 'h(n)');
        xgrid(1);
        
        subplot(2, 1, 2);
        H_dB = 20 * log10(H);       
        plot(w_freq, H_dB);
        xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
        xgrid(1);

# OUTPUT: 

<img width="1917" height="896" alt="image" src="https://github.com/user-attachments/assets/ab60d942-11d4-4105-ae1e-2e1d3356e5bd" />


# RESULT: 
Thus design of BAND pass FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc;
        clear;
        close;
        
        N = 21;               
        wc1 = %pi / 4;        
        wc2 = 3 * %pi / 4;    
        alpha = (N - 1) / 2;  
        
        hd = zeros(1, N);
        for n = 0 : N-1
            if n == alpha then
                hd(n+1) = 1 - ((wc2 - wc1) / %pi);
            else
                hd(n+1) = (sin(wc1 * (n - alpha)) - sin(wc2 * (n - alpha))) / (%pi * (n - alpha));
            end
        end
        
        w = zeros(1, N);
        for n = 0 : N-1
            w(n+1) = 0.42 - 0.5 * cos((2 * %pi * n) / (N - 1)) + 0.08 * cos((4 * %pi * n) / (N - 1));
        end
        
        h = hd .* w;         
        
        [H, w_freq] = frmag(h, 256); 
        
        figure;
        subplot(2, 1, 1);
        plot2d3(0:N-1, h);          
        plot(0:N-1, h, 'ro');       
        xtitle('Impulse Response', 'n', 'h(n)');
        xgrid(1);
        
        subplot(2, 1, 2);
        H_dB = 20 * log10(H);       
        plot(w_freq, H_dB);
        xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
        xgrid(1);

# OUTPUT: 

<img width="1917" height="896" alt="image" src="https://github.com/user-attachments/assets/9e9e9f05-4116-46e9-8e1d-dc520fcdebc9" />

# RESULT: 
Thus design of BAND STOP FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.
