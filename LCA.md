
LCA（Least Common Ancestors），即最近公共祖先，是指在有根树中，找出某两个结点u和v最近的公共祖先。 

例如：
![](file:///C:/Users/MyPC/Desktop/5TRM79.jpg)
在这棵树中 1717 和 88 的LCA就是 33， 99 和 77 的LCA就是 77 。

明白了LCA后，就下来我们就要探讨探讨LCA怎么求了 
暴力算法

以 1717 和 1818 为例，既然要求LCA，那么我们就让他们一个一个向上爬(我要一步一步往上爬 —— 《蜗牛》)，直到相遇为止。第一次相遇即是他们的LCA。 模拟一下就是：

17->14->10->7->317−>14−>10−>7−>3

18->16->12->8->5->318−>16−>12−>8−>5−>3

最终结果就是 33

当然这个算法妥妥的会T飞掉，那么我们就要进行优化，于是就有了用倍增来加速的倍增LCA，这也是我们今天介绍的重点。

倍增算法

所谓倍增，就是按22的倍数来增大，也就是跳 1,2,4,8,16,321,2,4,8,16,32 …… 不过在这我们不是按从小到大跳，

而是从大向小跳，即按……32,16,8,4,2,132,16,8,4,2,1来跳，如果大的跳不过去，再把它调小。

这是因为从小开始跳，可能会出现“悔棋”的现象。

拿 55 为例，从小向大跳，5≠1+2+45≠1+2+4,所以我们还要回溯一步，然后才能得出5=1+45=1+4；

而从大向小跳，直接可以得出5=4+5=4+1。这也可以拿二进制为例，

5(101)5(101)，从高位向低位填很简单，如果填了这位之后比原数大了，那我就不填，这个过程是很好操作的。

还是以 1717 和 1818 为例（此例只演示倍增，并不是倍增LCA算法的真正路径）：

17->317−>3

18->5->318−>5−>3

可以看出向上跳的次数大大减小。这个算法的时间复杂度为O(nlogn),已经可以满足大部分的需求。

想要实现这个算法，首先我们要记录各个点的深度和他们2^i级的的祖先，

用数组depth表示每个节点的深度，fa[i][j]表示节点i的2^j级祖先。 

代码如下：
`#include<cstdio>

#include<cstdlib>

#include<iostream>

using namespace std;

#define MAXN 500010

int N,M,S,f[MAXN][22],cnt,flag[MAXN],dep[MAXN];

struct edge

{

	int v;

	edge *next;

}pool[2*MAXN],*h[MAXN];

void addedge(int u,int v)

{

	edge *p=&pool[++cnt],*q=&pool[++cnt];

	p->v=v;p->next=h[u];h[u]=p;

	q->v=u;q->next=h[v];h[v]=q;

}

void dfs(int u)

{

	flag[u]=1;

	int v;

	for(edge *p=h[u];p;p=p->next)

	    if(flag[v=p->v]==0)

	    {

	    	dep[v]=dep[u]+1;

	    	f[v][0]=u;

	    	for(int i=1;f[f[v][i-1]][i-1];i++)

	    	    f[v][i]=f[f[v][i-1]][i-1];

	    	    dfs(v);

		}

}

int query(int u,int v)

{
	if(dep[u]<dep[v]) swap(u,v);

	for(int i=21;i>=0;i--)

	   if(dep[f[u][i]]>=dep[v])

	       u=f[u][i];

	if(u==v) return u;

	for(int i=21;i>=0;i--)

        if(f[u][i]!=f[v][i]) 

            u=f[u][i],v=f[v][i];

    return f[u][0];

}

int main()

{
	scanf("%d%d%d",&N,&M,&S);

	int x,y;

	for(int i=1;i<N;i++)

	{

		scanf("%d%d",&x,&y);

		addedge(x,y);

	}

	dep[S]=1;

	dfs(S);

	for(int i=1;i<=M;i++)

	{

		scanf("%d%d",&x,&y);

		printf("%d\n",query(x,y));

	}

	return 0;

}`