[RBF interpolation](https://en.wikipedia.org/wiki/Radial_basis_function_interpolation) is a method for constructing a function from samples.<br>
<br>
Let <img src="https://latex.codecogs.com/svg.image?\inline&space;\phi" /> be an [RBF](https://en.wikipedia.org/wiki/Radial_basis_function),
 and let
<img src="https://latex.codecogs.com/svg.image?\inline&space;c_1,&space;c_2,&space;\cdots,&space;c_m" /> be sample inputs.<br>
We will form <img src="https://latex.codecogs.com/svg.image?\inline&space;f(x)" /> as follows.<br>
<img src="https://latex.codecogs.com/svg.image?f(x)=\sum_{i=1}^{m}w_i\phi(||x-c_i||)" /><br>
<br>
To use <img src="https://latex.codecogs.com/svg.image?\inline&space;f(x)" />, we need to determine weights (<img src="https://latex.codecogs.com/svg.image?\inline&space;w_i" />) from samples.<br>
<br>
Let <img src="https://latex.codecogs.com/svg.image?\inline&space;\Phi" /> be the matrix below.<br>
<br>
<img src="https://latex.codecogs.com/svg.image?\Phi=\begin{pmatrix}\phi(||c_1&space;-&space;c_1||)&space;&&space;\phi(||c_1&space;-&space;c_2||)&space;&&space;\cdots&space;&&space;\phi(||c_1&space;-&space;c_m||)&space;\\\phi(||c_2&space;-&space;c_1||)&space;&&space;\phi(||c_2&space;-&space;c_2||)&space;&&space;\cdots&space;&&space;\phi(||c_2&space;-&space;c_m||)&space;\\\vdots&space;&&space;\vdots&space;&&space;\ddots&space;&&space;\vdots&space;\\\phi(||c_m&space;-&space;c_1||)&space;&&space;\phi(||c_m&space;-&space;c_2||)&space;&&space;\cdots&space;&&space;\phi(||c_m&space;-&space;c_m||)&space;\\\end{pmatrix}" /><br>
<br>
Let <img src="https://latex.codecogs.com/svg.image?\inline&space;w=(w_1,&space;w_2,&space;\cdots,&space;w_m)" /> be weights, and let <img src="https://latex.codecogs.com/svg.image?\inline&space;y=(y_1,&space;y_2,&space;\cdots,&space;y_m)" /> be sample outputs.

Then, <img src="https://latex.codecogs.com/svg.image?\inline&space;w" /> should meet <img src="https://latex.codecogs.com/svg.image?\inline&space;\Phi&space;w=y" /> because we want <img src="https://latex.codecogs.com/svg.image?\inline&space;f(x)"/> such that 
<img src="https://latex.codecogs.com/svg.image?\inline&space;f(c_i)=y_i"/>.<br>
<br>
Since simply solving the equation may result in [overfitting](https://en.wikipedia.org/wiki/Overfitting), we impose a constraint such that the norm of 
<img src="https://latex.codecogs.com/svg.image?\inline&space;w" /> is small.<br>


Let <img src="https://latex.codecogs.com/svg.image?\inline&space;\lambda" /> be a parameter for 
the constraint ([weight decay](https://en.wikipedia.org/wiki/Tikhonov_regularization)).<br>

We can get the weights by solving a minimization problem below.<br>
<br>
<img src="https://latex.codecogs.com/svg.image?\min_{w}(||\Phi&space;w-y||^2&plus;\lambda&space;||w||^2)" /><br>
<br>
Let <img src="https://latex.codecogs.com/svg.image?\inline&space;g(w)=||\Phi&space;w-y||^2&plus;\lambda||w||^2" />.<br>
Since <img src="https://latex.codecogs.com/svg.image?\inline&space;g(w)" /> is a 
[quadratic form](https://en.wikipedia.org/wiki/Quadratic_form) of 
<img src="https://latex.codecogs.com/svg.image?\inline&space;w" /> and convex downward, 
<img src="https://latex.codecogs.com/svg.image?\inline&space;g(w)" /> will be minimal when 
<img src="https://latex.codecogs.com/svg.image?\inline&space;\frac{\partial&space;g(w)}{\partial&space;w}=0" />.<br>
<br>

<img src="https://latex.codecogs.com/svg.image?\inline&space;\begin{align*}g(w)&space;&&space;=&space;||\Phi&space;w-y||^2&plus;\lambda&space;||w||^2&space;\\&&space;=(\Phi&space;w-y)^T(\Phi&space;w-y)&plus;\lambda&space;w^Tw&space;\\&&space;=&space;(w^T\Phi^T-y^T)(\Phi&space;w-y)&plus;\lambda&space;w^Tw&space;&space;\\&&space;=&space;w^T\Phi^T\Phi&space;w-w^T\Phi^Ty-y^T\Phi&space;w&plus;y^Ty&plus;\lambda&space;w^Tw\\\end{align*}" /><br>

<img src="https://latex.codecogs.com/svg.image?\inline&space;\begin{align*}\frac{\partial&space;g(w)}{\partial&space;w}&space;&&space;=&space;\frac{\partial}{\partial&space;w}(w^T\Phi^T\Phi&space;w)-\frac{\partial}{\partial&space;w}(w^T\Phi^Ty)-\frac{\partial}{\partial&space;w}(y^T\Phi&space;w)&plus;\frac{\partial}{\partial&space;w}(y^Ty)&plus;\frac{\partial}{\partial&space;w}(\lambda&space;w^Tw)\\&&space;=&space;(\Phi^T\Phi&plus;(\Phi^T\Phi)^T)w-\Phi^Ty-(y^T\Phi)^T&plus;0&plus;\lambda(I&plus;I^T)w&space;\\&&space;=&space;2\Phi^T\Phi&space;w-2\Phi^Ty&plus;2\lambda&space;Iw&space;\\&&space;=&space;2(\Phi^T\Phi&space;w-\Phi^Ty&plus;\lambda&space;Iw)&space;\\\end{align*}" /><br>
<br>
Since <img src="https://latex.codecogs.com/svg.image?\inline&space;\frac{\partial&space;g(w)}{\partial&space;w}=0" />, <br>
<img src="https://latex.codecogs.com/svg.image?\inline&space;\begin{align*}\Phi^T\Phi&space;w-\Phi^Ty&plus;\lambda&space;Iw&space;&&space;=&space;0\\\Phi^T\Phi&space;w&space;&plus;\lambda&space;Iw&space;&&space;=&space;\Phi^Ty&space;\\(\Phi^T\Phi&plus;\lambda&space;I)w&space;&&space;=&space;\Phi^Ty&space;\\w&space;&&space;=&space;(\Phi^T\Phi&plus;\lambda&space;I)^{-1}\Phi^T&space;y\\\end{align*}" /><br>
<br>
Therefore, we can get the weights from 
<img src="https://latex.codecogs.com/svg.image?\inline&space;w&space;=&space;(\Phi^T\Phi&plus;\lambda&space;I)^{-1}\Phi^T&space;y" />.<br>
<br>
In the demo script, the line 74 is the calculation for the weights.<br>
```
#w=(phi*phi+lambda*I)^(-1)*phi*y  (phi^T=phi)
self.w=np.linalg.inv(phi@phi+self.lmd*np.identity(n))@phi@sample_outputs
```
<img src="" />