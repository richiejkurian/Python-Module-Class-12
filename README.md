def stingcheck(s):
    v=0
    c=0
    for i in s:
        if i in "a,e,i,o,u,A,E,I,O,U":
            v=v+1
        else:
            c=c+1
    print("number of vowels =",v)
    print("number of comsonents=",c)

s1=input("enter a string:")
stingcheck(s1)
