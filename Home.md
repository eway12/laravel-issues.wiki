# Welcome to the numbers to words wiki!
Here, we will see how to convert any nos to words in laravel controller. 

//=================================nos to words convertion ===================
$ones = array(
    "",
    " one",
    " two",
    " three",
    " four",
    " five",
    " six",
    " seven",
    " eight",
    " nine",
    " ten",
    " eleven",
    " twelve",
    " thirteen",
    " fourteen",
    " fifteen",
    " sixteen",
    " seventeen",
    " eighteen",
    " nineteen"
);

$tens = array(
    "",
    "",
    " twenty",
    " thirty",
    " forty",
    " fifty",
    " sixty",
    " seventy",
    " eighty",
    " ninety"
);

$triplets = array(
    "",
    " thousand",
    " million",
    " billion",
    " trillion",
    " quadrillion",
    " quintillion",
    " sextillion",
    " septillion",
    " octillion",
    " nonillion"
);

 // recursive fn, converts three digits per pass
function convertTri($net_amount, $tri) {
    global $ones, $tens, $triplets;

    // chunk the number, ...rxyy
    $r = (int) ($net_amount / 1000);
    $x = ($net_amount / 100) % 10;
    $y = $net_amount % 100;

    // init the output string
    $str = "";

    // do hundreds
    if ($x > 0)
        $str = $ones[$x] . " hundred";

    // do ones and tens
    if ($y < 20)
        $str .= $ones[$y];
    else
        $str .= $tens[(int) ($y / 10)] . $ones[$y % 10];

    // add triplet modifier only if there
    // is some output to be modified...
    if ($str != "")
        $str .= $triplets[$tri];

    // continue recursing?
    if ($r > 0)
        return convertTri($r, $tri+1).$str;
    else
        return $str;
}

// returns the number as an anglicized string
function convertNum($net_amount) {
    $net_amount = (int) $net_amount;    // make sure it's an integer

    if ($net_amount < 0)
        return "negative".convertTri(-$net_amount, 0);

    if ($net_amount == 0)
        return "zero";

    return convertTri($net_amount, 0);
}

 // Returns an integer in -10^9 .. 10^9
 // with log distribution
 function makeLogRand() {
     $sign = mt_rand(0,1)*2 - 1;
     $val = randThousand() * 1000000
         + randThousand() * 1000
         + randThousand();
     $scale = mt_rand(-9,0);

     return $sign * (int) ($val * pow(10.0, $scale));
 }

// example of usage
//echo "564 : ".convertNum(564)."<br>";
//echo "892 : ".convertNum(892);
        //echo $net_amount.convertNum($net_amount);