# Welcome to the caladanY.github.io wiki!
## How to use a complete picture as the background of a webpage?
Using \<div\> tag!
```
<div style="position:absolute; width:100%; height:100%; z-index:-1; left:0; top:0; margin:0px; padding:0px;">
  <img id="bg" src="images/milkyWay.jpg" height="100%" width="100%" style="left:0; top:0; vertical-align: bottom;">
</div>
```
* The picture in HTML are aligned by baseline, which will leave some white space at the bottom of the picture. ```vertical-align: bottom```is used to align the pictures by the bottom so as to remove the white space.