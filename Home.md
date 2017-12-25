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
### （1）单分支if
![样例1](https://github.com/Naplues/Static-Analysis/blob/master/out/If.svg)
### （2）双分支if
![样例1](https://github.com/Naplues/Static-Analysis/blob/master/out/IfElse.svg)
### （3）while循环
![样例1](https://github.com/Naplues/Static-Analysis/blob/master/out/While.svg)
### （4）do-while循环
![样例1](https://github.com/Naplues/Static-Analysis/blob/master/out/DoWhile.svg)
### （5）switch选择break完整
![样例1](https://github.com/Naplues/Static-Analysis/blob/master/out/Switch.svg)
### （6）switch选择break不完整
![样例1](https://github.com/Naplues/Static-Analysis/blob/master/out/Switch2.svg)
### （7）综合样例
![样例1](https://github.com/Naplues/Static-Analysis/blob/master/out/Final.svg)