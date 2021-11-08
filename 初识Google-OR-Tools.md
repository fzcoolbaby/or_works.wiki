# 声明一个求解器
## 库声明
from linear_solver import pywraplp
## 解释器实例
s =  pywraplp.Solver(Name,pywraplp.Solver.Type)

s1 = pywraplp.Solver("glop",pywraplp.Solver.CBC_MIXED_INTEGER_LINEAR_PROGRAMMING)

其中：

    Name：求解器的名称，如"glop"
    Type : 
         LP:
            1. GLOP_LINEAR_PROGRAMMING
            2. GLP_LINEAR_PROGRAMMING
            3. GLPk_LINEAR_PROGRAMMING
            4. SULUM_LINEAR_PROGRAMMING
            5. GUROBI_LINEAR_PROGRAMMING
            6. CPLEX_LINEAR_PROGRAMMING
         MIP:
            1. SCIP_MIXED_INTEGER_LINEAR_PROGRAMMING
            2. GLPk_MIXED_INTEGER_LINEAR_PROGRAMMING
            3. CBC_MIXED_INTEGER_LINEAR_PROGRAMMING
            4. SULUM_MIXED_INTEGER_LINEAR_PROGRAMMING
            5. GUROBI_MIXED_INTEGER_LINEAR_PROGRAMMING
            6. CPLEX_MIXED_INTEGER_LINEAR_PROGRAMMING
         IP(BINARY):
            1. BOP_INTEGER_PROGRAMMING

## 声明决策变量
### 声明一个连续的决策变量
var = s.NumVar(1,19,"var")
### 声明一个离散的决策变量
var = s.IntVar(1,19,"var")
### 声明一个决策变量数组,长度为10的决策变量数组
x = [s.NumVar(1,19"") for _ in range(10))]
### 声明一个决策变量矩阵，矩阵规模为10*10
x = [s.NumVar(1,19,"") for _ in range(10) for _ in range(10)]
### 声明一个决策变量，且范围为无穷大到无穷小
x = s.NumVar(-s.**_infinity_**(),s.**_infinity_**(),"infinity_var")


## 声明约束条件
s.Add()
s.Add(x[1] + x[2] <= 10)

## 将决策变量进行求和
s.Sum(List)

决策变量列求和

var1 = [s.NumVar(1,10,"") for _ in range(10)]、

s.Sum(var1)


决策变量矩阵求和

var2 = [s.NumVar(1,10,"") for _ in range(10) for _ in range(3)]

s.Sum(var2[i][j] for i in range(10) for j in range(3))

## 声明目标函数
s.Minimize()

s.Maximize()

## 解释器调用
rc = s.Solve()

状态
1. OPTIMAL
2. FEASIBLE
3. INFEASIBLE
4. UNBOUNDED
5. ABNORMAL
6. NOT_SOLVED

## 最优值

value = s.Objective().Value()

var_value = var.SolutionValue()
