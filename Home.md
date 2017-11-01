Welcome to the EMCD wiki!
h=1;
D=0;
x1= normrnd(5,0.4,40,1);%5 Expectation,0.4 Variance,40 Number,1 Dimension
Mean=smooth(x1);
x2=-x1;
[y1,m]=findpeaks(x1,'minpeakheight',4.5);
[y2,n]=findpeaks(x2,'minpeakheight',(-5));
a=length(y1);
b=length(y2);
M=(a+b)/2;
T=M/40;
for i=1:a-1
    D=m(i+1)-m(i)+1;
    Nnew=ceil(D/2)-1;
    for j=1:Nnew
        t(h)=m(i)+j*(m(i+1)-m(i))/(Nnew+1);
        flag=2*((t(h)-(m(i+1)+m(i))/2)/(m(i+1)-m(i)));
        if(flag<0)
         A(h)=(y1(i+1)-y1(i))*(exp(-1/(2*5^2))-exp(-flag^2/(2*5^2)));
        end
        if(flag>=0)
         A(h)=(Mean(i)-x1(i))*(exp(-1/(2*5^2))-exp(-flag^2/(2*5^2)));
        end
        h=h+1;
    end
end
%a=length(t);
subplot(2,3,1),stem(m);
subplot(2,3,2),stem(n);
subplot(2,3,3),stem(y1);
subplot(2,3,4),stem(-y2);
subplot(2,3,5),stem(t);
subplot(2,3,6),stem(A);