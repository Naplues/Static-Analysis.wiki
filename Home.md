## Welcome to the Static-Analysis wiki!
This project aims to build the control flow graph by parsing the construct string of Java Method.

***
Sample 1:

public void sample(int a, int b)
{

	if(a>0) {
		a++;
	}
	else {
		a--;
	}
	
}

**"D1(P|P)"**