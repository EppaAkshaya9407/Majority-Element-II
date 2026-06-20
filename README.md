# Majority-Element-II
from collections import Counter
nums=list(map(int,input("Enter the elements:").split()))
n=len(nums)
c=Counter(nums)
res=[]
for i,f in c.items():
    if f>n//3:
        res.append(i)
print("Majority Elements:",res)
