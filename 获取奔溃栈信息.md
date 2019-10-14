StringWriter sw = new StringWriter();  
PrintWriter pw = new PrintWriter(sw);  
e.printStackTrace(pw);  
String errorStackTrace = sw.toString();