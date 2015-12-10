JMATRW is a Java library to read (and in future write) *.mat files. It is an under development library.

Here, a snippet which demonstrates how to use JMATRW to read a mat file.

    //Open the file.
    InputStream fis = /* create here the file input stream */;
		
    //Create the reader.
    JMATReader controller = new JMATReader(fis);

    //Start the reading. The variable matdata will contain the array in matdata.dataValue
    JMATData matdata = controller.read();`