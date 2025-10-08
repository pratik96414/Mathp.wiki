Newton's Gregory backward interpolation formula 
def u_cal(u,n):

temp-u for i in range(1,n): temp-temp(u+1)

return temp

In [14]:

def fact(n):

f=1

for i in range(2,n+1):

f=1

return f

41/72

5/8

In [16]: n=int(input('Enter number of data points: '))

x=np.zeros((n))

y=np.zeros((n,n))

print("Enter data for x and y: ")

for i in range(n):

x[i]=float(input('x'+ str(1) +']=')) y[i][0]=float(input('y["+str(i)+']'))

for i in range(1,n):

for j in range(n-1,1-2,-1):

y[j][i]=y[j][i-1]-y[j-1][i-1] print('\n BACKWARD DIFFERENCE TABLE \n')

for i in range(8,n):

print('%0.2f' %(x[1]), end="")

for j in range(0,1+1):

print('\t\t%0.2f'%(y[i][j]), end='')

print()

value=float(input('Interpolated Value: "))

sumy[n-1][0]

u=(value-x[n-1])/(x[1]-x[0])

for i in range(1,n):

Day/Math Prac sem 3/Prac5.html

8:29 PM

Prach

sum=sum+(u_cal(u,i)*y [n-1][1])/fact(1)

print("\nInterpolated Value at", value, "is", sum)