http://codeforces.com/contest/940/problem/C


/*input
2 3
ba
*/
#include <bits/stdc++.h>
using namespace std;
int main(){
	ios_base::sync_with_stdio(0);
	int n,k;
	set<char> st;
	string s;
	cin>>n>>k>>s;
	for(auto c:s) st.insert(c);
	if(k>n){
		cout<<s;
		for(int i=0;i<(k-n);++i) cout<<*st.begin();
		return 0;
	}
	s = s.substr(0,k);
	for(int i=k;i--;)
	    {   //cout<<i<<k<<endl;
	        //cout<<i<<s[i]<<endl;
		if(s[i]<*st.rbegin()){
		    //cout<<s[i]<<*st.rbegin()<<endl;
			s[i] = *st.lower_bound(s[i]+1);
			break;
		}
		else
			s[i] = *st.begin();}

	cout<<s;
}
