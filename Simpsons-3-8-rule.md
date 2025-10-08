def S38(a, b, n, f):

h=float(b-a)/n

I=f(a)+f(b)

for i in range(1,n):

k=a+i*h

if 1%3==0:

I=I+2*f(k)

else:

I = I + 3f(k)

I=(3*h/8)*1

return I

100 def f(x):

return sin(x)

101

S38(0,pi, 4, f)