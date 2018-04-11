<DOCYTYPE>
    <html>
        <head>
        <body>
            <style> table, th, td {border:2 px solid black}
            
                
                </style>
                <table style ="width:100%">
                <tr>
                    <th> Ime </th>
                    <th> Prezime </th>
                    <th> Godina </th>
                </tr>
                <tr>
                <td> Iva </td>
                    <td> Ivić </td>
                    <td> 28 </td>
                </tr>
                
                
            </table>
        </body>
    </html>
    </html>

<?php

$ime = 'Ivana';
$prezime = 'Crnjac';
echo 'Ime i prezime jeeeeeeeeeeeeeeeeeeeeee'.$ime.$prezime.'<br>';

$a = 5;
$b = $a++;
echo 'a='.$a.',b='.$b.'<br>';

$a = 5;
$b = $a--;
echo 'a='.$a.",$b=".$b.'<br>';
  $a = 4.6;
  echo $a.'<br>';
  $a = $a + 5;
  echo $a.'<br>';
  $a = 7;
  $b = 3;
  echo $a + $b.'<br>';
  echo $a - $b.'<br>';
  echo $a * $b.'<br>';
  echo $a / $b.'<br>';
  echo $a % $b.'<br>';
  $a = 4;
  $b = 2;
  echo $a + $b.'<br>';
  echo $a - $b.'<br>';
  echo $a * $b.'<br>';
  echo $a / $b.'<br>';
  echo $a % $b.'<br>';

<?php
echo 'Prvi zadatak'.'<br>';
$polje_imena = array('Klara', 'Josip', 'Emanuel', 'Tereza', 'Lucija');

foreach($polje_imena as $ime)
{
    echo $ime.'<br>';
}

echo '<br>Drugi zadatak <br>';
$polje_imena = array();
$polje_imena['ime5'] = 'Lucija';
$polje_imena['ime4'] = 'Tereza';
$polje_imena['ime3'] = 'Emanuel';
$polje_imena['ime2'] = 'Josip';
$polje_imena['ime1'] = 'Klara';

foreach($polje_imena as $key => $ime)
{
    echo 'Ključ '.$key.' ima vrijednost: '.$ime.'<br>';
}

echo '<br>treci zadatak<br>';
sort($polje_imena);

for($i = 0; $i <= 4; $i++)
{
    echo $polje_imena[$i].'<br>';
}

echo '<br>cetvrti zadatak<br>';
$polje_imena = array();
$polje_imena['ime5'] = 'Lucija';
$polje_imena['ime4'] = 'Tereza';
$polje_imena['ime3'] = 'Emanuel';
$polje_imena['ime2'] = 'Josip';
$polje_imena['ime1'] = 'Klara';

ksort($polje_imena);

foreach($polje_imena as $key => $ime)
{
    echo 'Ključ '.$key.' ima vrijednost: '.$ime.'<br>';
}

echo "<br>Peti zadatak<br>";
$polje_brojeva = array();

for($i = 1; $i <= 100; $i++)
{
    $polje_brojeva[] = $i;
}

foreach($polje_brojeva as $broj)
{
    echo $broj."<br>";
}

<?php
echo 'Zadatak 1<br>';
function hr_month()
{
    switch (date('n')):
        
        case '1':
            $month = 'siječanj';
            break;
        case '2':
            $month = 'veljača';
            break;
        case '3':
            $month = 'ožujak';
            break;
        case '4':
            $month = 'travanj';
            break;
        case '5':
            $month = 'svibanj';
            break;
        case '6':
            $month = 'lipanj';
            break;
        case '7':
            $month = 'srpanj';
            break;
        case '8':
            $month = 'kolovoz';
            break;
        case '9':
            $month = 'rujan';
            break;
        case '10':
            $month = 'listopad';
            break;
        case '11':
            $month = 'studeni';
            break;
        case '12':
            $month = 'prosinac';
            break;
          
    endswitch;
    
    echo 'Ovaj mjesec je: '.$month;
}

hr_month();


echo '<br><br>Zadatak 2<br>';
function ispis_tablice($imena)
{
    echo '
    <table border = 1>
    <tr>
    <th>Redni broj</th>
    <th>Ime</th>
    <th>Prezime</th>
    </tr>';
    
    foreach($imena as $key => $ucenik)
    {
        echo '
        <tr>
        <td>'.$key.'</td>
        <td>'.$ucenik['ime'].'</td>
        <td>'.$ucenik['prezime'].'</td>
        </tr>';
    }
    echo '</table>';
}

$ucenici = array();

$ucenici[1]['ime'] = 'Iva';
$ucenici[1]['prezime'] = 'Matić';

$ucenici[2]['ime'] = 'Katarina';
$ucenici[2]['prezime'] = 'Krivić';

$ucenici[3]['ime'] = 'Matea';
$ucenici[3]['prezime'] = 'Starčević';

ispis_tablice($ucenici);


echo '<br>Zadatak 3<br>';
$a = 6;
$b = 3;

function zbrajanje($a, $b)
{
    return $a.' + '.$b.' = '.($a+$b).'<br>';
    
}

function oduzimanje($a, $b)
{
    return $a.' - '.$b.' = '.($a-$b).'<br>';
    
}

function mnozenje($a, $b)
{
    return $a.' * '.$b.' = '.($a*$b).'<br>';
}

function dijeljenje($a, $b)
{
    return $a.' / '.$b.' = '.($a/$b);
}

function sve($a, $b)
{
  echo zbrajanje($a, $b);
  echo oduzimanje($a, $b);
  echo mnozenje($a, $b);
  echo dijeljenje($a, $b);
}

sve($a, $b);


echo '<br><br>Zadatak 4<br>';
function par()
{
    $parametars = func_get_args();
    
    foreach($parametars as $par)
    {
        if(is_int($par))
        {
            echo $par.' je broj<br>';
        }
        else
        {
          echo $par.' je string<br>';  
        }
    }
}

echo par('Iva', 4, 'Leo', 6);
<?php
echo'zadatak 1'.'<br>';
$datoteka=file($filename);
foreach ($datoteka as $line_num=> $line)
{ echo 'Linija #<b>'.$line_num.'</b> :'.$line.'<br/>';

echo'zadatak 2'.'<br>';
echo'
<form method="POST" action="">
Tekst:<input type="text" name="txt" value=""/><br/>
<input type="submit" name="btn" value ="Spremi"/>
</form>';
if/isset($_POST["btn"]))
{ $filename='ucenici.txt';
$handle=fopen($filename, 'a+');
fwrite($handle, $POST["txt"]);
fclose($handle);
echo'zadatak 3'.'<br>';
$filename='ucenici.txt';
echo'
<form mrthod="POST" action="">
Tekst:
<textarea name="txt">;
$datoteka=file($filename);
foreach ($datoteka as $line num=> $line)
{
echo $line."/n";
}
echo '
</textarea>
</br>
<input type="submit" name="btn" value="Spremi">
        </form>';
        if(isset($_POST["btn"]))
        {
        $handle=fopen($filename,'a+');
        fwrite($handle,$_POST["txt"]);
        fclose($handle);
        }
