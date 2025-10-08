def RK4(x0, y0, xn, h, f):

n=int((xn-x0)/h)

x= [x0]

y=[y]

print('\nThe y(x) in each interval\n')

for i in range (n + 1)

k * 1 = hf(x*theta, y[1])

k2=h*f(x0+h/2,y[i]+k1/2)

k * 3 = hf(x*theta + h / 2, y[1] + k * 2/2) k4=h*f(x0+h,y[i]+k3)

y_new=y[i]+(k1+2*k2+2*k3+k4)/6

x_new=x[i]+h

x.append(x_new)

y.append(y_new)

print(f"y({x_new}) = {y_new}")

print('\nBy Runge Kutta Fourth Order Method the value of y at %0.3f is %0.3f

return x,y
def f(x,y):

return -2*y

rac sem 3/Prac12.html

1:

Prac12

RK4(0,1,0.3,0.1, f)