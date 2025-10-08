def u_cal(u,n):

temp-u for i in range(1,n):

temp-temp*(u-1)

return temp

In [3]: def fact(n):

f=1

for i in range(2,n+1):

f=1

return f

In [4]: n=int(input("Enter number of data points: '))

x=np.zeros((n))

y=np.zeros((n,n))

print("Enter data for x and y: ")

Jay/Math Prac sem 3/Prac5.html

8:29 PM

for i in range(n):

x[i]=float(input('x['+ str(1) +']='))

y[i][0]=float(input('y[' + str(1) +']=')) for i in range(1,n):

for j in range(0,n-1):

print('\n FORWARD DIFFERENCE TABLE \n')

y[j][1]=y[j+1][1-1]-y[j][i-1]

for i in range(0,n):

print("%0.2f' %(x[1]), end="")

for j in range(0,n-1):

print('\t\t%0.2f'%(y[i][j]),end='')

print()

value=float(input('Value: '))

sum=y[0][0]

u=(value-x[0])/(x[1]-x[0])

for i in range(1,n):

sum=sum+(u_cal(u,i)*y[0][1])/fact(i)

print("\nInterpolated Value at", value, "is", round (sum, 6))