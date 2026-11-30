Status ListInsert_L(LinkList &L, int i, ElemType e)
{
    LinkList p = L, s;
    int j = 0;                       // j 为计数器，p 初始指向头结点
    while (p && j < i - 1) {         // 寻找第 i-1 个结点
        p = p->next;
        ++j;
    }
    if (!p || j > i - 1)             // i 小于 1 或大于表长+1
        return ERROR;
    s = (LNode *)malloc(sizeof(LNode));
    s->data = e;
    s->next = p->next;               // 插入到 p 之后
    p->next = s;
    return OK;
}
