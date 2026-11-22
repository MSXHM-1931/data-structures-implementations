void CreatList_L(LinkList &L)// 表尾插入法建立带有头结点的单链表
{  
   LinkList p, r;     
    
   L=(LNode *)malloc(sizeof(LNode)); 
   L->next=NULL;//建立单链表的头结点
   r = L;       // r 始终指向表尾结点，初始时指向头结点
   
   ElemType stu[]={{202501,"花花",99.5},{202502,"叶叶",95.0},{202503,"枝枝",96.5},{202504,"茎茎",98.0},{202505,"蔓蔓",97.5}};

   for(int i=0;i<n;i++)
   {
	  p=(LNode *)malloc(sizeof(LNode)); 
	  p->data= stu[i];
	  //新建结点插入到表尾之后，成为新的表尾结点
	  p->next = NULL;
	  r->next = p;
	  r = p;        	   
   }
     
    printf("-----------------单链表创建成功----------------\n");
    printf("\n");
}
