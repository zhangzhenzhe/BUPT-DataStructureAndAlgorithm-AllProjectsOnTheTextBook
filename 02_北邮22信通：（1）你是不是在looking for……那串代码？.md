# 北邮22信通：（1）你是不是在looking for……那串代码？

> 原创 已于 2025-04-30 10:11:32 修改 · 公开 · 655 阅读 · 2 · 3 · CC 4.0 BY-SA版权 版权声明：本文为博主原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接和本声明。
> 文章链接：https://blog.csdn.net/bc202205/article/details/129311232

**北邮22信通一枚~** 

**跟随课程进度每周更新数据结构与算法的代码和文章** 

**持续关注作者  解锁更多邮苑信通专属代码~** 

**获取更多文章  请访问专栏：** 

[北邮22信通\_青山如墨雨如画的博客\-CSDN博客](https://blog.csdn.net/bc202205/category_12270596.html?spm=1001.2014.3001.5482) 

当你在想 **顺序表** 的时候，它很可能也在想你……

小编把 **完整代码** 敲出来哩⁄\(⁄ ⁄•⁄ω⁄•⁄ ⁄\)⁄

拿走不谢~

<span style="--darkreader-inline-color:var(--darkreader-text-fe2c24, #fe3a33); color:#fe2c24">记得要自己动手操作一下嗷</span>

导论的系统学习法还没忘吧（乐，已经用到正课上了）

删掉或者修改某个子函数试试捏 相信你会有很大收获呦~

**说明一下：** 

1\.“this\->”，是个指针，p用没有，就是本人觉得写着顺手，看代码的时候直接忽略即可~

2\.为什么成员函数中有throw而main函数中没有try和catch：

因为……（书上就这么写的 bushi）类实例化成对象的时候，直接调用的是显式构造函数，，在定义的时候就已经赋值了，所以一定不会出现异常的呀。

**那为什么还要加这个throw呢？** 

以为在实际应用中，虽然存储的数据是直接输入的，但是想要操作的对象的数据是需要手动输入的。我们不能保证图书馆阿姨输入的时候手没抖（

所以还是需要<span style="color: #3391E5">异常检测</span>机制的！！但是这样就需要在主函数中补充try和catch语句了。（书上没有我就不写 诶嘿  ：P）

**话不多说，直接上代码！！** 

```cpp
#include <iostream>
#include <cstring>
using namespace std;
 
class phonebook
{
private:
	int ID;
	string name;
	string phone;
	string group;
public:
	phonebook() {};
	phonebook(int ID, string name, string phone, string group)
	{
		this->ID = ID;
		this->name = name;
		this->phone = phone;
		this->group = group;
	}
	void print()
	{
		cout << this->ID << " " << this->name << " "
			<< this->phone << " " << this->group << endl;
	}
	bool operator==(phonebook& p)
	{
		return (p.ID == this->ID) ? true : false;
	}
};
 
template<class T, int N>
class seqlist
{
public:
	seqlist()
	{
		length = 0;
	}
	seqlist(T a[], int n);
	int getlength() { return length; }
	void printlist();
	void insert(int i, T x);
	T del(int i);
	T get(int i);
	int locate(T x);
private:
	T data[N];
	int length;
};
 
template <class T, int N>
seqlist<T, N>::seqlist(T a[], int n)
{
	if (n > N)throw "数组长度超过顺序表最大长度";
	for (int i = 0; i < n; i++)
		this->data[i] = a[i];
	this->length = n;
}
 
template<class T, int N>
void seqlist<T, N>::printlist()
{
	cout << "按序号依次遍历线性表中各个数据元素:" << endl;
	for (int i = 0; i < this->length; i++)
		this->data[i].print();
	cout << endl;
}
 
template<class T, int N>
void seqlist<T, N>::insert(int i, T x)
{
	if (this->length >= N)throw"上溢异常";
	if (i < 1 || i >= this->length + 1)throw"位置异常";
	for (int j = this->length; j >= i; j--)
		this->data[j] = this->data[j - 1];
	this->data[i - 1] = x;
	this->length++;
}
 
template<class T, int N>
T seqlist<T, N>::del(int i)
{
	if (this->length == 0)throw"下溢异常";
	if (i<1 || i>this->length)throw"位置异常";
	T x = data[i - 1];
	for (int j = i; j < this->length; j++)
		data[j - 1] = data[j];
	this->length--;
	return x;
}
 
template<class T, int N>
T seqlist<T, N>::get(int i)
{
	if (i<1 || i>this->length)throw"查找位置非法";
	return this->data[i - 1];
}
 
template<class T, int N>
int seqlist<T, N>::locate(T x)
{
	for (int i = 0; i < this->length; i++)
		if (this->data[i] == x)return(i + 1);
	return 0;
}
 
int main()
{
	try
	{
		phonebook pbook[4] =
		{
			{20181208,"mary","13011221827","classmate"},
			{20181127,"tom","13934621123","family"},
			{20181156,"john","1324579880","classmate"},
			{20181133,"lisa","1378001822","teacher"}
		};
		phonebook record(20181209, "phoenix", "1590209020", "teacher");
		seqlist<phonebook, 100>list(pbook, 4);
		cout << "通讯录内容列表:" << endl;
		list.print_list();
		list.insert(1, record);
		cout << "通讯录内容列表:" << endl;
		list.print_list();
		phonebook x = list.del(3);
		cout << "删除元素:" << endl;
		x.print();
		cout << "通讯录内容列表:" << endl;
		list.print_list();
		int p = list.locate(record);
		cout << "phoenix的位置是:" << p << endl;
	}
	catch(const char* cc)
	{cout << cc << endl;}
	return 0;
}
```

效果图是这样的：

<img src="./assets/25_1.png" alt="" style="max-height:1192px; box-sizing:content-box;" />

运行效果是这样滴：

<img src="./assets/25_2.png" alt="" style="max-height:839px; box-sizing:content-box;" />

**写码不易，关注一下作者再走呗┭┮﹏┭┮** 

**<span style="--darkreader-inline-color:var(--darkreader-text-fe2c24, #fe3a33); color:#fe2c24">谢谢各位支持咯~</span>** 