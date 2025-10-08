3]: def S13(a,b,n,f):
 h=float(b-a)/n I=f(a)+f(b) for i in range(1,n): k=a+i*h if i%2==0: I=I+2*f(k)

else:

I=I+4*f(k)

I=(h/3)*I

1:

return I

1: 1. sin(x)

7): def f(x):

return sin(x)

8): S13(0, p1,4, f)