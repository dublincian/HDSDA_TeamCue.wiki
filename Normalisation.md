Normalisation process:

A suggested method for normalizing the data is:

> <math xmlns="http://www.w3.org/1998/Math/MathML" display="block">
>   <mfrac>
>     <mrow>
>       <mi>X</mi>
>       <mo>&#x2212;<!-- − --></mo>
>       <mtext>mean</mtext>
>     </mrow>
>     <mtext>sd</mtext>
>   </mfrac>
> </math>

Upon exploring the standard deviation I checked the train data and the test data. There appears to be a significant difference:

def: 
""trainresult"" is the training data after the columns were merged
""testresult"" is the test data after the columns were merged

First I checked the sd of the Elevation:
sd(trainresult$Elevation)
[1] 417.6782

sd(testresult$Elevation)
[1] 273.157



