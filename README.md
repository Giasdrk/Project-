# Project-
Exo1:
<?php
$integer=42;
$float=42.42;
$string="forty two";
$bool=True;
$null=Null;
?>

Exo 2:
<?php
$ var= test 
unset ($var);
?>

Exo 3:
<?php
$my_array= ["to", 42, "Glory", 42.42, "Geckos"];
//"to": string, "Geckos": string, "glory": string;
//"42": integer;
//"42.42": float;
?>

Exo 4: 
<?php
function my_concat[$str1,$str2)]{
echo $str1. "".$str2}
}
?>

Exo5
<?php
ou
function my_swap[&$a;&$b]{
$tmp=$a;
$a=$b;
$b=tmp;}
//
$intro= "hello";
$prenom= "bob"
$titre= $intro.$prenom
echo $titre
?>


 Exo6
<?php
$funct=function($str){
    return strtoupper($str)}
?>

Exo7

<?php
function_get_angry_dog($nbr){
$result="";
for($i=0; $i<$nbr; $i++){ 
$result="wool"{
return $ result " \n"}
?>

Exo8:
<?php
function print_array($my _array){
foreach( $my_aray as $valeur){ echo$value "/n";
}
}
?>

Exo9
<?php
function printmore from_nbr($nbr){switch($nbr){
switch($nbr){
case 3 echo " The three brothers\n";break;
case 6: echo "The  sixth sense \n"; break;
case 23: echo "the number 23\ n", break;
case 28: echo " 28 days later\n"; break;
default: echo " i don't know \n"; break;}
}
?>


Exo 10
<?php
function_my_get_args($arfs){
return$arg;
}
// function est grand
($Quel chiffre){
if ( $Quel chiffre> 10)
return True
else 
return false}
?>

Exo11
<?php
function my_print_arg(... $ ars){
foreach( $arg as $ args){
     echo $arg."\n";}
     ]
}
?>

Exo 12:
<?php
function sequence(int $nbr): void
{
    // Si nbr est négatif, on n'affiche rien
    if ($nbr < 0) {
        return;
    }

    $current = "1";
    
    // On itère de 0 jusqu'à nbr inclus
    for ($i = 0; $i <= $nbr; $i++) {
        echo $current . "\n";

        // Calcul du terme suivant pour l'itération d'après
        $next = "";
        $len = strlen($current);
        
        for ($j = 0; $j < $len; $j++) {
            $count = 1;
            // On compte les occurrences successives du même chiffre
            while ($j + 1 < $len && $current[$j] == $current[$j + 1]) {
                $count++;
                $j++;
            }
            // On construit le prochain terme : "nombre de" + "chiffre"
            $next .= $count . $current[$j];
        }
        $current = $next;
    }
}
?>
