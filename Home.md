Welcome to the tiny-c-fable wiki!

To document agentic development attempts, fixing each *.tc in reference/tiny-c/SamplePrograms

Harness | Model | Program | Result
------ | ------ | ------ | ------ 
opencode | Nemotron | roman.tc | Failed
t3.code | GPT5.6 Luna | roman.tc | SUCCESS!

Also see this summary of MC calls left unimplemented:
https://reports.qomph.com/shared/AGENTS.html

More test output, using foreach in powershell
```powershell
PS …\dev\tiny-c-fable-core> .\runall.ps1
Running 'AdamHyler.tc'...
Tiny-C error: Duplicate variable 'sdir'
Running 'arcbowpic.tc'...

Exit value: 0 (253 steps)
Running 'choc.tc'...
Tiny-C error: Unknown function 'gn'
Running 'cmbyn.tc'...
Tiny-C error: Unable to resolve include 'SamplePrograms/lrblib.tc' from 'C:\Users\tallp\dev\tiny-c-fable-core\reference\tiny-c\SamplePrograms\cmbyn.tc'
Running 'color.tc'...

Exit value: 0 (1759 steps)
Running 'corner.tc'...
Tiny-C error: Duplicate variable 'sdir'
Running 'double.tc'...
Tiny-C error: Machine call 103 is not implemented
Running 'dprop.tc'...
Tiny-C error: 425:31: Unexpected character '.'
Running 'intersect.tc'...
Tiny-C error: Duplicate variable 'err'
Running 'lee.tc'...
sum =
5050
Exit value: 5050 (2838 steps)
Running 'lineNumberedPrint.tc'...
Tiny-C error: Machine call 111 is not implemented
Running 'logo.tc'...
Tiny-C error: Machine call 112 is not implemented
Running 'mandel.tc'...
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMmMMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM" MM"MMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM"     "MMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM"MMM"     MM"MMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM  ""             """""MMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM""                       MMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM"                          "MMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMM""M" """"MM                            MMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMM""         ""                            mMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMM"MM"                                          mMMMMMMMMMM
MMMMMMMMMmmmmmmmmmmmmm mm                                         ""MMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMmm                                         MMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMM  m      MM                            mMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMmMMMMMMm                           "MMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM                         mMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMm                      MMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMmmM"mmm      mm mMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM"     "MMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMm  mm"MMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMmMMMMMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMmMMMMMMMMMMMMMMMMMMM
MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM

Exit value: 0 (7021257 steps)
Running 'pf.tc'...
Tiny-C error: Unknown function 'gn'
Running 'printfTest.tc'...
Tiny-C error: Function 'foo' expects 1 argument(s)
Running 'roman.tc'...

roman.tc - lrb - 2/2/19

Enter Roman numeral 1 :

Enter Roman numeral 2 :

+ or * (add or multiply) ?



  =

0
 0 = 0

Exit value: 0 (762 steps)
Running 'runhits.tc'...
Tiny-C error: Unknown function 'runlimit'
Running 'star.tc'...
Tiny-C error: Unknown function 'gn'
Running 'tbn.tc'...
Tiny-C error: 844:31: Unexpected character '.'
Running 'tctoc.tc'...
Tiny-C error: Function 'main' expects 1 argument(s)
Running 'test_aarctan_mathLib.tc'...
Tiny-C error: Machine call 120 is not implemented
Running 'test_alen_mathLib.tc'...
right edge from 0,0
x1,y1,length
40058x1,y1,length
401060x1,y1,length
402063x1,y1,length
403068bottom
x1,y1,length
404073x1,y1,length
304068x1,y1,length
204063x1,y1,length
104060
left edge from 40,40
x1,y1,length
04058x1,y1,length
03060x1,y1,length
02063x1,y1,length
01068top
x1,y1,length
0073x1,y1,length
10068x1,y1,length
20063x1,y1,length
30060x1,y1,length
40058
Exit value: 0 (1133 steps)
Running 'test_asqrt_mathLib.tc'...
Tiny-C error: 431:12: Integer literal is out of range
Running 'test_trig_mathLib.tc'...
  x   sin(x)   cos(x)   tan(x)
   0   -0.000   1.000   -0.000
  15   0.258    0.966   0.267
  30   0.500    0.866   0.577
  45   0.707    0.707   1.000
  60   0.866    0.500   1.732
  75   0.966    0.258   3.744
  90   1.000    -0.000  999999.999
 105   0.966    -0.258  -3.744
 120   0.866    -0.500  -1.732
 135   0.707    -0.707  -1.000
 150   0.500    -0.866  -0.577
 165   0.258    -0.966  -0.267
 180   -0.000   -1.000  -0.000
 195   -0.258   -0.966  0.267
 210   -0.500   -0.866  0.577
 225   -0.707   -0.707  1.000
 240   -0.866   -0.500  1.732
 255   -0.966   -0.258  3.744
 270   -1.000   -0.000  -999999.999
 285   -0.966   0.258   -3.744
 300   -0.866   0.500   -1.732
 315   -0.707   0.707   -1.000
 330   -0.500   0.866   -0.577
 345   -0.258   0.966   -0.267
 360   -0.000   1.000   -0.000
Exit value: 0 (16299 steps)
Running 'testArcBow.tc'...
Tiny-C error: Unknown function 'setpointpt'
Running 'testArcTo.tc'...
Tiny-C error: 1039:30: Expected an expression
Running 'testBisect.tc'...
segs a:
[[10100][1020]] b:[[2010][10010]]        bsect
[14431443]    SHOULD BE
[ 260 260]segs a:
[[5050][100100]] b:[[1050][10100]]        bsect
[6472080]    SHOULD BE
[ 187 437]segs a:
[[110130][140110]] b:[[140110][150130]]        bsect
[-951459]    SHOULD BE
[ 51 483]
Exit value: 0 (4138 steps)
Running 'testCairo.tc'...
Tiny-C error: Machine call 112 is not implemented
Running 'testExtend.tc'...

[[55][105105]]length
87 extend test
orig length
87extend to
423new last point
[18521852]new segment
[[55][18521852]]final length
90
SHOULD BE   [[ 5 5][ 499 499]], 699

[[5105][1055]]length
87 extend test
orig length
87extend to
423new last point
[1852-1742]new segment
[[5105][1852-1742]]final length
90
SHOULD BE   [[ 5 105][ 499 -389]], 699

[[1055][5105]]length
87 extend test
orig length
87extend to
423new last point
[-17421852]new segment
[[1055][-17421852]]final length
90
SHOULD BE   [[ 105 5][ -389 499]], 699

[[105105][55]]length
87 extend test
orig length
87extend to
423new last point
[-1742-1742]new segment
[[105105][-1742-1742]]final length
90
SHOULD BE   [[ 105 105][ -389 -389]], 699
-----negative fac and len-----

[[55][105105]]length
87 extend test
orig length
87extend to
-423new first point
[-1747-1747]new segment
[[-1747-1747][105105]]final length
90
SHOULD BE   [[ -389 -389][ 105 105]], 699

[[5105][1055]]length
87 extend test
orig length
87extend to
-423new first point
[-17471857]new segment
[[-17471857][1055]]final length
90
SHOULD BE   [[ -389 499][ 105 5]], 699

[[1055][5105]]length
87 extend test
orig length
87extend to
-423new first point
[1857-1747]new segment
[[1857-1747][5105]]final length
90
SHOULD BE   [[ 499 -389][ 5 105]], 699

[[105105][55]]length
87 extend test
orig length
87extend to
-423new first point
[18571857]new segment
[[18571857][55]]final length
90
SHOULD BE   [[ 499 499][ 5 5]], 699

Exit value: 0 (6085 steps)
Running 'testMathLib-lrb.tc'...

testMathLib.tc - 1/11/19

        sin(  0) = -0.000       cos(  0) = 1.000        tan(  0) = -0.000
        sin( 15) = 0.258        cos( 15) = 0.966        tan( 15) = 0.267
        sin( 30) = 0.500        cos( 30) = 0.866        tan( 30) = 0.577
        sin( 45) = 0.707        cos( 45) = 0.707        tan( 45) = 1.000
        sin( 60) = 0.866        cos( 60) = 0.500        tan( 60) = 1.732
        sin( 75) = 0.966        cos( 75) = 0.258        tan( 75) = 3.744
        sin( 90) = 1.000        cos( 90) = -0.000       tan( 90) = 999999.999
        sin(105) = 0.966        cos(105) = -0.258       tan(105) = -3.744
        sin(120) = 0.866        cos(120) = -0.500       tan(120) = -1.732
        sin(135) = 0.707        cos(135) = -0.707       tan(135) = -1.000
        sin(150) = 0.500        cos(150) = -0.866       tan(150) = -0.577
        sin(165) = 0.258        cos(165) = -0.966       tan(165) = -0.267
        sin(180) = -0.000       cos(180) = -1.000       tan(180) = -0.000
        sin(195) = -0.258       cos(195) = -0.966       tan(195) = 0.267
        sin(210) = -0.500       cos(210) = -0.866       tan(210) = 0.577
        sin(225) = -0.707       cos(225) = -0.707       tan(225) = 1.000
        sin(240) = -0.866       cos(240) = -0.500       tan(240) = 1.732
        sin(255) = -0.966       cos(255) = -0.258       tan(255) = 3.744
        sin(270) = -1.000       cos(270) = -0.000       tan(270) = -999999.999
        sin(285) = -0.966       cos(285) = 0.258        tan(285) = -3.744
        sin(300) = -0.866       cos(300) = 0.500        tan(300) = -1.732
        sin(315) = -0.707       cos(315) = 0.707        tan(315) = -1.000
        sin(330) = -0.500       cos(330) = 0.866        tan(330) = -0.577
        sin(345) = -0.258       cos(345) = 0.966        tan(345) = -0.267
        sin(360) = -0.000       cos(360) = 1.000        tan(360) = -0.000


Exit value: 0 (15885 steps)
Running 'testMC118.tc'...
Tiny-C error: Unknown function 'fopen'
Running 'trek.tc'...
Tiny-C error: 371:16: Expected an expression
Running 'van.tc'...
Tiny-C error: Unknown function 'gn'
Running 'veile.tc'...
Tiny-C error: Execution step limit exceeded
Running 'ver.tc'...
Tiny-C error: Function 'main' expects 1 argument(s)
Running 'whileTest.tc'...
123456789
Exit value: 0 (160 steps)
PS …\dev\tiny-c-fable-core> cat .\runall.ps1
ls .\reference\tiny-c\SamplePrograms\*.tc | foreach {
    Write-Host "Running '$($_.Name)'..." -ForegroundColor Cyan
    dotnet run --project src\TinyC.Cli\TinyC.Cli.fsproj -- $_
}
```