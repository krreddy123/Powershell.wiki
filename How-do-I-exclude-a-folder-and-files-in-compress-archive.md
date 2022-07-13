## How do I exclude a folder and files in compress-archive

https://stackoverflow.com/questions/41081488/how-do-i-exclude-a-folder-in-compress-archive

## If you want only compress directories below is the script

$YourDirToCompress="c:\temp"

$ZipFileResult="C:\temp10\result.zip"

$DirToExclude=@("test", "test1", "test2")

Get-ChildItem $YourDirToCompress **-Directory**  | 

           where { $_.Name -notin $DirToExclude} | 

              Compress-Archive -DestinationPath $ZipFileResult -Update

## If you want only compress files below is the script

$YourDirToCompress="c:\temp"

$ZipFileResult="C:\temp10\result.zip"

$DirToExclude=@("test", "test1", "test2")

Get-ChildItem $YourDirToCompress **-Files**  | 

           where { $_.Name -notin $DirToExclude} | 

              Compress-Archive -DestinationPath $ZipFileResult -Update


## ## If you want compress both files below is the script:

$YourDirToCompress="c:\temp"

$ZipFileResult="C:\temp10\result.zip"

$DirToExclude=@("web.config")

Get-ChildItem $YourDirToCompress  | 

           where { $_.Name -notin $DirToExclude} | 

              Compress-Archive -DestinationPath $ZipFileResult -Update




