Lagranges interpolation formula 

[2]: n=int(input('Enter the number of data points:'))

x=np.zeros((n))

y=np.zeros((n))

print("Enter data for x and y: ")

for i in range(n):

x[i]=float(input('x['+str(i) +']='))

y[i]=float(input('y['+str(i) +']='))

xp=float(input('Enter interpolation point: '))

yp=0

for i in range(n):

j in range(n):

if i!=j:

p=p^ * (xp - x[j]) / (x[1] - x[j])

p = 1

yp

print('Interpolated value at %.3f is %.3f'%(xp,yp))