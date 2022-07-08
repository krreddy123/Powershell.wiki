## SSL Certificate Validation PowerShell Script:

 $minimumCertAgeDays = 80 # Enter how many days left on the certificate before considering this monitor 'down'

 $timeoutMilliseconds = 30000

 $url = "https://digitalclipboarddev.datamyte.com" # Enter the URL of the site you want to check the certificate on

 [Net.ServicePointManager]::ServerCertificateValidationCallback = {$true}

 $req = [Net.HttpWebRequest]::Create($url)

 $req.Timeout = $timeoutMilliseconds

 $req.GetResponse()

 [datetime]$expiration = $req.ServicePoint.Certificate.GetExpirationDateString()

 [int]$certExpiresIn = ($expiration - $(get-date)).Days

 if ($certExpiresIn -gt $minimumCertAgeDays)
 {
  
  write-host "Cert for site $url/ expires in $certExpiresIn days [on $expiration]"

  }

 else {

 write-host "Cert for site $url expires in $certExpiresIn days [on $expiration] Threshold is $minimumCertAgeDays days."

 $message = "The $url/ certificate expires in $certExpiresIn days [on $expiration] Threshold is $minimumCertAgeDays days."
 $messagetitle = "[ATTENTION] $url SSL Certificate(s) that need your attention"
}

## ##Get the user credentials

$username = "DuggireddyK@domain.com"

$password = "Start1Dart#" | ConvertTo-SecureString -AsPlainText -Force

## ##Create hash for email

$email = @{

  from = $username

  to = $username

  subject = $messagetitle

  smtpserver = "smtp.office365.com"

  body = $message

  credential = New-Object System.Management.Automation.PSCredential -ArgumentList $username, $password

  Port = "587" 

  UseSsl = $true
}

Send-MailMessage @email

