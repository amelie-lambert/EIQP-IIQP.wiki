<div>
       <h1 class = "titre">General mixed-integer quadratic problem instances</h1>
</div>

 <div>
      <p><a href="#Description"> Problem Description</a> </p>
      <p><a href="#Format"> Files format</a> </p> 
  <p><a href="#solution"> Solutions of the instances</a> </p>
  <p><a href="#References">A few references where these instances are used</a> </p>
 
</div>


  <p>
  </p><hr width="100%">
    <p><a name="Description"></a> <b>Problem description</b></p>
  <p> This library contains instances of linearly
constrained Mixed Integer Quadratic Programs (MIQP) that can be formulated as follows:

<table>
                <tr> <td>  </td><td>  </td><td> Min </td> <td> f(x) = x<sup>t</sup> Q x + c<sup>t</sup> x</td> </tr>
                <tr> <td> (MIQP) </td> <td>  </td><td>s.t. </td> <td>
		        <table>
                        <tr> <td>Ax = b   </td> <td>  </td> <td>  <i>  m linear equalities </i></td> </tr>
                        <tr> <td> Dx &le; e  </td> <td> </td> <td> <i>   p linear inequalities </i></td> </tr>
                        <tr> <td> 0 &le; l; &le; x &le; u </td> <td> </td> <td> <i> n positive and upper bounded variables </i> </td> </tr>
                        <tr> <td> x<sub>i</sub> &isin; N </td> <td></td> <td> <i> i=1,..,nb_int integer variables </i></td> </tr>
			<tr> <td> x<sub>i</sub> &isin; R </td> <td></td> <td> <i> i=nb_int,...,n real variables </i></td> </tr>
			</table> </td>		                    
		</tr>
               </table>

<p > Where Q &isin; S<sub>n</sub>, c &isin; R<sup>n</sup>, A &isin; M<sub>mxn</sub>, b &isin; R<sup>m</sup>, D &isin; M<sub>pxn</sub>, e &isin; R<sup>p</sup>, l &isin; R<sup>n</sup> and u &isin; R<sup>n</sup>. In these instances, the submatrix of pure real quadratic terms of matrix Q defined by (q<sub>(ij) &isin; {nb_int..n}x{nb_int..n}</sub> is positive semidefinite.</p>

</p>

 <p>
  </p><hr width="100%">

<div align="left">
    <p> <a name="Format"></a><b>Files format</b> &nbsp; </p>
    
  </div>

  <p> Each <b>.dat</b> file contains one instance, in the format of solver SMIQP: <br/>
<blockquote> 
<b>           
n nb_int m p 0 0<br/>
u<br/>
u<sub>1</sub> u<sub>2</sub>... u<sub>n</sub><br/>
l<br/>
l<sub>1</sub>l<sub>2</sub>... l<sub>n</sub><br/>
Q<br/>
nnzQ<br/>
i j q<sub>ij</sub><br/>
C<br/>
nnzc<br/>
i c<sub>i</sub><br/>
A<br/>
nnzA<br/>
r i a<sub>ri</sub><br/>
b<br/>
nnzb<br/>
r b<sub>r</sub><br/>
D<br/>
nnzD<br/>
s i d<sub>si</sub><br/>
e<br/>
nnze<br/>
s e<sub>s</sub><br/>
 </b> 
   </blockquote>     
 </h4>

 where <b> nnzM </b> is the number of non zero elements of matrix/vector <b>M</b>.   
  <p> An example is available  <a
  href="example_eiqp_iiqp.html"> here </a> &nbsp; </b> </p>
  
 <hr>

<div align="left">
    <p> <a name="solution"></a><b> Solutions of the instances</b> &nbsp; </p>
    
  </div>
     
  <p>The optimal solution values are reported here :

 <li> <ul> <a  href="solutions_EIQP_1.html"> class EIQP1 </a> &nbsp; </b> </p> </ul> </li>
 <li> <ul> <a  href="solutions_EIQP_2.html"> class EIQP2 </a> &nbsp; </b> </p> </ul> </li>
 <li> <ul> <a  href="solutions_EIQP_3.html"> class EIQP3 </a> &nbsp; </b> </p> </ul></li>
 <li> <ul> <a  href="solutions_IIQP_1.html"> class IIQP1 </a> &nbsp; </b> </p> </ul></li>
 <li> <ul> <a  href="solutions_IIQP_2.html"> class IIQP2 </a> &nbsp; </b> </p> </ul></li>
 <li> <ul> <a  href="solutions_IIQP_3.html"> class IIQP3 </a> &nbsp; </b> </p> </ul></li>
 
  <hr>

  <p><a name="References"></a> <b> A few references where these instances are used <b></p>
<p> [1] A. Billionnet, S. Elloumi and A. Lambert. <i> A Branch and Bound algorithm
 for general mixed-integer quadratic programs based on quadratic convex
 relaxation</i>, Journal of Combinatorial Optimization. 28(2), 376-399 (2015) <a href="https://doi.org/10.1007/s10878-012-9560-1" > DOI: 10.1007/s10878-012-9560-1 </A> </li>
<p/>

  <p> [2] A. Billionnet, S. Elloumi and A. Lambert. <i> An efficient compact
quadratic convex reformulation for general integer quadratic programs. </i>
Computational Optimization and Applications. (54) 141-162, 2013 <a href="https://doi.org/10.1007/s10589-012-9474-y"> (DOI: 10.1007/s10589-012-9474-y) </a>
</p>

  <p> [3] A. Billionnet, S. Elloumi and A. Lambert. <i> Extending the QCR method
to general mixed integer programs. </i> Mathematical
Programming (series A). vol. 131( 1), pp. 381-401,
 2012. <a href="https://doi.org/10.1007/s10107-010-0381-7"> DOI: 10.1007/s10107-010-0381-7} </a> </p>
<p>[4] A. Billionnet, S. Elloumi and A. Lambert - Solving a general
mixed-integer quadratic problem through convex reformulation : a computational
study , European Workshop on Mixed Integer Nonlinear Programming, April 2010,
pp.197-204, Marseille, France </p>   

<p> [5] A. Lambert. <i> R&eacute;solution de programmes quadratiques en
nombres entiers. </i> Th&egrave;se de Doctorat en informatique, CEDRIC,
(2009). <a href="../these_amelie_lambert.pdf"> PhD thesis </a>
</p>
  <p> [6] A. Billionnet, S. Elloumi and A. Lambert. <i> Linear Reformulations
of Integer Quadratic Programs</i>.  MCO 2008, Metz, september 8-10, pp. 43-51,
2008.  <a href="../bbl_bil.pdf"> (pdf) </a>
</p>