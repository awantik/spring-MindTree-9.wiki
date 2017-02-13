###Dependencies

    <!-- Apache Commons FileUpload --> 
    <dependency>
	<groupId>commons-fileupload</groupId>
	<artifactId>commons-fileupload</artifactId>
	<version>1.3.1</version>
    </dependency>

    <!-- Apache Commons IO --> 
    <dependency>
	<groupId>commons-io</groupId>
	<artifactId>commons-io</artifactId>
	<version>2.4</version>
    </dependency>


###Form changes
    <form method="POST" action="uploadFile" enctype="multipart/form-data">
The encaptype breaks down large file into multiple small parts which get accepted by the server.
     

