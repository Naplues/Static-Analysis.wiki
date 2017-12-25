## Welcome to the Static-Analysis wiki!
This project aims to build the control flow graph by parsing the construct string of Java Method.

***
Sample 1:

public void sample(int a, int b)
{

	switch(a) {
	case 1:
		a+=1;
		break;
	case 2:
		a+=2;
		
	case 3:
		a+=3;
		
	}
	
}

**"D1(P|P)"**
![样例1](https://github.com/Naplues/Static-Analysis/blob/master/out/Final.svg)