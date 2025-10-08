n=int(input('Enter number of data points: '))

x=np.zeros((n))

print("Enter data for x and y: ")

y=np.zeros((n,n))

for i in range(n):

x[i]=float(input('x['+ str(i) +']='))

for i in range(1,n):

y[i][0]=float(input('y[' + str(i) +']='))

48/72

PM

Prac7

JAY/Downloads/Math-Prac-7.html

for j in range(0,n-1):

y[j][i]=(y[j+1][1-1]-y[j][1-1])/(x[1+1]-x[j])

print('\n DIVIDED DIFFERENCE TABLE \n')

for i in range(e,n):

print('%0.2f' %(x[i]), end)

for j in range(0,n-1):

print("\t\t%0.2f'%(y[1][j]), end='')

print()

value=float(input('Interpolated value:'))

sum=y[0] [0]

for i in range(1,n):

sum=sum+((value-x[1])*y[0][1])

print("\n Interpolated Value at ", value, "is", round (sum,n))