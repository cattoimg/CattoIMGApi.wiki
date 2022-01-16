# How to run it yourself?

## Requirements:
* A Windows computer (Windows 7/8/10/11)
* Visual Studio 2022 (Not required at all!)
* Have "ASP.NET and web development." Installed in the Visual Studio Installer. 

## How to run.
* If you have met all of these requirements, you will have to download the source code and open "CattoIMGApi.csproj".
After you have opened the file and it's fully loaded, enter YOUR MySQL creds. If you haven't put the SQL stuff in MySQL, heres the SQL stuff:

```sql
CREATE DATABASE IF NOT EXISTS cattov2;

CREATE TABLE `userData` (
  `username` varchar(90) NOT NULL,
  `rankId` tinyint(10) NOT NULL DEFAULT 0,
  `bio` varchar(250) NOT NULL DEFAULT 'None set!'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

```

* After you have done that do the following on the top bar, Build ---> Build solution. If you have done that go to the CattoIMG folder and go to /bin/Debug/netx.x/ and click "CattoIMGApi.exe". <br> You can also just click "Run" to debug it.