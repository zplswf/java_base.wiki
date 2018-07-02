File file = new File("2.txt");<br/>
System.out.println(file.getName());//返回文件名称<br/>

System.out.println(file.getPath());//如果是绝对路径，返回完整路径，否则返回相对路径<br/>
System.out.println(file.getAbsolutePath());//返回绝对路径<br/>
System.out.println(file.getParent()));//返回上一级路径,如果是相对，返回null<br/>
		//判断文件是否存在<br/>
		System.out.println(file.exists());<br/>
