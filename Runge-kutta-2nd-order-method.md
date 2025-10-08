def RK2(x0, y0, xn, h, f):

n=int((xn-x0)/h)

x=[x0]

y=[y0] print('\nThe y(x) in each interval\n') for i in range (n + 1) k1=hf(x0,y[i]) k2=h*f(x0+h,y[i]+k1) y_new=y[i]+(k1+k2)/2 x_new=x[i]+h x.append(x_new) y.append(y_new)

print(f"y({x_new)) = (y_new}")

print('\nBy Runge Kutta Second Order Method the value of y at %0.3f is %0.3f

return x,y
def f(x,y):

return -2*y

17 RK2(0,1,0.3,0.1,f)