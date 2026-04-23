# OpenSSH

Win32 port of OpenSSH

See the [wiki](https://github.com/PowerShell/Win32-OpenSSH/wiki) for installation instructions and help


[First release announcement](http://blogs.msdn.com/b/powershell/archive/2015/10/19/openssh-for-windows-update.aspx
)

### Chocolatey

[![](http://img.shields.io/chocolatey/dt/win32-openssh.svg)](https://chocolatey.org/packages/win32-openssh) [![](http://img.shields.io/chocolatey/v/win32-openssh.svg)](https://chocolatey.org/packages/win32-openssh)

127.0.0.1:{$PYTHON_HOME}/brian/stable-diffusion-webui/programs/data/🕙
www.yestechnician.net:
www.zdevelopers.net:
www.topicdiscourse.com:
www.toptcs.net:
www.toptcs.com:
sd.toptcs.com
ai.toptcs.com
work.thechain.tv
python.zdevelopers.net
proxy.zdevelopers.net{0)🕥
portainer.zdevelopers.net
docker.zdevelopers.net
scams.zdevelopers.net
nfl.zdevelopers.net

insert:
go:0:x=y+x^2(y-x)*z.
=x^2 + 15x * 200(y)/5.
derivative..... zxw.(1).foobarx,foobary=jscript.ocean.overwhelming.com
'=========================================================================
<!--#include file="includes/mainvariables.inc" -->
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
	<head>
		<title>Topic Discourse</title>
		<meta charset="utf-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
		<link rel="stylesheet" href="assets/css/td.css" />
	</head>
<%
	 If Request.Form("act") <> "" Then

          action = Request.Form("act")

     Else

          If Request.QueryString("act") <> "" Then

               action = Request.QueryString("act")

          Else
		  
		       action = ""
			   
          End If

     End If

%>			
<body>
<%

If action = "" Then	

<!--#include file="includes/init.inc" -->
%>
		<div id="page-wrapper">

			<!-- Header -->
				<div id="header-wrapper">
					<div class="container">
						<div class="row">
							<div class="col-12">

								<header id="header">
									<h1><a href="https://www.topicdiscourse.com" id="logo">Topic Discourse</a></h1>
									<nav id="nav">
										<a href="ah.asp" class="highlight">American History</a>
										<a href="entertainment.asp">Entertainment</a>
										<a href="sports.asp">Sports</a>
										<a href="misc.asp">Other</a>
                                    </nav>
								</header>
							</div>
						</div>
					</div>
				</div>
			<!-- Banner -->
				<div id="banner-wrapper">
					<div class="container">
						<div id="banner">

<%
          Response.Write("<center><FORM NAME=""FocusFormX""")
          Response.Write("Method=""POST""")
          Response.Write("Action=""https://www.topicdiscourse.com/adduser.asp"">" & VBCRLF)

          Response.Write("<h4><br><br>" & VBCRLF)
		  Tab(19)
          Response.Write("<b>First Name</b>:" & VBCRLF)
		  Tab(3)
		  Response.Write("<input name=""fname"" size=""30"" value="""">" & VBCRLF)
          Response.Write("<br><br>" & VBCRLF)
		  Tab(19)
          Response.Write("<b>Last Name</b>:" & VBCRLF)
		  Tab(3)
		  Response.Write("<input name=""lname"" size=""30"" value="""">" & VBCRLF)
          Response.Write("<br><br>" & VBCRLF)
		  Tab(19)
          Response.Write("<b>Username</b>:" & VBCRLF)
		  Tab(3)
		  Response.Write("<input name=""name"" size=""30"" value="""">" & VBCRLF)
          Response.Write("<br><br>" & VBCRLF)
		  Tab(20)
          Response.Write("<b>Password</b>:" & VBCRLF)
		  Tab(3)
		  Response.Write("<input name=""password"" size=""30"" type=""password"" value=""" & Xdecode(UnFilterTopic(Request.QueryString("password"))) & """>" & VBCRLF)
          Response.Write("<br><br>" & VBCRLF)
		  Tab(10)
          Response.Write("<b>Email Address</b>:" & VBCRLF)
		  Tab(3)
		  Response.Write("<input name=""email"" size=""30"" value=""" & Request.QueryString("email") & """>" & VBCRLF)
          Response.Write("<input type=""hidden"" name=""act"" value=""1"">" & VBCRLF)
          Response.Write("<br><br></h4>" & VBCRLF)
		  Tab(30)
		  Response.Write("<input type=""submit"" value="" Update ""></center><form>" & VBCRLF)
%>
     		</div>
		</div>
	</div>

<%

    Else

    If action = "1" Then

          zConnection = "DRIVER=" & Session("Connector") & "Server=127.0.0.1;Port=" & Session("Port") & ";Uid=root;Pwd=" & Session("ZWZOCO") & ";Database=discourse;"
          Set db = Server.CreateObject("ADODB.Connection")

          Rfound = False
          strSQL = "Select * From `users` Where Email='" & zemail & "';"

          db.Open(zConnection)
		  
		  Set objRS = db.Execute(strSQL)
          
		  While (Not objRS.Eof And Rfound = False)
          
          If objRS.Fields("Email") = zemail Then
		  
		       count = objRS.Fields("ID")
		       Rfound = True

          End If
		  objRS.MoveNext

          Wend
		  
		  db.Close
		  
          zConnection = "DRIVER=" & Session("Connector") & "Server=127.0.0.1;Port=" & Session("Port") & ";Uid=root;Pwd=" & Session("ZWZOCO") & ";Database=discourse;"
          Set db = Server.CreateObject("ADODB.Connection")

          zConnection2 = "DRIVER=" & Session("Connector") & "Server=127.0.0.1;Port=" & Session("Port") & ";Uid=root;Pwd=" & Session("ZWZOCO") & ";Database=discourse;"
          Set db2 = Server.CreateObject("ADODB.Connection")

          strSQL = "INSERT Into `users` (Name,Password,Email,Lname,Fname,Browser,Lang,Referer,SessionID,UserIP,Dd,Tm,HtPage,"
          strSQL = strSQL & "tWeekNumber,tYearNumber,BrowserCode,OS,UA,UAversion) values('" & FilterTopic(zname) & "','" & FilterTopic(Xencode(zpassword)) & "','" & FilterTopic(zemail) & "','" & FilterTopic(zlname) & "','" & FilterTopic(zfname) & "','" 
          strSQL = strSQL & FilterTopic(Request.ServerVariables("HTTP_USER_AGENT")) & "','ENG','"
          strSQL = strSQL & Left(Request.ServerVariables("HTTP_REFERER"),255) & "','','" & Request.ServerVariables("REMOTE_ADDR") & "','" & Date() & "','" & Time() & "','"
          strSQL = strSQL & Trim(Request.ServerVariables("Script_Name")) & "','" & TWeekNumber & "','" & TYearNumber & "','" & zbrowser & "','','" & "','" 
          strSQL = strSQL & "');"

		  strSQL2 = "Update `users` Set Name='" & FilterTopic(zname) & "', Password='" & FilterTopic(Xencode(zpassword)) & "', Email='" & FilterTopic(zemail) & "', Lname='" & FilterTopic(zlname) & "', Fname='" & FilterTopic(zfname) & "' Where ID=" & count & ";"
		  
		  If Not Rfound Then
		  
               db.Open(zConnection)
               db.Execute strSQL, zConnection
			   db.Close      
			   
          Else

               db2.Open(zConnection2)
               db2.Execute strSQL2, zConnection2
			   db2.Close      
			   
		  End If
         
          zConnection = "DRIVER=" & Session("Connector") & "Server=127.0.0.1;Port=" & Session("Port") & ";Uid=root;Pwd=" & Session("ZWZOCO") & ";Database=discourse;"
          Set db = Server.CreateObject("ADODB.Connection")

          Rfound = False
          strSQL = "Select * From `active` Where IP='" & Request.ServerVariables("REMOTE_ADDR") & "';"

          db.Open(zConnection)
		  
		  Set objRS = db.Execute(strSQL)
          
		  While (Not objRS.Eof And Rfound = False)
          
          If objRS.Fields("Email") = zemail Then
		  
		       Rfound = True

          End If
		  objRS.MoveNext

          Wend
		  
		  db.Close

          If Not Rfound Then

               zdate = FilterTopic(Date())
               ztime = FilterTopic(Time())			   
               strSQL = "INSERT Into `active` (IP,Name,Password,Email,Browser,Lang,Dd,Tm) values('" & Request.ServerVariables("REMOTE_ADDR") & "','" & FilterTopic(zname) & "','" & FilterTopic(Xencode(zpassword)) & "','" & FilterTopic(zemail) & "','" & FilterTopic(Request.ServerVariables("HTTP_USER_AGENT")) & "','ENG','" & zdate & "','" & ztime & "')" 
		       Response.Write(strSQL)
          
               db.Open(zConnection)
               db.Execute strSQL, zConnection
			   db.Close      

          Else
		  
               strSQL2 = "Update 'users' Set IP='" & Request.ServerVariables("REMOTE_ADDR") & "', Name='" & FilterTopic(zname) & "', Password='" & FilterTopic(Xencode(zpassword)) & "', Email='" & FilterTopic(zemail) & "', lname='" & FilterTopic(zlname) & "', fname='" & FilterTopic(zfname) & "', Browser='" & FilterTopic(Request.ServerVariables("HTTP_USER_AGENT")) & "', Lang='ENG', DD='" & Date() & "', Tm='" & Time() & "';"

               db2.Open(zConnection2)
               db2.Execute strSQL2, zConnection2
			   db2.Close      
		  
		  End If		  

          Response.Redirect(Session("Site") & "/ah.asp?user=" & oname & "&password=" & FilterTopic(Xencode(opassword)) & "&act=&userip=" & Request.ServerVariables("REMOTE_ADDR") & "&count=" & zcount)
	
Else

If action = "" Then

   		  Response.Redirect("https://www.topicdiscourse.com/login.asp")
	
End If	
 End If
  End If
 
%>										
			<!-- Main -->
				<div id="main">
					<div class="container">
						<div class="row main-row">
							<div class="col-4 col-12-medium">

								<section>
									<footer class="controls">
										<a href="https://www.topicdiscourse.com/logout.asp" class="button">Logout</a>
									</footer>
								</section>

							</div>
							<div class="col-4 col-6-medium col-12-small">

								<section>
									<h2>Who are you guys?</h2>
									<ul class="small-image-list">
										<li>
											<a href="#"><img src="Administrator/images/brianz.bmp" alt="" class="left" /></a>
											<h4>Brian Zwart</h4>
											<p>Founder and Developer of <br><b>Zdevelopers.net</b>.</p>
										</li>
									</ul>
								</section>

							</div>
								<div id="copyright">
									&copy; Zdevelopers. All rights reserved. | Design: <a href="http://html5up.net">HTML5 UP</a> <%=action %>
								</div>

							</div>
						</div>
					</div>
				</div>

		</div>

		<!-- Scripts -->
			<script src="assets/js/jquery.min.js"></script>
			<script src="assets/js/browser.min.js"></script>
			<script src="assets/js/breakpoints.min.js"></script>
			<script src="assets/js/util.js"></script>
			<script src="assets/js/main.js"></script>

	</body>
</html>
