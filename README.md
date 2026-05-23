You can play tetris -> https://manruho.github.io/tetris/

This code is made up of just 6 lines.
```index.html
<pre id=D><script>Z=X=[B=A=12];Y=_=>{for(C=[q=c=i=4];f=i--*K;c-=!Z[h+(K+6?
p+K:C[i]=p*A-(p/9|0)*145)])p=B[i];for(c?0:K+6?h+=K:t?B=C:0;i=K=q--;f+=Z[A+
p])X[p=h+B[q]]=1;h+=A;if(f|B)for(Z=X,X=[l=228],B=[[-7,-20,6,h=17,-9,3,3][
t=++t%7]-4,0,1,t-6?-A:2];l--;)for(l%A?l-=l%A*!Z[l]:(c=l+=A);--c>A;)Z[c]=Z[
c-A];for(S="";i<240;S+=X[i]|(X[i]=Z[i]|=++i%A<2|i>228)?i%A?"#":"#\n":"_");
D.innerHTML=S;setTimeout(Y,i)};onkeydown=e=>K=e.which-38;Y(h=K=t=0)</script>
```
