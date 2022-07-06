Welcome to the Powershell wiki.

To trigger the emails.

https://stackoverflow.com/questions/52271686/send-mailmessage-unable-to-connect-to-the-remote-server

Get the user credentails
$username = "xxx@gmail.com"
$password = "" | ConvertTo-SecureString -AsPlainText -Force

Create hash for email
$email = @{
  from = $username
  to = "xxx@gmail.com"
  subject = "Hello"
  smtpserver = "smtp.gmail.com"
  body = "hi"
  credential = New-Object System.Management.Automation.PSCredential -ArgumentList $username, $password
  Port = "587" 
  UseSsl = $true
}

Send-MailMessage @email


