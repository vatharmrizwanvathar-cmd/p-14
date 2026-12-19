# p-14
/* WACP to read,display & multiply two mXn matrices using function */
#include<stdio.h>
void readMatrix(int a[50][50],int r,int c)
{
    int i,j;
    for(i=0;i<r;i++)
    {
        for(j=0;j<c;j++)
        {
            scanf("%d",&a[i][j]);
        }
    }
}
void displayMatrix(int a[50][50],int r,int c)
{
    int i,j;
    for(i=0;i<r;i++)
    {
        for(j=0;j<c;j++)
        {
            printf("%d ",a[i][j]);
        }
        printf("\n");
    }
}
void multiplyMatrix(int a[50][50],int b[50][50],int c[50][50],int m,int n,int p)
{
    int i,j,k;
    for(i=0;i<m;i++)
    {
        for(j=0;j<p;j++)
        {
            c[i][j]=0;
            for(k=0;k<n;k++)
            {
                c[i][j]+=a[i][k]*b[k][j];
            }
        }
    }
}
int main()
{
    int a[50][50],b[50][50],prod[50][50];
    int m,n,p,q;
    printf("Enter rows and columns of first matrix:\n");
    scanf("%d%d",&m,&n);
    printf("Enter rows and columns of second matrix:\n");
    scanf("%d%d",&p,&q);
    if(n!=p)
    {
        printf("Matrix multiplication not possible\n");
        return 0;
    }
    printf("enter matrix a\n");
    readMatrix(a,m,n);
    printf("matrix a\n");
    displayMatrix(a,m,n);
    printf("enter matrix b\n");
    readMatrix(b,p,q);
    printf("matrix b\n");
    displayMatrix(b,p,q);
    multiplyMatrix(a,b,prod,m,n,q);
    printf("the product matrix is\n");
    displayMatrix(prod,m,q);
    return 0;
}
output:
enter matrix a
2
2
2
2
matrix a
2 2 
2 2 
enter matrix b
2
2
2
2
matrix b
2 2 
2 2 
the product matrix is
8 8 
8 8 
