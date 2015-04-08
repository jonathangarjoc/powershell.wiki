$ip = Get-Content IP.txt

 foreach ($x in $ip) {
    $Y = Test-Connection $x -Quiet -Count 1
    Write-OutPut $x $Y >> result.txt
 }
