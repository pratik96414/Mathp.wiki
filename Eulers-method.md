Eulers Method

def euler(x0, y0, xn, h, f):

n=int((xn-x0)/h)

x= [x0] y=[y0] print('\nThe y(x) in each interval\n') for i in range(n+1): y_new=y[i]+h*f(x[i],y[i]) print(f"y({x_new]) = (y_new}") print('\nEulers Method the value of y at %0.3f is %0.3f:'%(x_new,y_new))

x_new=x[i]+h

x.append(x_new)

y.append(y_new)

return x,y

i. y at x = 0.1,0.2,0.2 dy/dx=-2y with initial conditions x0=0 y0=1

def f(x,y): return -2*y

euler(0,1,0.2,0.1,f)