1. ```permute(*dims)```: 축을 변경(row와 col의 값을 서로 변경)
   * *dims(python: int...): 
   ```python 
   ### Example 1
   # input
   import torch

   a = torch.tensor([[1,3,5],[2,4,6]])
   print(a)
   print(a.size())

   b = a.permute(1,0)
   print(b)
   print(b.size())
   ```
   ```python
   # output
   tensor([[1, 2],
           [3, 4],
           [5, 6]])
   torch.Size([3, 2])
   #------------------------------------------#
   tensor([[1, 3, 5],
           [2, 4, 6]])
   torch.Size([2, 3])
   ```
   ```python
   ### Example 2
   >>> x = torch.randn(2, 3, 5)
   >>> x.size()
   torch.Size([2, 3, 5])
   >>> x.permute(2, 0, 1).size()
   torch.Size([5, 2, 3])
   ```
<br>

2. ```view```: tensor의 형태 변경(row와 col의 교환이 아닌, 완벽한 모양 변화)
   ```python
   # input
   import torch

   a = torch.tensor([[1,2],[3,4],[5,6]])
   print(a)
   print(a.size())

   b = a.permute(-1,1)
   print(b)
   print(b.size())
   ```
   ```python
   # output
   tensor([[1, 3, 5],
           [2, 4, 6]])
   torch.Size([2, 3])
   #------------------------------------------#
   tensor([[1]
           [2],
           [3], 
           [4],
           [5],
           [6]])
   torch.Size([6, 1])
   ```